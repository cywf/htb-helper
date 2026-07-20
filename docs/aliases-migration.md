# Aliases HTB Migration Notes

HTB tooling that previously lived under `cywf/aliases/htb` is now owned here in `cywf/htb-helper`.

## Source repository

- Former source: <https://github.com/cywf/aliases/tree/main/htb>
- Target owner: <https://github.com/cywf/htb-helper>

## Migrated responsibilities

- HTB setup workflow and directory scaffolding
- Nmap scan helpers
- Payload generation helpers
- Error handling helpers
- HTB/CTF usage documentation

## Related aliases issues

The following `cywf/aliases` issues should be tracked here going forward:

- `cywf/aliases#35` — HTB cross-module import errors
- `cywf/aliases#33` — Python version documentation
- `cywf/aliases#22` — Metasploit Framework requirement documentation
- `cywf/aliases#21` — subprocess error handling in HTB scripts

## Verification expectations

Before reporting HTB work complete, run at minimum:

```bash
python3 -m py_compile main.py setup.py nmap_payload_gen.py tools.py error_handling.py config.py cli.py
```

When changing the Astro site, also validate the `site/` project using the package scripts in `site/package.json`.
