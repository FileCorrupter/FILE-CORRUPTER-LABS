# FC-LAB-005 | Web Application Security

**FILE CORRUPTER LLC** | THINK. HACK. DEFEND.

| Difficulty | Duration | Environment |
|---|---|---|
| Intermediate | 30–45 minutes | Local computer; Python 3 standard library |

## Mission

Review the access-control logic of a fictional customer portal. Identify why authentication alone cannot protect private records, then repair the authorization policy and verify the fix with regression tests.

**Scope:** This exercise is an offline simulation, not a deployed web application. Use only the supplied synthetic users and records. Do not test external sites or real accounts without explicit authorization.

## Learning objectives

- Explain authentication versus authorization.
- Identify broken object-level access control in application logic.
- Implement a deny-by-default policy for user-owned resources.
- Test allowed and denied requests, including unknown users and records.

## 1. Trace the request

```mermaid
flowchart LR
    A[Request] --> B{Authenticated?}
    B -- No --> C[401]
    B -- Yes --> D{Authorized for object?}
    D -- No --> E[403 or concealed 404]
    D -- Yes --> F[Return permitted record]
```

Authentication establishes identity; authorization decides what that identity may do. A session may be valid while a request for another user's record is not permitted.

## 2. Review the vulnerable policy

Create an empty folder `fc-lab-005`. Save the following code as `access_control.py`. All values are invented; there are no passwords, network requests, or real customer records.

```python
USERS = {'alice', 'bob'}
RECORDS = {
    101: {'owner': 'alice', 'content': 'Training invoice A'},
    202: {'owner': 'bob', 'content': 'Training invoice B'},
}

def vulnerable_read(user, record_id):
    if user not in USERS:
        return 401, None
    record = RECORDS.get(record_id)
    if record is None:
        return 404, None
    # BUG: the record's owner is never checked.
    return 200, record['content']

if __name__ == '__main__':
    status, _ = vulnerable_read('alice', 202)
    print('Cross-account access status:', status)
    assert status == 200  # Demonstrates the simulated flaw.
```

Run `python access_control.py` or `python3 access_control.py`.

**Expected:** status `200` for a record owned by a different synthetic account. This illustrates broken access control, not an authentication bypass.

## 3. Implement the secure policy

Add this function to the same file. It treats `user` as a trusted identity supplied by a hypothetical authentication layer, not a client-controlled username. In a real application, derive identity from a verified server-side session or appropriately validated token.

```python
def secure_read(user, record_id):
    if user not in USERS:
        return 401, None
    record = RECORDS.get(record_id)
    # Conceal resource existence from unauthorized users.
    if record is None or record['owner'] != user:
        return 404, None
    return 200, record['content']
```

The policy intentionally returns the same status for absent and unauthorized records. That is a design choice for this simulation; other applications may use `403` when resource existence need not be concealed.

## 4. Test the repaired policy

Create `test_access_control.py` in the same directory:

```python
import unittest
from access_control import secure_read

class AccessControlTests(unittest.TestCase):
    def test_alice_own_record(self):
        self.assertEqual(secure_read('alice', 101),
                         (200, 'Training invoice A'))
    def test_bob_own_record(self):
        self.assertEqual(secure_read('bob', 202),
                         (200, 'Training invoice B'))
    def test_alice_cannot_read_bob(self):
        self.assertEqual(secure_read('alice', 202), (404, None))
    def test_bob_cannot_read_alice(self):
        self.assertEqual(secure_read('bob', 101), (404, None))
    def test_anonymous(self):
        self.assertEqual(secure_read(None, 101), (401, None))
    def test_unknown_identity(self):
        self.assertEqual(secure_read('unknown', 101), (401, None))
    def test_missing_record(self):
        self.assertEqual(secure_read('alice', 999), (404, None))

if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Run `python -m unittest -v` (or `python3 -m unittest -v`).

**Expected:** seven passing tests. A passing owner test alone is not sufficient; the denied cases demonstrate enforcement across account boundaries.

## 5. Defensive review and reporting

| Control | Review question |
|---|---|
| Authentication | Is the identity established by a trusted mechanism? |
| Authorization | Is access evaluated for the specific action and object on every request? |
| Logging | Are denied access events recorded without exposing sensitive contents? |
| Regression tests | Do cross-account read, update, delete and list operations have negative tests? |
| Least privilege | Are permissions restricted to what is actually required? |

Write a finding describing the root cause, observed impact in the simulation, remediation and test evidence. Do not assign a production severity rating without knowing the affected data, exposure and surrounding controls.

## Knowledge check

1. Why does a valid login not authorize every record?
2. Would hiding a button in the UI fix the flaw?
3. Would random or unpredictable record IDs replace authorization?
4. Why are negative tests essential?

<details><summary>Answer key</summary>

1. Authentication establishes identity; object-specific authorization determines permitted access.
2. No. Enforcement must occur server-side.
3. No. Unpredictable IDs may reduce guessing but do not enforce permissions.
4. They verify the system rejects actions that must not be allowed.

</details>

## References

- [OWASP Top 10](https://owasp.org/Top10/)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html)

Copyright © 2026 FILE CORRUPTER LLC. Educational use in authorized environments only.
