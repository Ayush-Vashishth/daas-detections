# daas-detections

Detection-as-code. Every Sigma rule in `rules/` was **generated automatically**
by [DaaS](https://github.com/Ayush-Vashishth/DaaS) from a CVE or threat report,
linted, and proposed here as a pull request before being deployed to Wazuh.

## How a rule gets here

```
CVE / threat report
      │
      ▼  generation engine (cloud LLM · local Ollama · offline baseline)
  Sigma rule  ──▶  Sigma linter  ──▶  pull request to this repo
                                              │
                                              ▼
                              Wazuh manager  local_rules.xml
                                              │
                                              ▼
                                   live alerts back in DaaS
```

A rule is only deployed after it passes the linter. A rule the linter rejects
fails at the Lint stage and is never pushed or deployed.

## Layout

| Path | What it holds |
|------|---------------|
| `rules/` | Generated Sigma rules, one `<uuid>.yml` per rule |

## Reviewing a rule

Each PR adds exactly one `rules/<uuid>.yml`. Worth checking:

- `logsource` matches the telemetry you actually collect
- `detection` selections are specific enough to avoid noise
- `level` is proportionate — it maps to the Wazuh rule level on deploy
  (`critical` → 15, `high` → 10, `medium` → 7, `low` → 3)
- the MITRE ATT&CK technique in `references` is the right one
