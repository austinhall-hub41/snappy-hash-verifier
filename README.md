# snappy-hash-verifier

> Lightweight Python CLI utility (b5b2e3) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/austinhall-hub41/snappy-hash-verifier.git
cd snappy-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "alpha| beacon| ledger"
hash-verifier --verbose
```

## Highlights

- Build `0.2.6` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 austinhall-hub41.
