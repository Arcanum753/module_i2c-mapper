# module_i2c-mapper

Опциональный сканер шины I2C (`Wire0`) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core): обход адресов `0x01..0x7E`, ASCII-карта, веб-интерфейс и терминал.
/ Optional I2C bus scanner (`Wire0`) for EspModular-Core: scans addresses `0x01..0x7E`, builds an ASCII map and exposes a web UI and terminal command.

## Features

- Scans I2C addresses `0x01..0x7E` with watchdog feeding during the scan (`esp_task_wdt` on ESP32).
- Returns found addresses as a JSON array of `"0xNN"` strings.
- Caches the last scan result; `i2c show` reads the cache without touching the bus.
- Default I2C pins: ESP32 SDA=21/SCL=22, ESP8266 SDA=4/SCL=5 (`I2C_MAPPER_SDA/SCL`).
- Platforms: ESP8266 and ESP32 (environment example: `esp32-i2c-mapper`).

## Resources (`core_state`)

Does not publish `core_state` resources.

## Configuration

No config file.

## Web & Terminal

Web page: `i2cmapper.html` (`web/_menu.html`).

HTTP endpoints:

- `POST /i2cmapper/scan` — scan the bus and return found addresses as JSON;
- `GET /i2cmapper/ver` — module version.

Terminal command `i2c` (`i2c help`):

| Subcommand | Description |
|---|---|
| `i2c show` | Platform, SDA/SCL, Wire state and cached scan result |
| `i2c scan` | Scan `0x01..0x7E`, print ASCII map and address list, update cache |
| `i2c ping <addr>` | Probe one address (hex, `0x` optional, `0x01..0x7E`) |
| `i2c help` | Help |

Hidden alias: `i2c-scan` (runs `i2c scan`).

## Installation

1. Clone this repository into `src/module_i2c-mapper` (or run `python python/fetch_modules.py --env esp32-i2c-mapper`).
2. Add `+<module_i2c-mapper/>` to the target env `src_filter`.
3. Add `src/module_i2c-mapper/module_i2c-mapper.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-i2c-mapper
```

See [`AGENTS.md`](AGENTS.md) for details and terminal rules.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
