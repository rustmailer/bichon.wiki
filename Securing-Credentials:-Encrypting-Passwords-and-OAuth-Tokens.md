# `bichon_encrypt_password` / `BICHON_ENCRYPT_PASSWORD`

**Default:** `"change-this-default-password-now"`
**Type:** `String`
**Purpose:** Used by Bichon to encrypt sensitive information

---

## 🔐 Description

This configuration is used by Bichon to **encrypt sensitive data**, including:

* Email account passwords
* OAuth2 `client_secret`
* OAuth2 access and refresh tokens
* Bichon application login passwords

> ⚠️ **Warning:** You must **change this password before first use**, before any data exists.
> Once set, it **cannot be changed**. Modifying it later will make previously encrypted data **unreadable**, and you will need to **rebuild Bichon from scratch**, clearing all historical emails and metadata.

---

## ⚙️ How to Use

You can provide this password either via **command-line argument** or **environment variable**.

### 1. Command-Line

```bash
bichon --bichon-encrypt-password "your-strong-password"
```

### 2. Environment Variable

```bash
export BICHON_ENCRYPT_PASSWORD="your-strong-password"
bichon
```

**Note:** Command-line argument takes precedence over the environment variable.

---

## 💡 Tips for a Strong Password

* At least **16 characters**
* Include **letters, numbers, and symbols**
* Avoid dictionary words
* Store securely in a **password manager**

---