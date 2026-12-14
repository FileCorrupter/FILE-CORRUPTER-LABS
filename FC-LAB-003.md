# FC-LAB-003 | Digital Forensics: Hidden Data

**FILE CORRUPTER LLC** | THINK. HACK. DEFEND.

| Difficulty | Duration | Environment |
|---|---|---|
| Beginner | 25–35 minutes | Local computer; Python 3 standard library |

## Mission

A fictional incident responder receives an image called `evidence.jpg`. The sender claims it is an ordinary picture. Identify its real format, locate an unexpected embedded note, and show that your analysis did not modify the evidence.

**Scope:** Generate your own synthetic evidence below. Never inspect private files without authorization. This exercise is not a substitute for a formal forensic acquisition or legal chain of custody.

## Learning objectives

- Distinguish a filename extension from a file signature.
- Calculate and compare SHA-256 hashes.
- Identify readable strings and file metadata without treating either as proof of authorship.
- Document observations separately from conclusions.

## 1. Understand the evidence workflow

```mermaid
flowchart LR
    A[Acquire] --> B[Hash original]
    B --> C[Create working copy]
    C --> D[Examine copy]
    D --> E[Verify hashes]
    E --> F[Report findings]
```

An extension is a naming convention; a signature is a recognizable byte pattern. A hash is a digest of the bytes and can help detect changes. A matching digest does not prove where a file came from or who created it.

## 2. Create the training evidence

Create a new empty directory named `fc-lab-003`. Save the following as `create_evidence.py` in that directory. Run `python create_evidence.py` (or `python3 create_evidence.py` on systems where required). The script refuses to overwrite an existing evidence file.

```python
from pathlib import Path
import base64

# A tiny GIF image, intentionally given the wrong extension.
gif = base64.b64decode(
    'R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7'
)
# Synthetic training note after the GIF trailer.
note = b'\nFC-LAB-003: REVIEW REQUIRED\n'
with Path('evidence.jpg').open('xb') as f:
    f.write(gif + note)
print('Training evidence created.')
```

The trailing text is a synthetic anomaly, not a real secret. Some viewers may ignore or reject trailing bytes. No image viewer is needed.

## 3. Examine the working copy

Save as `examine.py` and run from the same directory:

```python
from pathlib import Path
from datetime import datetime, timezone
import hashlib
import re

original = Path('evidence.jpg')
copy = Path('working-copy.bin')

def digest(p):
    return hashlib.sha256(p.read_bytes()).hexdigest()

before = digest(original)
with copy.open('xb') as f:
    f.write(original.read_bytes())
raw = copy.read_bytes()
print('Original SHA-256:', before)
print('Copy SHA-256:    ', digest(copy))
print('Bytes:', len(raw))
print('Signature:', raw[:6])
print('Modified UTC:', datetime.fromtimestamp(
    original.stat().st_mtime, timezone.utc).isoformat())
for match in re.finditer(rb'[ -~]{8,}', raw):
    print('Printable text at offset', match.start(), ':',
          match.group().decode('ascii'))
assert before == digest(original) == digest(copy)
print('PASS: original and working copy bytes match.')
```

**Expected results:** The signature is `GIF89a`, despite the `.jpg` extension. The printable text includes `FC-LAB-003: REVIEW REQUIRED`. The final integrity check passes. The timestamp is local filesystem metadata displayed in UTC and will differ between learners.

On Linux, optional equivalent inspection tools include `file evidence.jpg`, `sha256sum evidence.jpg`, and `strings working-copy.bin`. On Windows PowerShell, `Get-FileHash evidence.jpg -Algorithm SHA256` provides a second hash implementation.

## 4. Demonstrate integrity detection

Compare a modified byte sequence in memory; never change the original or working copy:

```python
from pathlib import Path
import hashlib

raw = Path('working-copy.bin').read_bytes()
changed = raw + b'X'
print(hashlib.sha256(raw).hexdigest())
print(hashlib.sha256(changed).hexdigest())
assert hashlib.sha256(raw).digest() != hashlib.sha256(changed).digest()
```

The two digests differ. Hashing detects a byte change but does not identify the cause or intent of that change.

## 5. Investigation report

Complete the following table in your own notes:

| Field | Your finding |
|---|---|
| Evidence identifier | FC-003-E01 |
| Original filename and acquisition method | |
| Acquisition time (UTC) | |
| SHA-256 before analysis | |
| SHA-256 after analysis | |
| Actual file signature | |
| Unexpected text and byte offset | |
| Limitations and recommended next steps | |

**Defensive lesson:** Validate uploaded file types on the server using appropriate format parsers and size limits; do not trust extensions alone. Preserve evidence before investigating suspected incidents.

## Knowledge check

1. Why does a `.jpg` extension not prove that a file is JPEG?
2. What does a matching SHA-256 digest establish, and what does it not establish?
3. Why should analysis occur on a working copy?
4. Does unexpected printable text prove malicious intent?

<details><summary>Answer key</summary>

1. Extensions can be renamed independently of the actual bytes.
2. Matching digests support byte integrity; they do not prove authorship, authenticity or authorization.
3. To reduce the risk of altering the original evidence.
4. No. Context and corroborating evidence are necessary.

</details>

## References

- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html)

Copyright © 2026 FILE CORRUPTER LLC. Educational use in authorized environments only.
