# cmdpal-workflows

Shared reusable GitHub Actions workflows for the CmdPal extension repos
(`maoyeedy/command-palette-*`). Public so the public extension repos can
call them; contains no secrets - signing and Partner Center secrets stay in
the caller repositories and are passed explicitly.

- `release-msix.yml` (`workflow_call`): validate -> build-sign-release ->
  store-publish (opt-in, post-launch updates only; first Store submission
  is web-only per Microsoft rules). Per-product values are caller inputs.
