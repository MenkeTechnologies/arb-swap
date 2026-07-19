```
███████╗██╗    ██╗ █████╗ ██████╗ 
██╔════╝██║    ██║██╔══██╗██╔══██╗
███████╗██║ █╗ ██║███████║██████╔╝
╚════██║██║███╗██║██╔══██║██╔═══╝ 
███████║╚███╔███╔╝██║  ██║██║     
╚══════╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚═╝
```

[![arb](https://img.shields.io/badge/arb-package-05d9e8?style=flat-square)](https://github.com/MenkeTechnologies/arb)
![type](https://img.shields.io/badge/self--sourcing-dashboard-9b5de5?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-ff2a6d?style=flat-square)

### `LIVE VIEW OF EVERY ACTIVE SWAP DEVICE AND HOW HARD IT IS BEING USED`

> *"Watch the kernel's overflow lot fill up in real time, device by device."*

`swap` is a self-sourcing `arb` dashboard for active swap devices and their usage. It runs `swapon --show` on a timer, so nothing has to be piped into it — the panel refreshes itself. It is an `arb` package — a dashboard for [`arb`](https://github.com/MenkeTechnologies/arb), the pipeline-to-TUI language on the fusevm bytecode VM.

### [`arb`](https://github.com/MenkeTechnologies/arb) &middot; [`arb-registry`](https://github.com/MenkeTechnologies/arb-registry)

---

## Table of Contents

- [\[0x00\] Overview](#0x00-overview)
- [\[0x01\] Install](#0x01-install)
- [\[0x02\] Usage](#0x02-usage)
- [\[0x03\] The Spec](#0x03-the-spec)
- [\[0x04\] How It Works](#0x04-how-it-works)
- [\[0xFF\] License](#0xff-license)

## [0x00] OVERVIEW

`swap` is a single-panel `arb` dashboard that surfaces every active swap device — file or partition — along with its type, size, current usage, and priority. It exists because swap pressure is invisible until the machine starts thrashing; a self-refreshing view of `swapon --show` makes overflow paging observable at a glance.

## [0x01] INSTALL

```sh
arb install swap
arb search swap
```

`arb install` pulls the package from the [`arb-registry`](https://github.com/MenkeTechnologies/arb-registry) git index.

## [0x02] USAGE

```sh
arb swap                       # run it (self-sourcing, refreshes on its own timer)
arb swap --serve               # browser dashboard
arb swap --html > swap.html    # static HTML
```

## [0x03] THE SPEC

```arb
# swap — Active swap devices and their usage, self-sourced from `swapon --show`.
! swapon --show every 10s
list .swap
source .swap { in }
grid .swap -row 0 -col 0
```

- `! swapon --show every 10s` — the self-source. `arb` runs `swapon --show` every 10 seconds and feeds its stdout into the `.swap` stream, so no external pipe is required.
- `list .swap` — declares a list widget bound to the `.swap` stream; each incoming line becomes a row.
- `source .swap { in }` — the query pipeline for the `.swap` stream. The `in` verb ingests the raw command output as the stream rows the widget renders.
- `grid .swap -row 0 -col 0` — places the `.swap` widget at row 0, column 0 of the dashboard grid.

## [0x04] HOW IT WORKS

The `!` self-source fires `swapon --show` on the 10-second timer and pushes its stdout into the `.swap` stream. The `source .swap { in }` pipeline shapes that stream, and the `list` widget renders the resulting rows into the grid cell at row 0, column 0. `arb` lowers the pipeline's compute to the fusevm bytecode VM with a Cranelift JIT, so each refresh executes as compiled bytecode rather than an interpreted pass.

## [0xFF] LICENSE

MIT.
