# NoteCrypt

**An encrypted notepad and password safe for Windows, with fingerprint unlock.**
Free, private and fully offline. No ads, no trackers, no accounts, no locked features.

> **Beta (0.9).** It works and it has a lot of tests, but nobody outside has reviewed it yet.
> Keep a copy of anything important somewhere else too, for now.

This repository is where NoteCrypt is released. The source code isn't published here.

---

## Download

Get the latest zip from **[Releases](../../releases/latest)**. Only download NoteCrypt from this page.

1. Unzip the **whole** folder somewhere, for example `Documents\NoteCrypt app`
   (best: `C:\Program Files\NoteCrypt`, so other programs can't change it).
2. Double-click **NoteCrypt.exe** inside it. Keep it in its folder; a desktop shortcut is fine
   (NoteCrypt offers to make one).
3. Windows may say *"Windows protected your PC"*, because NoteCrypt isn't signed by a big
   company. Click **More info** > **Run anyway**.

No Python and no internet needed. Windows 10 / 11, 64-bit.

### Check your download

Every release lists the zip's **SHA-256**. In PowerShell:

```powershell
Get-FileHash .\NoteCrypt-0.9-beta-windows.zip -Algorithm SHA256
```

If the hash doesn't match the one on the release page, delete the file: it isn't the real one.

---

## The one rule

When you make a vault, NoteCrypt shows **12 or 24 recovery words**. **Write them on paper.**
They are the only way back in if the fingerprint stops working, you get a new PC or Windows is
reinstalled. Nobody can recover your notes without them. NoteCrypt has no master password and
no account, so there's nothing to reset.

---

## What it does

- **Encrypted notes** in tabs, with line numbers, bookmarks and change bars. Everything you
  type is encrypted; closing never loses unsaved work.
- **Password safe**: logins, cards, secure notes, identities and two-factor (TOTP) codes, with
  tags, search, password history and lockable items. Google Authenticator import.
- **Sealed secrets**: each item's password is sealed with its own key. Unlocking the vault
  doesn't open them; one fingerprint touch opens one item.
- **Fingerprint unlock** with Windows Hello (or this PC's own PIN), plus the recovery words.
- **Password generator**: random, templates and pass phrases; rates new passwords as you type.
- **Security checkup**: backups, auto-lock, passwords sitting in plain notes, and (only when you
  ask) reused, near-identical and weak passwords.
- **Spell check, offline dictionary** (definitions, synonyms) and **Ask Nibs**, the built-in help
  you can ask questions in plain words.
- **Backups** to a USB stick or another disk, checked after copying.
- Screenshot and screen-recording blocking, clipboard auto-clear, auto-lock, themes.

## How your data is protected

- Everything on disk is encrypted with **AES-256-GCM**, with keys from **Argon2id** or from your
  recovery words (BIP-39, 128 or 256 bits).
- Inside that, NoteCrypt's own **SMX-210** cipher adds a personal layer (AES-256-GCM is the real
  security).
- The fingerprint key lives in your PC's security chip (TPM) through Windows Hello.
- Your files stay in your own private folder (`C:\Users\<you>\NoteCrypt`), locked to your account.
  NoteCrypt never connects to the internet.

**What no password manager can stop:** malware running on your PC while the vault is unlocked,
or someone who has your recovery words.

---

## Report a bug

Open an **[Issue](../../issues)**: what you clicked, what you expected, what happened.
A screenshot helps (turn off screenshot blocking first: Edit > Preferences > Privacy, and make sure
no passwords are showing). **Never post your recovery words, PIN or vault files.**

## Support development

NoteCrypt is built by one person. If it's useful to you:

- **Ko-fi**: https://ko-fi.com/saimorphx
- **$5 a month** (Stripe): https://buy.stripe.com/14A6oHeQU1U97YG2WWbsc01
- **One-time, any amount** (Stripe): https://buy.stripe.com/6oU8wP38ceGV1Ai410bsc02
- **Bitcoin (BTC, Bitcoin network)**: `34qmd56Kn4hiN2J61QW9yZ73KPMFmdsVLY`
- **Ether (ETH, Ethereum network)**: `0x5F387EF3a75371DC7eC6c754C3e0bd82C576E6dd`

These are the same as in NoteCrypt (Help > Support NoteCrypt). If an app shows different ones,
it isn't a real copy.

## License

NoteCrypt is free to use, but it isn't open source. See [LICENSE.txt](LICENSE.txt).
Third-party parts keep their own licenses; their notices are in the `licenses` folder of each
release zip.
