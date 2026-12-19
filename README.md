<div align="center">
  <img src="./penelope-transparent.png" width="160" height="160" alt="Penelope in profile with a scallop shell">
  <h1>Penelope</h1>
</div>

Penelope is a Python shell handler for authorized security testing and CTFs. It manages multiple terminal sessions, resizes interactive terminals, records session transcripts and supports file transfers.

**Platforms** · Linux, macOS and FreeBSD  
**Python** · 3.6+ · Standard library only

## Quick checks

Show the installed package version and location.

```sh
python3 -m pip show penelope-shell-handler
```

Check the version in this checkout from the repository root.

```sh
grep -E '^[[:space:]]*(version|requires-python) =' pyproject.toml
```

The first command only finds packages installed in the selected Python environment. A standalone copy won't appear there.

> [!CAUTION]
> Session logs can contain passwords and tokens. Keep raw transcripts private. Standard shell connections are unencrypted.

Original project by brightio · Fork by niklasxi · [GPL-3.0-or-later](LICENSE)
