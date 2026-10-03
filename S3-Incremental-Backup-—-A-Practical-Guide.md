## 1. Overview

Bichon ships a built-in incremental backup engine that writes directly to any
S3-compatible object store — AWS S3, MinIO, Cloudflare R2, or any other
endpoint speaking the S3 protocol.

- Backups are scheduled by cron expression (default: `0 0 3 * * *`, 3 AM UTC
  daily) or triggered manually from the WebUI / API.
- After the first (baseline) run, each run uploads **only what changed** — in
  practice, the newly sealed mail-blob segments and updated metadata.
- Every run produces a **restore point**: a manifest listing exactly which
  immutable objects make up a complete, consistent copy of your archive.
- Restore is a first-class operation: `bichon-admin` reassembles a complete,
  working data directory into an **empty** target directory.

### What gets backed up (Community edition)

| Data | Incremental strategy |
| --- | --- |
| Mail content & attachments (blob store segments) | File-level. A segment is append-only and **frozen once sealed**; it is hashed once at seal time, uploaded once, and never uploaded again. |
| Account / mailbox / metadata database (memdb snapshot) | Full copy each run; the upload is skipped when the content hash is unchanged. |
| Full-text search indexes (envelope + attachment, tantivy) | Captured each run; unchanged files are skipped by content hash. |

### What is deliberately *not* backed up

Derived data is never backed up. The rule: **if it can be rebuilt from the
things that are backed up, it isn't backed up.**

- The blob store's internal key-index database is rebuilt automatically
  (`rebuild_index`) when a restored server starts.

- Staging files, logs, exports — none of it is backup material.

This is why the backup stays small and fast even for large archives: the bulk
of the on-disk footprint (mail content) is append-only, and append-only data
is perfectly incremental.

---

## 2. Why a dedicated engine instead of a generic tool

Earlier versions used an external chunking backup tool (restic). It was
replaced by a native engine. The reasoning is worth understanding, because it
explains every operational property you will see below.

**1. The data shape makes generic chunking pointless.** Generic tools are
built for "an arbitrary file tree that changes at random". They must re-read
*everything* every run to figure out what changed. Bichon's data is the exact
opposite: mail content is append-only and sealed segments are immutable — the
server *knows* what changed, so a full scan is pure waste. File-level
incremental over immutable files is a perfect incremental, not an
approximation.

**2. A 7×24 mail archiver must not be frozen for backup.** The generic
approach froze mail ingestion for the entire backup duration — the bigger the
archive, the longer the freeze. The native engine separates the two concerns:
a **seconds-long capture window**  and an upload phase during which
the server keeps accepting mail normally. Write-freeze time no longer
depends on archive size.

**3. No external secret, no external binary.** A repository-password tool
turns "lost password" into "all backups are worthless". And shipping an
external binary means distributing, versioning, and CVE-tracking it forever.
The native engine needs neither: transport security is TLS, at-rest
encryption is your S3 provider's server-side encryption (SSE).

**4. Restore and auditability are first-class.** For an archiving product,
"we regularly verify that restore works" is something auditors ask about. The
manifest is plain gzip JSON, every object is a plain file at a
content-addressed key — a restore point can be inspected with any S3 browser
and a text editor, and its completeness is a simple verification loop.

---

## 3. How a backup run works

Each run moves through four phases: `preflight → capture → upload → finalize`.

### Phase 1 — preflight
The engine checks the S3 target is reachable and writable before doing any
work. Failures here end the run immediately and are visible in the status
page and run records — backup failures are never silently swallowed.

### Phase 2 — capture (the only pause, and it is seconds)
The engine briefly pauses **content writes** (the "write gate"), waits for
in-flight writes to drain, and takes consistent copies of the small, live
pieces of state: the metadata database snapshot and the currently active blob
segment (which is sealed, fsynced, and hashed in the same breath — the data
is still in the page cache, so this is nearly free). Immutable sealed
segments don't need any pause at all: they are simply listed.

Then the gate **reopens and the server continues ingesting mail**. The
capture window targets a few seconds and has a hard 30-second cap; no
operation proportional to archive size is ever allowed inside it.

