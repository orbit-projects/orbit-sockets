# Development

Install development dependencies with `python -m pip install -e '.[dev]'`. Run `pytest`,
`ruff check .`, `ruff format --check .`, `mypy`, and `python -m pip_audit --skip-editable --progress-spinner off`
after upgrading setuptools to `>=84.1.0`, then run `python -m build` before a change is proposed.

Contract changes must update the bounded Python values, language-neutral schema when present,
implementation conformance suites, compatibility documentation, and release notes together. Tests
should cover size boundaries, Unicode validation, cancellation, transport flow control, close
handshake, overload, peer disconnect, and secret-safe failures using deterministic local transports.
Unit tests use deterministic local transports for contract and lifecycle behavior. They do not
establish ingress, proxy, load, or multi-instance behavior. Use hosted workflow results for CI
status and report provider-backed interoperability checks separately.
