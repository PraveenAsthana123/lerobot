# Technology stack

> Derived from package.json, Dockerfile, CI workflow and migrations on 2026-12-24. Versions are the declared ranges, not what was verified at runtime.

## Runtime

| Item | Value |
|---|---|
| Language | TypeScript/JavaScript |
| Framework | Next.js ? |
| Node | NOT DOCUMENTED |
| Container base | no Dockerfile |
| Database | none detected |
| Schema | 0 tables in migrations |
| Local AI | none referenced |
| Styling | native CSS |
| Default port | NOT DOCUMENTED |
| Last audit build | NOT RUN (no package.json) |

## Dependencies

| Package | Declared version | Role |
|---|---|---|

## CI steps found

1. `permissions:`
1. `test -n "$HF_TOKEN"`
1. `uvx --from huggingface_hub==1.33.0 hf auth token | docker login cr.hf.co -u oauth2 --password-stdin`
1. `|`
1. `docker logout cr.hf.co`
1. `docker load -i "$RUNNER_TEMP/policy-image.tar" && rm "$RUNNER_TEMP/policy-image.tar"`
1. `|`

## Tables (from migrations)

none
