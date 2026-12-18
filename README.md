# Linaro AI agent plugins

Marketplace of the AI agent plugins published by Linaro.

| Plugin | Description | Source |
|--------|-------------|--------|
| `lava` | Query and drive a [LAVA](https://docs.lavasoftware.org/) instance: jobs, logs, results, devices, device-types and workers. | [lavacli](https://gitlab.com/lava/lavacli/-/tree/master/plugin) |
| `laa` | Drive a [LAA](https://hub.linaro.com/library/laa/laa) and the board connected to it: power, buttons, USB, serial consoles and files. | [laam](https://gitlab.com/Linaro/lava/appliance/laam/-/tree/main/plugin) |
| `tuxsuite` | Build and test Linux kernels and Yocto/OE images at scale in the cloud with [TuxSuite](https://tuxsuite.com/): builds, tests, plans, logs, artifacts and patch series. | [tuxsuite](https://gitlab.com/Linaro/tuxsuite/-/tree/master/plugin) |

## Install

In Claude Code:

```
/plugin marketplace add Linaro/marketplace
/plugin install lava@linaro
/plugin install laa@linaro
/plugin install tuxsuite@linaro
```

In Codex:

```shell
codex plugin marketplace add Linaro/marketplace
```

then install the plugins from the `linaro` marketplace in `/plugins`.

## Adding a plugin

Add an entry to both `.claude-plugin/marketplace.json` (Claude Code) and
`.agents/plugins/marketplace.json` (Codex), pointing at the folder of the
plugin in its own repository.
