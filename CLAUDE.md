# SonarQube Scanner

Docker image with Node.js + Java JRE + sonarqube-scanner CLI. Used by all repo CI pipelines for SonarQube analysis.

## Image

`git.pmon.dev/schnappy/sonar-scanner:latest`

Contains: node:26-bookworm-slim + Adoptium's Temurin 21 JRE + sonarqube-scanner 4.4.0 (npm global; the Dockerfile says
why it is pinned).

## How it is built (`.woodpecker/cd.yaml`)

Rootless BuildKit (ci-tools' `buildkit` image), under the node's `ci-buildkit` AppArmor and seccomp profiles - ops'
`tasks/node-config.yml` puts them on the node; without them the build step's pod is refused and waits for the
pipeline's timeout. On a push to `main`: built and pushed as `:<full sha>`, smoke-tested (the scanner and its Java, as
uid 1000), and only then `:latest` moved to that digest (ci-tools' `ci-promote-latest`). A manual pipeline on a branch
does the same and moves nothing - how a change to the build is proven before its merge.

## Rollback

`:latest` broken (every repo's sonar step failing): copy a good build back, by its sha in the registry
(`crane auth login git.pmon.dev -u <user> --password-stdin`, then
`crane copy git.pmon.dev/schnappy/sonar-scanner:<good sha> git.pmon.dev/schnappy/sonar-scanner:latest`), then fix
forward.

## Usage in pipelines

```yaml
- name: sonar
  image: git.pmon.dev/schnappy/sonar-scanner:latest
  commands:
    - sonar-scanner -Dsonar.qualitygate.wait=true
```

## Full Infrastructure Docs

See `schnappy/ops` repo `CLAUDE.md` for complete infrastructure documentation.
