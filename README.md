# TH-Tool

A small command-line tool for the **CEM DT-191A / RS-191A** USB temperature
& humidity data logger (sold under various brands; HID `VID 0x2047 PID 0x0301`,
USB mass-storage product string `LOG_TRH`).

I built this because the vendor's bundled Windows software doesn't run
properly under Windows 11 — leaving the logger effectively unusable on a
modern machine. This is a clean, scriptable replacement: read live values,
dump records to CSV/XLSX, and reconfigure the logger from the terminal.

The HID protocol was reverse-engineered from USB captures — there is no
vendor documentation behind any of this. **Use at your own risk.**

## Install

```
pip install -r requirements.txt
```

On Linux you'll likely need a udev rule so non-root users can talk to the
device. Drop this in `/etc/udev/rules.d/60-log-trh.rules`:

```
SUBSYSTEM=="usb", ATTRS{idVendor}=="2047", ATTRS{idProduct}=="0301", MODE="0666"
```

then `sudo udevadm control --reload && sudo udevadm trigger`.

On Windows, the device enumerates as HID out of the box — no driver work.

## Usage

```
python trh.py info
python trh.py fetch out.csv          # or out.xlsx
python trh.py set --sample 60 --unit c --time
```

### `info`
Prints model, logger name, max points, record count, current sample rate,
total capacity (how long a full session lasts at that rate), LED cycle,
start mode, temperature unit, session start time, and a live reading.

### `fetch PATH`
Dumps all stored records. Output is CSV if `PATH` ends in `.csv`, else XLSX.
Columns: `timestamp, elapsed_minutes, elapsed_hours, elapsed_days, temperature_c, humidity_rh`.

`fetch` only reads: it doesn't stop the recording or erase anything, and can
be repeated as often as you like. A full logger (20010 records) takes about
ten seconds.

Records are read page by page (15 per page) with the same command the vendor
software uses, minus its "stop recording" step. The logger also has a
streaming dump command, which earlier versions of this tool used, but its
firmware counts the bytes to send in 16 bits: above 16383 records it silently
returns only the first `count × 4 mod 65536` bytes.

### `set [options]`
| flag | meaning |
| --- | --- |
| `--sample N` | sample interval — accepts `4s`, `60`, `5m`, `1h` (see valid values below) |
| `--led N`    | LED flash cycle in seconds |
| `--start manual\|instant` | recording start mode |
| `--unit c\|f` | display unit on the device |
| `--name STR` | logger name (≤ 16 ASCII chars) |
| `--time`     | sync the device clock to the host clock |
| `-y`, `--yes` | skip the confirmation prompt (for scripts) |

> **`set` resets the session and erases stored records.** Run `fetch` first
> if you care about them.

Because the write is destructive, `set` shows how many records are on the
device and asks for confirmation before touching it:

```
$ python trh.py set --sample 5m
WARNING: settings-write resets the recording session and erases records. Run 'fetch' first if you need them.
         2314 record(s) currently on the device (session started 2026-08-01 09:12:00).
Erase them and write the new settings? [y/N] n
Aborted; nothing was written to the logger.
```

Anything other than `y`/`yes` aborts. Pass `--yes` to skip the prompt in
scripts; without it, a non-interactive run refuses rather than erasing
silently. Changing only `--name` doesn't erase records and isn't prompted.

**Valid sample intervals:** `2s`–`30s` (every second), `1m`, `5m`, `15m`,
`30m`, `1h`, `5h`, `12h`, `24h`.

## License

MIT. See [LICENSE](LICENSE).
