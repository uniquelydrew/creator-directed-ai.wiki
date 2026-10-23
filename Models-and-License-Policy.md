# Models and License Policy

`models/registry.json` is an offline registry of model IDs, immutable repository revisions, declared licenses, supported domains, source and license URLs, attribution, and consent requirements.

Validate the shipped registry without network access:

```bash
creator-ai validate-registry --registry models/registry.json
```

`LicensePolicy` allows declared Apache-2.0, MIT, BSD-3-Clause, and CC0-1.0 licenses by default, requires a declared supported domain, and rejects consent-required records unless independent consent has been verified.

This policy validates local metadata consistency only. It does not fetch model cards, validate model binaries, prove training-data rights, or decide legal permission. Keep the framework license separate from model weights, adapters, datasets, and generated outputs.

The optional default text model is explicitly provisioned at a pinned upstream revision. Weights are never bundled and are never downloaded implicitly during import or inference.
