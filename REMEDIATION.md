[← Back to the assessment](README.md)

# Remediation and validation plan

These are the changes I recommended for the training VM. I did not implement the changes or perform a retest. The IDs match the [six findings](README.md#findings) in the assessment.

## Immediate priorities

### F-01 · SSH authentication

**Recommendation** — Rotate the exposed password, reject common passwords and throttle repeated login attempts. Prefer managed SSH keys and multifactor authentication where supported. Monitor authentication failures.

**Expected result** — The previous credential no longer grants access. Failed sign-ins appear in logs that an administrator can review.

### F-02 · Private key access

**Recommendation** — Revoke and replace the exposed key. Restrict the private key and its directory to the authorized owner and require a strong passphrase.

**Expected result** — Other ordinary accounts cannot read the private key. The revoked key no longer grants access.

### F-03 · Credentials in backups

**Recommendation** — Rotate the exposed secret, remove plaintext copies from backups and store credentials in a managed secrets system.

**Expected result** — User files and backups contain no plaintext copies of the credential.

## Near-term priorities

### F-04 · Internal web content

**Recommendation** — Move development notes out of public web directories, disable directory listings and require authentication for internal content.

**Expected result** — Unauthenticated visitors can neither browse the directory nor retrieve the internal files directly.

### F-05 · File share permissions

**Recommendation** — Disable unnecessary guest access. Limit share permissions to the users who need the files.

**Expected result** — Guests cannot read internal files on the share.

### F-06 · SMB signing

**Recommendation** — Require SMB signing on supported systems.

**Expected result** — The service enforces signing for SMB sessions.
