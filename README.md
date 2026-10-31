# s10e renovate config

Repositories extend this as `local>s10e/renovate-config`.

`default.json` is the whole preset: base presets, shared package rules, labels and semantic commits. It is self-contained, apart from the aqua preset it extends explicitly.

The three `.json5` files are the copies consumed by the GitHub mirror through `github>s10e-hq/renovate-config:*`, which is what the GitHub Renovate instance resolves. Editing them here does not affect GitLab repos. Make GitLab-wide changes in `default.json`.
