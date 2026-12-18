# UAReady — Internationalised Email & Domain Validation

**UA Adaptation and Hackathon Nepal 2026 — Technical Track**

> Accept `राम@नेपाल.नेपाल` as a valid email. Validate it. Normalise it. Send through it.

UAReady is a Python library, CLI tool, and HTTP API that validates internationalised email addresses and domain names across scripts (Devanagari, Latin, Arabic, Cyrillic, CJK) conforming to SMTPUTF8, EAI, and IDNA2008 standards.

---

## Quick Start

```bash
# 1. Clone & install
git clone https://github.com/atul-dhital/ICANN-Hackthon.git
cd ICANN-Hackthon
pip install -r requirements.txt

# 2. Run tests (15 tests — 6 valid emails, 9 invalid, 6 domains, standards compliance)
python -m unittest tests.test_uaready -v

# 3. Try the CLI
python -m uaready राम@नेपाल.नेपाल --lang ne
python -m uaready ram@example.np --mx --json

# 4. Launch the browser demo
python -m uaready.server
# → http://127.0.0.1:8080
```

---

## Standards Implemented

| Standard | What UAReady Does |
|---|---|
| **RFC 6531 — SMTPUTF8** | Flags mailboxes requiring SMTPUTF8-capable servers |
| **RFC 6532 — EAI** | Accepts Unicode in local part per EAI spec |
| **RFC 5321 — SMTP** | Enforces 64-octet local, 253-octet domain, 254-octet total, 63-octet label limits |
| **RFC 5891 / IDNA2008** | Encodes domains via `idna` library (non-transitional) |
| **UTS #46** | Compatibility mapping before IDNA encoding |
| **Unicode NFC (UAX #15)** | Input normalised before comparison or encoding |
| **UTS #39** | Mixed-script homograph risk warning |

---

## Scripts Supported

| Script | Example | Status |
|---|---|---|
| **Devanagari** 🇳🇵 | `राम@नेपाल.नेपाल` | ✅ Priority — Nepal relevance |
| **Latin** | `ram@example.np` | ✅ Tested |
| **Arabic** | `محمد@مثال.السعودية` | ✅ Tested |
| **Cyrillic** | `иван@почта.рф` | ✅ Tested |
| **CJK** | `用户@例子.中国` | ✅ Tested |

Any script supported by IDNA2008 and `unicodedata` is accepted.

---

## Delivery Modes

### 1. Python Library (importable module)

```python
from uaready import validate_email, validate_domain

r = validate_email("राम@नेपाल.नेपाल")
print(r.ok)                  # True
print(r.domain_ascii)        # xn--11b7c.xn--11b7c
print(r.smtputf8_required)   # True
print(r.scripts)             # ['Devanagari']

# Localised errors (en, ne, hi, ar)
bad = validate_email("user@@example.com", lang="ne")
print(bad.errors)            # ['इमेलमा एक भन्दा बढी '@' छन्।']
```

### 2. CLI

```bash
python -m uaready ram@example.np                          # human output
python -m uaready राम@नेपाल.नेपाल --lang ne --json       # JSON + Nepali errors
python -m uaready नेपाल.नेपाल --domain                    # domain-only mode
python -m uaready ram@gmail.com --mx                       # DNS MX lookup
python -m uaready ram@example.com --diagnose               # pyIsEmail per-RFC codes
echo "user@example.np" | python -m uaready                 # pipe/stdin mode
```

### 3. HTTP API + Browser Demo

```bash
python -m uaready.server    # → http://127.0.0.1:8080
```

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | Browser demo (real-time validation widget) |
| `POST` | `/api/validate` | Validate email or domain |
| `POST` | `/api/mx` | DNS MX record lookup |
| `POST` | `/api/send` | Live SMTPUTF8 email send |
| `GET` | `/api/health` | Health check |

```bash
curl -s -X POST http://127.0.0.1:8080/api/validate \
     -H 'Content-Type: application/json' \
     -d '{"value": "राम@नेपाल.नेपाल"}' | jq
```

---

## Stretch Goals Achieved

- ✅ **Multiple scripts** — Devanagari, Arabic, Cyrillic, CJK beyond Latin
- ✅ **Live SMTPUTF8 email sending** — via CLI (`--send-test`) or API (`/api/send`)
- ✅ **Browser demo** — real-time validation widget at `/`
- ✅ **Mail compose UI** — full email composition frontend at `/mail/`
- ✅ **DNS MX lookup** — verifies IDN domain resolution (`--mx` flag)
- ✅ **pyIsEmail diagnostics** — per-RFC diagnosis codes (`--diagnose` flag)

---

## Test Suite

```bash
python -m unittest tests.test_uaready -v
```

**15 tests** covering:

| Category | Count | Examples |
|---|---|---|
| Valid emails | 6 | `राम@नेपाल.नेपाल`, `محمد@مثال.السعودية`, `иван@почта.рф`, `用户@例子.中国` |
| Valid domains | 6 | `नेपाल.नेपाल`, `مثال.السعودية`, `почта.рф`, `例子.中国`, punycode A-label |
| Invalid emails | 9 | empty, no `@`, double `@`, spaces, dot errors, IDNA failures |
| Invalid domains | 5 | empty, hyphen position, spaces, overlength labels |
| Standards compliance | — | NFC normalisation, IDNA punycode round-trip, SMTPUTF8 flag, IDN flag, Nepali localisation, octet limits, script detection |

---

## Nepal Relevance

- **`.नेपाल`** (Devanagari ccTLD) round-trips cleanly to A-label (`xn--11b7c`) and back
- **Devanagari mailbox names** (e.g. `राम@`) accepted per RFC 6532, flagged as needing SMTPUTF8
- **Error messages localised to Nepali** (`--lang ne`) — e.g. `"इमेलमा एउटा मात्र '@' चिन्ह हुनुपर्छ।"`
- Supports Nepal's digital identity goal of `.नेपाल` domain adoption

---

## Repository Layout

```
uaready/
  __init__.py          Public API (validate_email, validate_domain, lookup_mx)
  validator.py         Core validation engine (email-validator + idna + pyIsEmail)
  errors.py            Localised messages (en, ne, hi, ar)
  cli.py               CLI interface (python -m uaready)
  server.py            Flask API + browser demo
  sendmail.py          Live SMTPUTF8 email sending
  static/index.html    Browser validation demo
frontend/              Mail compose UI
tests/
  test_uaready.py      Full test suite
```

---

## Dependencies

| Package | Purpose |
|---|---|
| `email-validator` | RFC 6531/6532 email validation engine |
| `pyIsEmail` | Optional per-RFC diagnosis codes |
| `idna` | IDNA2008/UTS#46 domain encoding |
| `dnspython` | MX record lookup (stretch goal) |
| `flask` | HTTP API and browser demo |

---

## Known Limits

- **Quoted local parts** accepted but inner character set not strictly verified
- **DNSSEC / MTA-STS** out of scope — MX lookup confirms records exist only
- **Display-name parsing** (`"राम" <ram@…>`) not handled; strip first
- **Confusable/homograph detection** handled by sibling `sushasan.py` tool

---

## License

Apache 2.0

**Last Updated:** 2026-12-18
