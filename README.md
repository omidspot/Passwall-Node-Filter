# luci-app-pwfilter

**English** | [فارسی](README.fa.md)

Passwall / Passwall 2 node filter for OpenWrt. It pulls random batches of configs from your subscriptions, tests each one through its real core (Xray or sing-box), and keeps only the healthy ones in a Passwall node group. A LuCI page under **Services → Passwall Node Filter** controls everything.

Current version: **3.3.1**

## How it works

Each run does this:

1. Optionally re-tests nodes already in the target group.
2. Downloads and merges all enabled subscriptions, removes duplicates, filters by protocol, and shuffles the links.
3. Imports a batch of random links into a temporary group (`<name>_tmp`) using Passwall's own `subscribe.lua`. Healthy nodes from earlier runs are never wiped by a new import.
4. Tests every candidate:
   1. **TCP ping** (direct, no proxy). Hysteria, Hysteria2 and TUIC are UDP/QUIC protocols, so they skip this step.
   2. **URL test**: opens URLs through the node (default: gstatic and Cloudflare `generate_204`).
   3. **Real Delay** (like v2rayNG): full HTTPS requests through the node, default URL is YouTube.
   4. **Transfer test**: downloads a file through the node (default 1 MB from Cloudflare) and checks the speed.
5. Moves the survivors into the target group, fastest first, up to the configured maximum. Failing nodes are deleted.
6. Repeats with new batches until the target is reached, the queue is empty, or the chosen run mode ends.

Every test starts the real core with Passwall's `app.sh run_socks`, so the node is tested with the same core Passwall will use.

## Requirements

- OpenWrt with LuCI
- Passwall or Passwall 2 (auto-detected)
- `curl`
- Xray and/or sing-box, as used by your Passwall

## Install

Copy the `.ipk` to the router and install it:

```sh
opkg install luci-app-pwfilter_3.3.1-1_all.ipk
```

Open **Services → Passwall Node Filter**, add a subscription, press **Save & Apply**, then **Run now**. Watch the **Live log** tab.

Upgrading keeps your saved settings exactly as they are; new options are added with their defaults. If you upgrade from 3.2.x, check **Real Delay: attempts** (new default 3, with 2 required): with 2 attempts and 2 required, both must succeed.

## Command line

```sh
pwfilter run         # run in the foreground
pwfilter bg          # run in the background (log: /tmp/pwfilter.log)
pwfilter stop        # stop a running job
pwfilter reset       # restore all settings to defaults
pwfilter cron_sync   # re-create the scheduled run
```

## Main settings

| Setting | Default | Meaning |
|---|---|---|
| Batch size | 30 | Random configs imported per batch |
| Healthy target | 10 | Stop when the group has this many healthy nodes |
| Run mode | until target | One batch / until target / whole subscription |
| Skip tested links for (h) | 24 | Do not re-test the same link within this time |
| Skip TCP ping for UDP protocols | on | Hysteria, Hysteria2, TUIC go straight to the next test |
| Verify test port ownership | on | Fresh port per test and a check that this node's core is running |
| Require HTTP 204 for generate_204 | on | A 200 or a redirect means a block page, so the node fails |
| Real Delay attempts / must succeed | 3 / 2 | A node passes only if at least 2 of 3 attempts succeed |
| Real Delay max delay | 4000 ms | Average delay limit |
| Real Delay timeout | 5 s | Per attempt |
| Minimum answer size | 1000 bytes | Real Delay answer must be at least this large (0 = off) |
| Reject redirects to another site | on | Real Delay answer must come from the requested site |
| Stop early when it can no longer pass | on | Skips the remaining Real Delay attempts of a dead node |
| Connect timeouts | 4 / 5 / 5 s | URL test / Real Delay / Transfer test connection timeout |
| Core start timeout | 10 s | Wait for a node's core to open its local test port |
| First local test port | 61180 | Tests use a range of 3000 ports from here |
| Transfer test | on, 100 KB/s, 15 s | Download must finish and be fast enough |
| Disable Passwall during the run | on | Tests need the direct internet |
| Run automatically every (h) | 1 | Schedules pwfilter only, not Passwall |

Core per protocol (Xray / sing-box / Passwall setting), duplicate removal, protocol selection and optional GeoIP renaming are also available in the page.

## Log

When a test fails, the log line says why, for example `timeout, no answer from www.gstatic.com`, `the node could not reach ... (SOCKS handshake failed)` or `HTTP 503 from ...`.

Each result line shows `[protocol/transport+tls/core]`, for example `[vless/ws+tls/Xray]`. UDP protocols (Hysteria, Hysteria2, TUIC) show `udp` instead of the transport. At the end of a run a summary shows passed/tested for each class, which helps to see what works with your subscription.

## Notes and limitations

- **Passwall is switched off while a run is active** so that the tests use the direct internet. A run can take several minutes. Pick the interval accordingly.
- A node that Passwall currently uses as its main TCP/UDP node, or that a shunt/balancing node references, is never deleted. It is replaced by the best healthy node at the end of the run.
- UDP protocols are not checked at the network level before the real tests. They are judged only by the real core tests.
- The process check uses the config file name in the output of `ps w`. If your system does not show it, pwfilter logs a note and disables that check by itself.
- GeoIP renaming sends node IPs to a third-party service. It is off by default.
- Subscription formats: base64 or plain lists of URI links. Clash YAML and SSD are not supported.

## Changelog

### 3.3.1
- The log says why a URL test or Real Delay attempt failed (timeout, HTTP code, SOCKS handshake failure, core not running).
- UDP protocols are shown as `udp` in the log.
- Every test behaviour is now a setting: minimum answer size, redirect check, early stop, connect timeouts, core start timeout, first test port.
- The version in the LuCI page is read from the installed package (`pwfilter version`), no longer hard-coded. The page file is named after the version on purpose, so browsers never show a stale page after an upgrade.
- Removed the settings migration on upgrade: your saved values are never changed. New options are added with their defaults.

### 3.3.0
- Hysteria, Hysteria2 and TUIC skip the TCP ping (option).
- Port ownership check: a fresh port per test and a check that the core of the tested node is running (option).
- Stricter tests: exact HTTP 204 for `generate_204` (option), minimum number of successful Real Delay attempts (option), answer validation (option).
- Real Delay uses the average of successful attempts and stops early when it can no longer pass.
- Log lines show protocol, transport and core, and a summary is printed at the end of each run.
- Unified defaults: `delay_timeout=5`, `delay_max_ms=4000`, `delay_tries=3`.
- The LuCI page file is now `settings33.js`.

### 3.2.0
- `run_mode` replaced "repeat until full". Hysteria, TUIC and AnyTLS got their own protocol options.
