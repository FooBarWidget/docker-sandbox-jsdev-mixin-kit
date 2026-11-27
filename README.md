This is a Docker Sandbox mixin kit (v3) that provides JavScript development tooling with security hardening.

Software:

- NPM
- Yarn
- PNPM
- Bun

Configuration:

- Adds ~/.bun/bin to PATH
  - Note that this only works when /etc/bash.bashrc is sourced, so it won't work out of the with `sbx exec`. To address this, run the command via a bash wrapper that sources /etc/bash.bashrc:

    ```bash
    sbx exec $SANDBOX_NAME -- bash -c 'source /etc/bash.bashrc; source ~/.bashrc; exec "$@"' -- your command here
    ```

Security hardening:

- Configures minimum release age. Default is 7 days, customizable with `min_release_age_days`.

## Usage

Add me to your Docker Sandbox allowed sources, like this:

```bash
sbx settings set kit.allowedSources '["docker.io/","dhi.io/","github.com/FooBarWidget/"]'
```

Then in your `sbxenv.yaml`:

```yaml
kits:
  # Replace 'v1.0.0' with the latest Git tag
  - source: "git+https://github.com/FooBarWidget/docker-sandbox-jsdev-mixin-kit.git#ref=v1.0.0"
    args:
      min_release_age_days: "12" # default: "7"
```
