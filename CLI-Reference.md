# CLI Reference

```text
creator-ai PROMPT [--domain writing|visual|music|voice]
                   [--backend reference|text] [--seed INTEGER]
                   [--workflow] [--workspace PATH] [--key PATH]
                   [--passphrase VALUE] [--creator-id ID]
                   [--creator-name NAME] [--title TITLE]
                   [--constraints JSON] [--output PATH]
```

Special prompt values:

| Command | Behavior |
| --- | --- |
| `creator-ai provision-text` | Explicitly downloads the pinned optional text model. |
| `creator-ai validate-registry` | Loads the local registry and prints policy allow/deny results. |

Use `--workflow` with a regular prompt to execute the signed lifecycle described in [[Offline Workflows]]. The command prints a JSON object containing the generation ID, output hash, and export path.

`--backend text` is valid only for writing and requires optional dependencies plus a provisioned model cache. The deterministic backends need neither.
