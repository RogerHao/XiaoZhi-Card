# CLAUDE.md — xiaozhi-card (Dehong fork)

Fork of [m5stack/XiaoZhi-Card](https://github.com/m5stack/XiaoZhi-Card) — firmware for the **M5Stack 小智墨伴** (ESP32-S3 + e-paper + 小智 voice assistant). Lives as a git submodule under `~/Dehong/xiaozhi-card/`. Parent workspace rules in `~/Dehong/CLAUDE.md`.

- **Origin:** `RogerHao/XiaoZhi-Card` (Dehong's fork)
- **Upstream:** `m5stack/XiaoZhi-Card`
- **Working branch:** `dehong/system1-ota`
- **Target:** ESP32-S3, board = `xiaozhi-card` (`CONFIG_BOARD_TYPE_XIAOZHI_CARD=y`)
- **Partition table:** `partitions/v1/8m_custom_wakeword.csv` (8MB flash)
- **Toolchain:** ESP-IDF v6.0-dev-1489-g4e036983a7 or newer

## What this fork changes vs. upstream

1. **OTA endpoint** → `http://xiaozhi.wexiyi.com` (plain HTTP). Reason: the ML307R 4G modem's TLS stack chokes on the cert chain; Tencent Cloud OpenResty bridges HTTP→HTTPS on our side. See `~/Dehong/deploy/openresty/` for the site conf backup.
2. **OTA gating** — probes baidu first, skips OTA call if no internet. Convention: `bool` return indicates whether OTA succeeded (vs. silently failing).
3. **Wake word** swapped from `你好小智` (WakeNet) → `你好德宏` / `德宏德宏` (MultiNet). Affects `CONFIG_USE_AFE_WAKE_WORD` paths in `main/boards/*`.
4. **Boot greeting removed** — `application.cc` no longer plays `P3_WELCOME` ("你好，新朋友") after protocol handshake. Startup chime (`P3_STARTUP`) kept.

## Build / flash / monitor

**Required after every firmware edit** (no exceptions — see `~/Dehong/CLAUDE.md` "Hardware Code Workflow"):

```bash
cd ~/Dehong/xiaozhi-card
idf.py build flash monitor
```

To enter USB flash mode: **long-press the base button until the LED turns green**, then plug in USB.

**Serial port:** don't ask Dehong. Detect via `ls /dev/cu.usbserial-* /dev/cu.usbmodem* /dev/cu.SLAB_* 2>/dev/null`, or just let `idf.py` auto-select (it picks the first matching port). If multiple candidates show up and you genuinely can't disambiguate, pick one and say what you picked. See `[[feedback-detect-dont-ask]]`.

If the change is logic-only and the device isn't reachable, say so explicitly — never imply success from a clean compile.

## Key entry points

| File | Role |
|------|------|
| `main/application.cc` | Boot sequence, protocol start, sound playback (`P3_STARTUP`, `P3_WELCOME`, etc.) |
| `main/boards/xiaozhi-card/xiaozhi-card.cc` | Board-specific init for M5Stack card |
| `main/assets/lang_config.h` | Audio asset bindings (`P3_*` views) — startup, welcome, success, upgrade, wificonfig… |
| `main/assets/{zh-CN,en-US,zh-TW,ja-JP}/welcome.p3` | Localized welcome audio (the "你好，新朋友" file) |
| `main/audio/` | Wake word + AFE pipeline |
| `partitions/v1/8m_custom_wakeword.csv` | Partition layout — wake-word model has its own region |

## Submodule discipline

This repo is a submodule. After committing inside `xiaozhi-card/`, also bump the parent pointer in `~/Dehong/`:

```bash
cd ~/Dehong && git add xiaozhi-card && git commit -m "chore(xiaozhi-card): bump submodule — <what>"
```

Parent commit messages should describe the device-visible behavior change, not just "bump submodule."

## Constraints

- **Don't touch `components/`** unless explicitly asked — those are vendored deps (LVGL, esp-sr, etc.).
- **Don't touch `managed_components/`** — managed by `idf_component.yml`.
- **Don't change `CONFIG_BOARD_TYPE_*`** — this fork targets `XIAOZHI_CARD` exclusively. Other boards in `main/boards/*` exist upstream but aren't our concern.
- **Don't rewrite the OTA URL** back to upstream defaults — the `xiaozhi.wexiyi.com` endpoint is load-bearing for the production device.
