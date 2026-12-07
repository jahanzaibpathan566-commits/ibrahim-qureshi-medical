# Security Summary

**Reviewed Files**: 29
**Issues Resolved**: 5

### Issues Resolved
| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Hardcoded Default PIN & Plaintext Storage | `app/src/main/java/com/example/data/prefs/PreferencesManager.kt` | 30 | Owner PIN defaulted to hardcoded `"1234"` in plaintext DataStore preferences. | High | Fixed | Removed default `"1234"`, added mandatory first-run PIN setup, and stored salted PBKDF2-HMAC-SHA256 hashes (`PinCrypto.kt`) while deleting any legacy plaintext key. |
| Weak PIN Acceptance & Brute-Force | `app/src/main/java/com/example/ui/screens/SplashAndPinScreens.kt` | 219 | Any 4 digits including `"1234"`/`"0000"` were accepted and unlimited login retries were allowed. | Medium | Fixed | Added weak-PIN blocklist validation (`PinCrypto.isWeakPin`) during setup/change and a 30-second lockout after 5 failed verification attempts. |
| Unencrypted OS Auto-Backup | `app/src/main/AndroidManifest.xml` | 6 | `android:allowBackup="true"` permitted OS/ADB extraction of the pharmacy SQLite database and DataStore settings. | Medium | Fixed | Set `android:allowBackup="false"` so raw database and credential files are excluded from automatic system backups. |
| Unverified JSON Backup Restore | `app/src/main/java/com/example/data/backup/BackupManager.kt` | 124 | Importing a JSON backup replaced the entire database without checking whether the file was tampered with or truncated. | High | Fixed | Embedded a canonical `checksumSha256` in exported JSON backups and enforced constant-time `MessageDigest.isEqual` verification before wiping/restoring tables inside a Room transaction. |
| Invoice Collision & Negative/Over-Return Inputs | `app/src/main/java/com/example/data/repo/PharmacyRepository.kt` | 200 | Same-millisecond checkouts (`nowMillis % 10000`) could collide on invoice numbers, and negative/excess return or cart quantities lacked repository guards. | Medium | Fixed | Derived unique invoice numbers from the auto-incremented SQLite `saleId` (`IQM-yyMMdd-0001`) and enforced quantity/price/returnable-cap validation inside database transactions. |

### Safeguards Verified
| Area | File | How It's Protected |
|---|---|---|
| Credential Hashing | `app/src/main/java/com/example/data/prefs/PinCrypto.kt` | Hashes owner PINs using `PBKDF2WithHmacSHA256` (10,000 iterations, 256-bit key, 16-byte `SecureRandom` salt) and compares digests with constant-time `MessageDigest.isEqual`. |
| Parameterized Database Queries | `app/src/main/java/com/example/data/db/Daos.kt` | All Room `@Query` methods bind arguments using `:param` placeholders; no raw concatenated SQL strings exist in application queries. |
| Transactional Stock & Ledger Integrity | `app/src/main/java/com/example/data/repo/PharmacyRepository.kt` | POS sales, sales returns, purchase entries, purchase returns, and customer credit payments run atomically inside `db.withTransaction`. |
| Expired Batch Enforcement | `app/src/main/java/com/example/data/repo/PharmacyRepository.kt` | FEFO queries filter `isDiscarded = 0 AND remainingQuantity > 0 AND expiryDateMillis > :nowMillis` before allocating batches during checkout. |
| Permissions Minimization | `app/src/main/AndroidManifest.xml` | Zero dangerous runtime permissions declared; JSON export/import and PDF invoice saving use Android's zero-permission Storage Access Framework, and PDF sharing uses scoped `FileProvider` (`cache-path` `invoices/` only). |

## PoC Verification

### 1. Default / Weak Owner PIN Rejected on First-Run Setup
#### Summary
| Field | Value |
|---|---|
| Issue Type | Weak Default Credential |
| Impact | High |
| Affected File | `app/src/main/java/com/example/ui/screens/SplashAndPinScreens.kt:241` |
| Test Scenario | Attempt to configure `"1234"` on first launch instead of a non-trivial owner PIN |

#### How It Was Fixed
Removed the hardcoded `"1234"` default from `PreferencesManager`, requiring the store owner to choose and confirm a PIN on first launch while rejecting repeated/sequential patterns via `PinCrypto.isWeakPin`, then storing only a salted PBKDF2-HMAC-SHA256 hash.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Fresh app state reports `isPinConfigured = false` in `PreferencesManager.kt:50` | Opens `Create Owner PIN` setup flow |
| 2 | Owner taps `1`, `2`, `3`, `4` on `PinLoginScreen` (`PinLoginScreen` `onDigit`) | Triggers `PinCrypto.isWeakPin("1234")` at `SplashAndPinScreens.kt:241` |
| 3 | `"1234"` matches `PinCrypto.WEAK_PINS` (`PinCrypto.kt:12`) and `saveNewPin` also checks `require(!PinCrypto.isWeakPin(pin))` (`PreferencesManager.kt:65`) | **Handled Safely** (PIN cleared, error displayed, unlock blocked) |

---

### 2. Tampered JSON Backup Rejected Before Database Wipe
#### Summary
| Field | Value |
|---|---|
| Issue Type | Unverified Restore Payload |
| Impact | High |
| Affected File | `app/src/main/java/com/example/data/backup/BackupManager.kt:131` |
| Test Scenario | Modify a medicine name inside an exported JSON backup (`"Risek"` -> `"Tampered"`) and attempt restore |

#### How It Was Fixed
`BackupManager.exportToUri` and `createBackupJson` compute a SHA-256 digest of the canonical payload with `checksumSha256 = ""`, and `restoreFromJson` recomputes and verifies it with `MessageDigest.isEqual` prior to entering `db.withTransaction`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Tampered JSON string is passed to `BackupManager.restoreFromJson` (`BackupManager.kt:124`) | Moshi deserializes `PharmacyBackupPayload` |
| 2 | `computeSha256(payload)` computes digest over modified data (`BackupManager.kt:131`) | Computed hash differs from stored `checksumSha256` |
| 3 | `MessageDigest.isEqual(...)` returns `false` at `BackupManager.kt:132` | **Handled Safely** (Throws `SecurityException` before `db.withTransaction`; existing database remains intact) |

---

### 3. Expired Batch Blocked from POS Checkout
#### Summary
| Field | Value |
|---|---|
| Issue Type | Expired Medication Dispensing Bypass |
| Impact | High |
| Affected File | `app/src/main/java/com/example/data/repo/PharmacyRepository.kt:217` |
| Test Scenario | Attempt to sell 2 units of a medicine whose only remaining batch expired before `nowMillis` |

#### How It Was Fixed
`completeSale` queries `batchDao.getSellableBatchesFefo(req.medicineId, nowMillis)` (`expiryDateMillis > :nowMillis AND isDiscarded = 0 AND remainingQuantity > 0`), inspects expired-only inventory if sellable stock is insufficient, and aborts the transaction.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Cart item enters `PharmacyRepository.completeSale` (`PharmacyRepository.kt:214`) | Enters atomic `db.withTransaction` |
| 2 | `batchDao.getSellableBatchesFefo(medId, nowMillis)` returns `emptyList()` (`Daos.kt:38`, `PharmacyRepository.kt:217`) | `availableQty` evaluates to `0` |
| 3 | Checks `hasExpiredOnly && availableQty == 0` at `PharmacyRepository.kt:222` | **Handled Safely** (Throws `IllegalStateException` blocking sale; stock unchanged) |
