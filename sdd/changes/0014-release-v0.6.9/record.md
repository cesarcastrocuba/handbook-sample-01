# Change 0014 — Edition 0.6.9 on toolkit 0.23.0: the GitHub edition

Branch `claude/project-thread-n8c4un` from `main`. Decision: `DEC-041` (hub `HUB-DEC-063`).

## Change

- Toolkit `0.23.0` at hub release merge `7bbb285` (`7bbb285c507274f32ec2dbfaca16f191687f571e`) in
  `requirements.txt` and `book.yaml`; profile `standard` `1.1.0` unchanged.
- `.github/workflows/release.yml`: with a toolkit that offers `--github-edition`, a final release
  also replaces the `read` branch with the GitHub edition.
- Edition `0.6.9`: `publishing/metadata.yaml`, the Document Control version and its revision row.
- README links the `read` branch; setup, status, changelog and decisions name toolkit `0.23.0`.

## Commands and results

| Command | Result |
| --- | --- |
| `make check` with the toolkit installed from `requirements.txt` in a venv outside the repository | OK |
| `make full` | not run here; the release workflow builds and verifies every payload |
