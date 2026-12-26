# TODO

## Future Enhancements & CI/CD Security
- [ ] Conduct market research on CI security and code quality tools:
  - [ ] Evaluate **GitHub Advanced Security (GHAS)** / **CodeQL** (native GitHub integration, vulnerability scanning).
  - [ ] Evaluate **SonarQube** / **SonarCloud** (code quality, test coverage analytics, code smells).
- [ ] Integrate the chosen security scanner and quality gate tools into the GitHub Actions workflow (`.github/workflows/test.yml`).

## Packaging & Type Safety
- [x] Add type stubs (`.pyi` files) and a `py.typed` marker file for PEP 561 compliance.
- [x] Update packaging configuration ([setup.py](file:///Users/prateekdagar/workspace/filetype.py/setup.py), [MANIFEST.in](file:///Users/prateekdagar/workspace/filetype.py/MANIFEST.in)) to include type stubs.
- [x] Implement package build verification (e.g. running `twine check` or `check-manifest`) in the CI pipeline.

## File Signature Coverage Expansion
- [-] Cross-reference signatures/magic bytes from other open-source libraries to port missing types (refer to [Issue #45](https://github.com/h2non/filetype.py/issues/45)):
  - [-] Check signatures in [fleep-py](https://github.com/floyernick/fleep-py/blob/master/fleep/data.json).
  - [-] Check signatures in [puremagic](https://github.com/cdgriffith/puremagic/blob/master/puremagic/magic_data.json).
  - [-] Check signatures in [fido](https://github.com/openpreserve/fido/blob/master/fido/conf/format_extensions.xml).
  - [-] Check signatures in other tools (`Whatype`, `pyfsig`, `cigma`).
- [ ] Add real/minimal binary sample files to [tests/fixtures/](file:///Users/prateekdagar/workspace/filetype.py/tests/fixtures) for newly added types (DjVu, Mobi, Pcap, Pcapng, Chm, Class, Dex) to make integration tests more realistic.

## Future Modernization & API Enhancements
- [-] Migrate completely to declarative configuration in `pyproject.toml` and remove `setup.py` once compatibility is verified.
- [ ] Implement `guess_extension_from_mime(mime)` utility to easily map a MIME type back to its corresponding extension.
- [ ] Add support for additional requested formats from community issues:
  - [ ] SVG (Scalable Vector Graphics) text/XML-based headers.
  - [ ] Audio formats (e.g. PCM, Opus).
  - [ ] Email message formats (e.g. `.msg`, `.eml`).

## Comparison vs python-magic (Feature Parity Targets)
- [ ] Implement a lightweight text/schema fallback matcher to support text-based formats (SVG, XML, JSON, CSV).
- [ ] Improve deep container inspection (traversing directory listings/namespaces inside ZIP or OLE containers) to accurately resolve nested formats.
- [ ] Implement a multiple-matches API (`guess_all(obj)`) that returns all potential matching types.
- [ ] Evaluate performance optimization techniques for database-driven signature matching (e.g., loading registry from static files into a compiled binary prefix tree or trie for fast lookup, avoiding O(N) linear class loops) [Discussion Later].

## Benchmarking & Speed Regression
- [ ] Expand the `test_benchmark.py` suite to run comparative benchmarks against `python-magic` and `puremagic`.
- [ ] Run automated benchmarks on a dedicated server (or isolated self-hosted runner) prior to each release to generate stable performance reports for release notes.
  - **Pipeline Outline**:
    - Trigger: `on: release: [published]` or tag push (`v*`).
    - Environment: `runs-on: [self-hosted, benchmark-runner]` (isolated bare-metal server to remove hypervisor/shared host noise).
    - Execution: Check out, install `pytest-benchmark`, run `pytest --benchmark-json=results.json tests/test_benchmark.py`.
    - Integration: Parse JSON and automatically update the Release description via GitHub CLI (`gh release edit`), or post a markdown speed summary using a webhook bot.



