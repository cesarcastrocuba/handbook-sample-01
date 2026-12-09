# Change 0015 — Edition 0.6.10 on toolkit 0.23.1

Branch `claude/project-thread-440fq0` from `main`. Decision: `DEC-042` (hub `HUB-DEC-065`).

## Change

- Toolkit `0.23.1` at hub release merge `e2c99eb` (`e2c99eb8d891a8e533c3c5cd3484c66f3777b378`) in `requirements.txt` and
  `book.yaml`; profile `standard` `1.1.0` unchanged.
- `manuscript/images/lifecycle.svg`: white background (`#FFFFFF`) instead of `#F6F1E7`.
- Edition `0.6.10`: `publishing/metadata.yaml`, the Document Control version and its revision row.
- README, status, changelog and decisions name toolkit `0.23.1`.

## Commands and results

| Command | Result |
| --- | --- |
| `make check` with toolkit 0.23.1 from the hub merge | OK |
| `make full` | not run here; the release workflow builds and verifies every payload |
