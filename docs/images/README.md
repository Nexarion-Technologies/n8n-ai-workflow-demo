# Sanitized proof images

`workflow-overview.svg` is derived from the public workflow structure.

The three execution SVGs are generated from real local runtime JSON by:

```bash
python -m scripts.render_evidence_images
```

This deliberately avoids raw n8n UI screenshots, which can expose unrelated
instance names, user details, browser state, or local infrastructure metadata.

The screenshots/ folder holds raw UI captures taken from a disposable instance of this repository Compose stack, reviewed for account names, hostnames, paths and unrelated workflows before publication. The JSON files in evidence/runtime/ remain the authoritative runtime proof.
