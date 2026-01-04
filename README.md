# Documentation Index

All project documentation lives under `docs/`. Use this index to find the right guide quickly.

## Getting Started
- [USER_GUIDE.md](USER_GUIDE.md) - End-user usage for validation, repair, and reporting
- [ERROR_CODES.md](ERROR_CODES.md) - Error code catalog and severity guidance
- [SPEC.md](SPEC.md) - High-level specs for EPUB/PDF validation behavior

## Architecture
- [ARCHITECTURE.md](ARCHITECTURE.md) - Hexagonal architecture overview and system flow
- [adr/](adr/) - Architecture Decision Records (one decision per file)

## Wiki
- [docs/](.) - GitHub wiki source (sync with `make wiki-update`)

## CLI
- [USER_GUIDE.md](USER_GUIDE.md) - CLI usage and flags
- [adapters/reporter/README.md](adapters/reporter/README.md) - Reporting formats and configuration details

## Validation and Repair
- [specs/](specs/) - EPUB and PDF validation specifications
- [adapters/epub/README.md](adapters/epub/README.md) - EPUB validator documentation
- [adapters/pdf/README.md](adapters/pdf/README.md) - PDF validator documentation
- [PDF_REPAIR_IMPLEMENTATION.md](PDF_REPAIR_IMPLEMENTATION.md) - Repair implementation detail and safety rules

## Testing and Benchmarks
- [TEST_SUITE.md](TEST_SUITE.md) - Test strategy and how to run the full suite
- [tests/README.md](tests/README.md) - Test structure and fixtures
- [testdata/README.md](testdata/README.md) - Fixture generator details
- [BENCHMARKING.md](BENCHMARKING.md) - Benchmark execution guide
- [BENCHMARK-QUICK-REF.md](BENCHMARK-QUICK-REF.md) - Benchmark command cheat sheet

## CI/CD and Tooling
- [CI.md](CI.md) - CI/CD pipeline overview
- [CI_QUICKSTART.md](CI_QUICKSTART.md) - Fast setup for local validation
- [CICD_SETUP.md](CICD_SETUP.md) - Pipeline implementation details
- [scripts/README.md](scripts/README.md) - Script helpers and automation