### Phase 3 — upload (no freeze, minutes are fine)
With mail flowing again, the engine uploads new artifacts to S3. Objects are
keyed by their SHA-256 content hash, so:

- an object that already exists on S3 (from any previous run) is skipped —
  this is where the deduplication comes from, for free;
- a run in which *nothing* changed uploads **zero bytes and creates zero
  objects**;
- integrity is self-verifying: a key that doesn't match its content is
  corruption, detectable at any time.

### Phase 4 — commit, GC, finalize
Finally the engine writes the **manifest** — a gzip JSON file listing every
object that makes up this restore point — and atomically updates the
`LATEST` pointer. The manifest is written **last, deliberately**: a single S3
object PUT is atomic, so

> **a restore point exists if and only if its manifest exists.**

A run killed mid-upload leaves only orphaned objects that no manifest
references; the next retention GC reclaims them. There is no crash state that
produces a *broken but visible* restore point.

After commit, retention is applied, unreferenced objects are deleted
(conservatively), and all temporary state is finalized
unconditionally, even on failure or panic.

---

## 4. The S3 layout

```
<bucket>/<prefix>/v1/
  meta/LATEST                  # pointer: {"manifest": "m-<id>.json.gz"}
  meta/m-<id>.json.gz          # one manifest per restore point
  obj/sha256/<hex>             # immutable, content-addressed objects
```

A manifest is human-readable and fully self-describing — it lists **all**
objects of that restore point (no chaining), so any single restore point can
be validated in isolation:

```json
{
  "version": 1,
  "id": "m-01J8Z3A7K2...",
  "created": "2026-10-01T02:00:00Z",
  "trigger": "schedule",
  "previous": "m-01J8YQ...",
  "objects": {
    "memdb":          { "key": "obj/sha256/ab..", "sha256": "ab..", "bytes": 1048576 },
    "blob_segments": [
      { "seg_id": 42, "key": "obj/sha256/ef..", "sha256": "ef..", "bytes": 268435456 }
    ],
    "envelope_index":   { "key": "obj/sha256/9a..", "sha256": "9a..", "bytes": 5242880 },
    "attachment_index": { "key": "obj/sha256/7c..", "sha256": "7c..", "bytes": 3145728 }
  }
}
```

Two properties worth knowing:

- **Content-addressed keys** (`obj/sha256/<hash>`, never logical names like
  `seg-42`) mean restore points are safe across timelines: if you restore an
  older point and keep running, and segment IDs get reused, there is never a
  key collision — different content is a different key.
- **Immutability**: objects are written once and never modified in place;
  only retention GC ever deletes.

---

## 5. Configuration

Configure in **WebUI → Settings → Backup** (or via the REST API
`GET/POST /api/v1/backup/config`). Changes take effect without a restart.

| Field | Meaning |
| --- | --- |
| `enabled` | Master switch. |
| `schedule` | Cron expression (default `0 0 3 * * *` — daily at 03:00). |
| `s3_endpoint`, `s3_region`, `s3_bucket`, `prefix` | Target location. Default prefix: `bichon-backup`. |
| `s3_access_key` / `s3_secret_key` | Credentials. Secrets never round-trip through the API in plaintext — the UI shows only a `*_set` flag; send `"********"` to keep, `""` to clear. |
| `retention` | Structured policy, see below. |

Retention in the WebUI is a single number: **"Keep the most recent N restore
points"** (default 7). After each **successful** backup, restore points older
than that are deleted from the bucket together with the objects only they
referenced. A **failed backup never triggers cleanup** — your existing
restore points always stay intact.

> Advanced: the underlying REST API (`POST /api/v1/backup/config`) still
> accepts a structured policy (`keep_daily` / `keep_weekly` /
> `keep_monthly`, keeping the newest point per period bucket). The WebUI
> exposes only `keep_last` and zeroes the period buckets when saving.

Because objects are content-addressed and shared between restore points,
"keeping" a point costs essentially nothing until its objects become unique
to it.


---

## 6. Day-to-day operation

- **Scheduled runs** fire per the cron schedule. **Manual runs**: WebUI
  "Run now" or `POST /api/v1/backup/run` (returns `202`; `429` if a run is
  already in flight — runs never execute concurrently).
