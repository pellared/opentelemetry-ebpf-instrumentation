# Weaver registry-selection GitHub E2E sandbox

Temporary, isolated fixtures for upstream [PR #4628](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/4628), source commit `f1af0c07b894a0aa261afac57fcaa316eae4109b`.

The fixed reusable workflow is copied verbatim except for allowing this fork's repository name. The old-registry control uses the pre-fix workflow from `de3452f`, with a separate name/concurrency/artifact prefix. The coverage CLI, Makefile, fetch script, image pin and compact report template are production files. The application build is replaced with a two-metric registry and real Weaver live-check sample ingestion, so this tests GitHub orchestration and registry selection without running the full product integration matrix.

PR cases: baseline passes; an added metric without a sample fails fixed coverage while the old control passes; adding the sample passes both. Push cases exercise the production workflow_run listener with all three contributing workflow names.

The fork's original default branch is `main`; restore it after the tests complete. Keep this branch and demonstration PRs as linked evidence.

Prepared with Codex assistance.
