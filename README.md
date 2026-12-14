# luci-app-pwfilter — Passwall Node Filter

**English** | [فارسی](README.fa.md)

A LuCI app for OpenWrt that keeps your [Passwall](https://github.com/xiaorouji/openwrt-passwall) / [Passwall 2](https://github.com/xiaorouji/openwrt-passwall2) node list healthy. It pulls random batches of nodes from your subscription, tests them, and keeps only the good ones.

> ✅ **Tested** on a **Linksys EA8100** running **OpenWrt 23.05** with `luci-app-passwall` — it worked fine.
> ⚠️ Version 3.2.0 (whole-subscription scan, tested-link memory, node replacement, Transfer test, Passwall 2 support, per-protocol cores, flag renaming) was checked for syntax and with mock data only; please report problems, especially on Passwall 2.

---

### Features

- Supports **several subscriptions**, each with its own **Enabled** switch. All enabled ones are merged, de-duplicated and shuffled into one random queue; nodes are imported in **random batches** (you choose the batch size). All nodes go into the same Passwall group.
- **Protocol filter**: take only the protocols you tick (VLESS, VMess, Trojan, Shadowsocks, ShadowsocksR, Hysteria2, Hysteria v1, TUIC, AnyTLS, SOCKS, other). The log shows how many links of each protocol the subscriptions contain.
- Each batch is imported into a **temporary group** (`<name>_tmp`), so healthy nodes from earlier batches are never wiped by a new import.
- Four test stages, **each can be switched on or off** — a node that fails an enabled stage is deleted:
  1. **TCP ping** (direct, Passwall stopped, parallel)
  2. **URL test** through the node (one or more URLs you choose, "any" or "all" must return HTTP 2xx)
  3. **Real Delay test** (like v2rayNG's *Test real delay*): a full HTTPS request through the node to a configurable URL (e.g. `generate_204`), best of N attempts, maximum delay in ms
  4. **Transfer test**: downloads a file (default 1 MB from Cloudflare) through the node; it must finish completely and reach a minimum speed (default 100 KB/s). Removes nodes that have a good ping but cannot carry real traffic (images, videos, Telegram media). Runs last, only on nodes that passed the other tests.
- **Passwall or Passwall 2**: choose *Passwall version* = Auto / Passwall / Passwall 2. Auto uses the installed one; if both are installed, the one that is enabled (Passwall 1 if both or none).
- **Core per protocol**: for SS, Trojan, VMess, VLESS, Hysteria2 and Other (SOCKS) choose *Passwall setting*, Xray or Sing-box for the imported nodes.
- **SOCKS** links are imported by Passwall itself; a direct-import fallback exists (off by default).
- Optional **flag + country + city names** for the final nodes (off by default; see notes).
- Shunt / URLTest / Balancing nodes are skipped (never tested or deleted). A failed node that Passwall still uses directly (main node, shunt default) is **replaced by the best healthy node** at the end of the run, then deleted. URLTest/Balancing groups in *batch* mode are not touched. Temporary files in `/tmp/pwfilter` are removed after each run.
- Keeps at most **N healthy nodes**; when there are more, the ones with the **lowest delay** are kept.
- **Batches**: one batch only, repeat until the healthy target is reached, or **test the whole subscription** (every link, batch after batch, keeping the fastest nodes up to the target). Links tested in the last N hours (default 24) are not tested again.
- Optionally re-tests existing nodes of the group at the start of each run: only the ones pwfilter imported, or **every node in the group, including ones you added by hand**.
- **Removes duplicate nodes** at the end (same protocol, address, port and credentials; the name is ignored) and keeps the one with the lowest delay. If this frees slots, more batches are taken.
- Optional scheduled run (every 1–24 hours) via cron. It schedules pwfilter only, never Passwall on/off.
- Live log inside LuCI, Run / Stop buttons.

### Requirements

- OpenWrt 23.05 with LuCI
- `luci-app-passwall` or `luci-app-passwall2`, and a core (`xray-core` or `sing-box`)
- `curl`
- `tcping` or `nc` (optional — falls back to `curl` if `nc` lacks `-z`)
- A subscription that is a **URI list** (plain or base64). Clash YAML and SSD are not supported.

### Installation

**From LuCI (easiest)**

1. Download `luci-app-pwfilter_3.2.0-1_all.ipk` from the [Releases](../../releases) page.
2. Open **System → Software**.
3. Click **Upload Package…**, choose the `.ipk`, then **Upload** and **Install**.
4. Reload the LuCI page. The app appears under **Services → Passwall Node Filter**.

**From SSH**

```sh
scp luci-app-pwfilter_3.2.0-1_all.ipk root@192.168.1.1:/tmp/
ssh root@192.168.1.1
opkg install /tmp/luci-app-pwfilter_3.2.0-1_all.ipk
```

**Uninstall**

```sh
opkg remove luci-app-pwfilter
```

### Usage

1. Go to **Services → Passwall Node Filter**.
2. Under **Subscriptions** press **Add subscription**, enter a name and the URL, and keep **Enabled** ticked. Add more if you like; untick Enabled to skip one without deleting it.
3. Set **batch size** (e.g. `30`) and **healthy target** (e.g. `10`).
4. Adjust the Real Delay test (default: max `4000` ms, timeout 5 s, 2 attempts) and other options if you want.
5. Click **Save & Apply**, then **Run now**.
6. Watch progress in the **Live log** tab. Use **Stop** to cancel.
7. **Reset to defaults** (next to Run / Stop) restores every setting, including the subscription URL, to the initial values. Nodes already in Passwall are not touched.

The kept nodes appear in Passwall under the group name you chose (default `pwfilter`).

### Settings

| Option | Meaning |
|---|---|
| Subscriptions | List of URI-list subscriptions (plain or base64), each with name, URL and Enabled |
| Protocols | Only links of the ticked protocols enter the random queue |
| Enable TCP ping test / Enable URL test | Switch these stages on or off (like Real Delay) |
| Batch size | How many random configs are imported and tested per cycle |
| Healthy target | Stop when this many healthy nodes are in the group |
| How many batches to take | One batch / until the healthy target / the whole subscription |
| Do not test the same link again for (hours) | Links tested within this time are skipped (default 24, 0 = off; list in `/tmp/pwfilter.tested`) |
| Also test existing nodes | Re-test nodes already in the group at the start of a run |
| Which existing nodes to re-test | Only nodes imported by pwfilter, or all nodes in the group (including ones added by hand) |
| Remove duplicate nodes | Delete duplicates at the end, keeping the lowest delay |
| Passwall version | Auto / Passwall / Passwall 2 |
| Core for SS / Trojan / VMess / VLESS / Hysteria2 / Other | Passwall setting, Xray or Sing-box for imported nodes |
| Import socks:// links myself (fallback) | Off by default; Passwall imports socks itself |
| Rename with flag + country + city | Off by default; format and GeoIP service (ip-api.com or ipwho.is) selectable |
| Transfer test / file URLs / min speed / timeout / parallel | Download test through the node (default on, 1 MB, min 100 KB/s, 15 s, one node at a time) |
| Real Delay test | Enable the v2rayNG-style delay test |
| Real Delay URLs | One or more test URLs (default `https://www.youtube.com/`); used in turn |
| Max delay (ms) | Nodes slower than this are removed (`0` = accept any answer) |
| Real Delay timeout / attempts / parallel | Timeout, number of attempts (lowest result is used), parallel jobs |
| Node group name | Passwall group for kept nodes (letters, digits, `-`, `_`) |
| URL test URLs / requirement | URLs to test and whether any or all must succeed |
| URL test / TCP options | Timeouts, attempts, parallel jobs |
| Stop Passwall during the run | Tests use the direct internet (recommended) |
| Start Passwall again afterwards | Restart Passwall when finished |
| Automatic run | Run every N hours via cron |

### Command line

```sh
pwfilter bg     # run in background (log: /tmp/pwfilter.log)
pwfilter run    # run in foreground
pwfilter stop   # stop a running job
pwfilter reset  # reset all settings to defaults
```

Config: `/etc/config/pwfilter`

### Notes & troubleshooting

- By default Passwall is **disabled during the run** exactly like on the Passwall page (Enable unticked + Save & Apply, so Passwall's DNS is switched off too) so tests use the direct internet. When the run ends or is stopped, Enable is ticked and applied again. If a run is killed (e.g. power loss), the next run restores Passwall first.
- Nothing imported? Check `/tmp/pwfilter.sub.log` (output of Passwall's `subscribe.lua`) and `/tmp/pwfilter.log`.
- The page title shows the installed version (e.g. `v3.2.0`). If you still see an old page after updating, press Ctrl+F5.
- Keep the batch size at **30–50** on small routers. There is no upper limit: if your hardware can take it you may use more, but a large batch makes Passwall's config and the import slow.
- **Recommended setup:** keep your Shunt / URLTest / Balancing nodes in a **separate group** (for example `default`) and let pwfilter manage only its own group. A URLTest node in *batch* mode with `node_group` = the pwfilter group picks up the healthy nodes automatically. For URLTest use an interval of about 2 min and a tolerance of 100–200 ms.
- **Free nodes:** prefer the **Sing-box core** — it supports AnyTLS, TUIC and the old Shadowsocks ciphers (`rc4-md5`, `aes-256-cfb`) that free lists often use, and Xray does not (as far as we know).
- The log prints the exact reason when a node fails (port did not open, timeout, HTTP error, too slow).
- Delay results depend on your line at that moment — adjust the maximum delay to your needs.

- **Flag renaming** sends the node IPs/hostnames' IPs to a third-party GeoIP service (ip-api.com or ipwho.is) — that is why it is off by default. It runs only on the final nodes, caches results in `/tmp/pwfilter.geo`, always replaces the whole name with the real location of the IP (the original name is discarded) and stops after 2 consecutive failures. Windows shows flag emojis as letters (e.g. `DE`).
- Passwall 2 support relies on its `subscribe.lua` working like Passwall 1's; if nothing is imported, check `/tmp/pwfilter.sub.log`.
- The log of the last import is kept in `/tmp/pwfilter.sub.log`.

### Tested on

| Device | OpenWrt | Result |
|---|---|---|
| Linksys EA8100 | 23.05 | ✅ Works |
