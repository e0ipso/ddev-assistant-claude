# ddev-assistant-claude

This DDEV add-on installs Claude Code in the web container and seeds it from the host's `~/.claude/` on every start.

<!-- >>> kenkeep:kk-index >>> -->
You are required to load [.ai/kenkeep/ENTRY.md](.ai/kenkeep/ENTRY.md), the small curated entry catalog for this repo. Enter there and descend using progressive disclosure principles.

> kenkeep navigation: the injected body above is the root index node, the top-level catalog of branches and root-level leaves. Do not expect the whole knowledge base here; descend on demand. Read the root index node, pick one or more branches whose intent and tags match your task (several branches can be relevant), and read those branch `index.md` nodes. Descend further only where the task needs it, opening only the leaves you have confirmed are relevant. Follow each leaf's `relates_to` and `depends_on` cross edges to reach related leaves in other branches. You decide how deep to go per branch.
<!-- <<< kenkeep:kk-index <<< -->

Evaluate my claims on their merits. Push back when the evidence warrants it, and explain why.

## Preserve these behaviors

- Keep DDEV >= v1.24.10 and `Lullabot/ddev-gitleaks` in `install.yaml`. DDEV installs the dependency for non-blocking scans of the container environment and project `.env` files.
- In `web-build/Dockerfile.assistant-claude`, copy the standalone binary with `cp -L` to `/usr/local/bin/claude`. DDEV recreates the user's home on restart. The binary must stay on PATH even for non-interactive `ddev exec`.
- In `docker-compose.assistant-claude.yaml`, mount the host's `~/.claude/` read-only at `/mnt/ddev-assistant-claude-seed/`. Compose expands `${HOME}` on the host, so using it in the target breaks mirroring on macOS. Never mount individual files into the runtime directory.

### Startup hooks in `config.assistant-claude.yaml`

1. Before start, create the host's `~/.claude/` if missing (`exec-host`).
2. After start (`exec`), warn and leave the runtime directory untouched if the seed is missing. Otherwise replace the container's `~/.claude/` from the seed, removing container-only files even when the seed is empty.
3. Give the web user ownership of the writable copy. Set the directory mode to `700` and `.credentials.json` to `600` if present.

## Test on the host

Run BATS from the repository root on the host, outside the devcontainer. You need Docker, DDEV, bats-core, bats-assert, bats-file and bats-support.

The suite deletes and recreates the DDEV project `test-ddev-assistant-claude` and writes temporary fixtures under the host's `~/.claude/`.

```bash
# Skip GitHub Releases locally
bats ./tests/test.bats --filter-tags '!release'

# Local debugging
bats ./tests/test.bats --filter-tags '!release' --show-output-of-passing-tests --verbose-run --print-output-on-failure

# Full suite including installation from GitHub Releases
bats ./tests/test.bats
```

CI tests DDEV stable and HEAD, but skips Markdown-only pushes and pull requests.

## Commits

Use Conventional Commits. Omit co-author trailers, AI attribution and private Sift ticket IDs (`commitlint.config.cjs`).
