# flow-hash-verifier

> Lightweight Python CLI utility (24fae7) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/janalehmann/flow-hash-verifier.git
cd flow-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "nord| vertex| prism"
hash-verifier --verbose
```

## Highlights

- Build `0.6.4` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 janalehmann.