- **Status**: `GET /api/v1/backup/status` — current phase, last outcome,
  schedule. **Run history**: `GET /api/v1/backup/records` — each record
  reports `uploaded_bytes`, `new_objects`, `skipped_objects`.
- **Browse restore points**: `GET /api/v1/backup/manifests` — one entry per
  committed point with its object composition and sizes.

Watch two things in the records:

1. **An empty run should upload nothing.** If a quiet night's run reports
   large uploads, something is rewriting supposedly-immutable data — worth
   investigating.
2. **Failures are always visible.** Any failed run is recorded with its
   phase and error. If the status page ever shows success while S3 is empty,
   that's a bug — the engine treats swallowed errors as defects.

---

## 7. Restore and disaster recovery

Restore is deliberately a **CLI** operation, not a WebUI button: the backup
contains the server's own configuration and metadata — in a real disaster the
web server may be exactly the thing that won't start. The honest path is:
CLI → empty directory → point the server at it.


### The golden rule

Restore **never writes into a live or non-empty directory**. The target must
be empty, and the tool refuses any target that touches the running data root.
Restore assembles a *new* world; it does not patch the old one.

### Steps

1. **Write the S3 connection as a JSON file** (only `s3_endpoint` and
   `s3_bucket` are mandatory; region/keys/prefix as needed):

   ```json
   {
     "s3_endpoint": "https://s3.us-east-1.amazonaws.com",
     "s3_bucket": "my-bichon-backups",
     "prefix": "bichon-backup",
     "s3_region": "us-east-1",
     "s3_access_key": "AKIA...",
     "s3_secret_key": "..."
   }
   ```

2. **Run the restore** into an empty directory:

   ```bash
   bichon-admin restore \
     --config /path/to/s3.json \
     --into /srv/bichon-restored \
     --point LATEST            # or a specific m-<id> manifest
   ```

   Optional `--index-dir` / `--data-dir` place the search index and blob
   store outside the target root (defaults: `<into>/bichon-indices` and
   `<into>/bichon-storage`). If a live data root still exists on the box,
   pass `--root-dir` so the tool can prove the target is disjoint from it.

3. **Start the server** against the restored directory. On first start the
   blob key-index is rebuilt automatically from the restored segments, and
   derived stores rebuild during normal operation.

4. **Switch over**: repoint your service config / reverse proxy / mount at
   the restored root.

### What the restore verifies

During download, every object's size is checked and its SHA-256 is verified
against both the manifest and the object key — a restore point's integrity
claim is enforced, not assumed. The report prints bytes downloaded, objects
recovered, and the rebuild steps performed.

---

## 8. Safety properties, in one place

These are the invariants the engine is built and tested around:

1. **Bounded write pause.** Mail ingestion is frozen only inside the
   seconds-capped capture window; upload never blocks ingestion.
2. **Manifest-last commit.** A restore point is visible only after it is
   complete. Interruptions cannot produce a broken restore point.
3. **Immutable, content-addressed objects.** Deduplication, integrity
   checking, and timeline-safety all fall out of this one choice.
4. **Idempotency.** Re-running over unchanged data uploads nothing; a failed
   run can simply be retried with no side effects.
5. **Conservative GC.** Retention GC deletes only objects referenced by
   *no* kept manifest — and looks only at S3 references, never at what the
   local server still has. An old segment compressed away locally long ago
   stays in S3 as long as some restore point needs it.
6. **No silent failures.** Every failed run is recorded with its phase and
   error and shown in the UI.

---

## 9. Known limits (first release)

- **No client-side encryption yet.** At-rest protection relies on your S3
  provider's server-side encryption (SSE). Note that manifests and the
  metadata snapshot contain account/mailbox names — sensitive in some
  jurisdictions; choose bucket encryption accordingly. Client-side encryption
  is planned for the Enterprise edition.
- **Single-node, single-run.** One backup run at a time; no hot-standby or
  multi-node coordination.
- **S3-only target.** The product's backup surface is S3-compatible object
  storage only (MinIO, R2, AWS, ...).
- **First run is a full baseline.** Unavoidable — and the only full-size
  upload you'll ever pay for, since sealed segments never re-upload.
