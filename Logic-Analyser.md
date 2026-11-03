# Logic Analyser

`hw logic` records timestamped events from inside the device while other
commands run, and shows them as a timeline, a plot, or a VCD file — no extra
hardware, **Ultra only**. It exists to see what the RC522 is actually doing
during a scan or an auth, from the host side.

Three sources:

| Source | What it records |
|--------|-----------------|
| `hf_cs` | RC522 chip-select edges (one low pulse per register access) |
| `field_led` | Reader field LED, low = field on |
| `spi` | Every RC522 register read/write with its value |

## Use

```
hw mode -r
hw logic start spi hf_cs field_led --merge 15
hf 14a scan
hw logic stop --plot --vcd scan.vcd
```

`hw logic capture hf_cs field_led --ms 500 --plot` arms, waits and stops in
one command, for activity that doesn't need another command in between.

| Option | Meaning |
|--------|---------|
| `--rate 1/2/4/8/16` | Tick rate in MHz (default 1). The 32-bit stamp wraps at 2^32 ticks. |
| `--merge US` | Drop chip-select pulses within US µs of the previous rising edge — turns a polling loop into one long low period. |
| `--plot`, `--ascii` | Stacked step plot (matplotlib) or ASCII plot. |
| `--vcd FILE` | Write VCD for PulseView/GTKWave. Edge channels only. |
| `--decode` | Print the timeline (always printed when `spi` is armed). |

`hw logic plot` and `hw logic decode` re-show the last capture. At most 4
sources per capture; `spi` counts as one.

## Output

Times are ms from the first edge/access. Single accesses print as
`SPI W reg = val` / `SPI R reg = val`; FIFO bursts as `<-` / `->` with the
first 24 bytes kept and the true length shown. `xN over T` folds N identical
consecutive reads (polling) into one line, capped at 256. CommandReg writes
show the command name and register names come from `rc522.h`. FIFO bytes are
**not** decoded as ISO 14443 frames.

## Limits

- Ultra only — hooks compile in only with `CONFIG_LOGIC_HOOKS`, which the
  Ultra application Makefile defines; Lite and the bootloader get stubs.
- Chip select, field LED and RC522 register traffic only — the SPI lines, the
  RF signal and the card side are not captured.
- 1024 edge events / 4 KiB SPI log per capture. Long polling loops fill the
  edge buffer — use `--merge`.
- RAM cost ≈ 10 KiB. Raw pins (`Px.yy`) via GPIOTE are experimental and saw no
  events in testing.
- While armed, absolute timings are slightly stretched by the logging.

Full write-up (command IDs, buffer layout, merge semantics) lives in-repo:
[logic-analyzer.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/logic-analyzer.md).
