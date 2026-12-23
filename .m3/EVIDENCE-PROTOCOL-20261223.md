# M3 progressive evidence protocol

This repository-local copy records the shared M3 working convention. It is domain-neutral: keep project-specific requirements, sources, assets, fixtures and reports in their owning repository.

## Bounded passes

Give every bounded research, requirements, architecture, implementation, test, benchmark, visual or pitch-claim refinement a stable ID. Preserve prior evidence append-only. Extend the existing owner and contract before introducing a parallel store or abstraction.

## Evidence receipt

For each pass record: scope, baseline commit, inputs and SHA-256 hashes; stable source, requirement, decision, test, claim and artifact IDs; canonical source URLs, access date, licence/terms and field-level provenance; changed paths, output hashes and before/after comparison; exact commands, toolchain/environment, logs and test outcomes; PASS, FAIL, BLOCKED or NOT_RUN status for each applicable gate; unresolved risks, limitations, recovery and rollback instructions.

## Promotion gates

1. Inventory existing file/package/module/API owners, contracts and tests.
2. Qualify sources and donor licences before reuse; preserve provenance.
3. Trace each requirement to an implementation owner and positive, negative, no-op, drift/refusal, idempotence and failure tests where applicable.
4. Preserve public behaviour, API/ABI/serialization/JNI contracts unless a separate approved change explicitly revises them.
5. Change one bounded component at a time; retain the previous implementation and a tested rollback.
6. Run formatting/static analysis, compilation, unit/property/integration tests, and the complete applicable reactor/CI.
7. Distinguish local checks, hosted CI, measured benchmarks, external certifications and human approvals. Never infer one from another.
8. Promote serially only after applicable gates pass. Never rewrite failed evidence to make a gate green.

## Visual and artifact handling

Keep editable originals (SVG/diagram source) beside rendered outputs. Record creator/source, licence/permission, attribution, generation or editing parameters, alt text, synthetic/conceptual status and SHA-256. Do not import unlicensed maps, screenshots, photos, generated assets or donor materials. Keep large artifacts in repository-supported storage with immutable references and a manifest.

## Repository boundary

Only this generic protocol belongs in unrelated repositories. Domain-specific requirements, research, diagrams, sample data, test fixtures and reports stay with their owning project. Never copy credentials, secrets or private conversation exports into source control.
