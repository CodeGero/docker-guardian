# Docker Guardian

Lint Dockerfiles for security and best-practice issues with Hadolint.

## What it does
Downloads a pinned Hadolint release, scans every `Dockerfile*` under `path`, and reports rule violations. Fails the workflow when `fail-on-error` is true.

> Requires a **Linux** runner (Hadolint is installed via the package manager).

## Usage
```yaml
- uses: CodeGero/docker-guardian@v1
  with:
    path: '.'
    fail-on-error: 'true'
```

## Inputs
| Input | Required | Default | Description |
|---|---|---|---|
| `path` | no | `.` | Path to a Dockerfile or directory. |
| `fail-on-error` | no | `true` | Fail the workflow on issues found. |

## Checks
Latest-tag usage, running as root, missing `HEALTHCHECK`, apt cache hygiene, and other Hadolint rules.

## License
MIT — free to use. Premium support via [Gumroad](https://kryptorious.gumroad.com/l/jbvet).
