# Brechly fork of ARTEX

This fork runs ARTEX **v0.7.1** unchanged, as used by Brechly
(https://brechly.mockaagency.com). It is published to meet the AGPL-3.0:
users of Brechly can get the complete corresponding source of the ARTEX
version running behind the service here.

Changes from upstream `BaaRai/ARTEX` tag `v0.7.1`:

- `docker-compose.brechly.yml`: deployment override (no published ports,
  internal network, sandbox required, task token budget, scanner User-Agent).
- This file.

No Go or web source file is modified.
