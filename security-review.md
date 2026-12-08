# NoteNest – Privacy and Security Review

Self-audit against Android's *Design for Safety* guidance.

## Data Privacy & Permissions

NoteNest requests only `INTERNET`. Documents are chosen with the system file picker, so no storage permission is needed; sharing uses the share sheet. No accounts or personal data are collected. Uploaded material is sent to Google's Gemini API, and the app warns users not to upload personal or confidential documents.

## Storage & Transmission Security

All traffic uses HTTPS; `network_security_config.xml` blocks cleartext. Notes are held only in memory and backup is disabled.

| Guideline | Status | Evidence |
|---|---|---|
| Least-privilege permissions | Met | Only `INTERNET`; file picker instead of storage permission |
| Secure transport | Met | HTTPS; `cleartextTrafficPermitted="false"` |
| Secrets kept out of Git | Met | API key in `local.properties` (git-ignored) → `BuildConfig` |
| Input validation | Met | `NotesValidator`: file type, 10 MB limit, text length, level whitelist |
| Untrusted AI output | Met | Reply parsed against a schema; empty, duplicate, over-long items removed; incomplete notes rejected |
| Safe errors | Met | Raw server errors never shown to users |
| Logging | Met | Debug-only; the API key header is never logged |
| Backup | Met | `allowBackup="false"`, extraction rules exclude all data |
| Exported components | Met | Only launcher activity exported |
| Code shrinking | Met | R8 and resource shrinking for release |
| API key in APK | Gap | Key can be extracted from the built app |
| Third-party data use | Gap | Free-tier Gemini content may be used by Google |
| Certificate pinning | Gap | Relies on system CAs |

## Compliance Assessment & Remediation

Most guidelines are met because the app stores almost nothing and asks for minimal permissions.

Production actions:

1. **API key exposure** – move the Gemini call behind a small backend (e.g. Firebase Cloud Functions) holding the key, with per-user rate limits.
2. **Data use** – use the paid Gemini tier (no training on content) and publish a privacy policy stating documents go to Google.
3. **Certificate pinning** – add a pinned set for the backend domain with a rotation plan.
4. **Release testing** – run the R8 release build through all test cases before Play submission.
