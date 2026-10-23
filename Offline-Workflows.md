# Offline Workflows

The `--workflow` mode executes an offline lifecycle: creator registration, authorization, policy evaluation, deterministic generation, evaluation, approval, provenance storage, and certified export.

```bash
creator-ai "A forest at dawn" --workflow --domain visual --workspace .creator-ai \
  --key creator-key.pem --passphrase change-me --title "Dawn study" \
  --output dawn.svg --seed 42
```

The key is created once as an encrypted Ed25519 private-key file. In production, invoke the CLI from a wrapper that supplies the passphrase securely rather than placing it in shell history.

## Domain outputs

| Domain | Deterministic backend | Export |
| --- | --- | --- |
| `writing` | Template reference backend | UTF-8 text |
| `visual` | Procedural SVG backend | `.svg` |
| `music` | MIDI sequence backend | `.mid` |
| `voice` | Sine-wave performance placeholder | `.wav` |

The `--constraints` option accepts a JSON object. Visual workflows accept a `palette` list. Music workflows accept `tempo` from 30 to 300 BPM. Every domain accepts `--seed` for repeatable output.

These outputs are deterministic demonstrations, not trained creator models. Voice output never represents a real person or a public pretrained voice identity.
