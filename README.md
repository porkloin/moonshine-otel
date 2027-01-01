# moonshine-otel

Telemetry and benchmarks for [Moonshine](https://github.com/hgaiser/moonshine).

- Records how long each stage of the pipeline takes, plus pacing, bitrate, and GPU and CPU use
- Comes with Grafana boards, or sends OTLP to a collector you already have
- Traces the frames that run over budget
- Compares two builds from real streams

## Prerequisites

- podman 4.4 or newer
- [Moonshine](https://github.com/hgaiser/moonshine#installation) 0.17.1 or newer, with its statistics socket turned on
  (see below)
- `~/.local/bin` in your `PATH`

## Install

```sh
curl -fL https://github.com/porkloin/moonshine-otel/releases/latest/download/moonshine-otel-linux-amd64.tar.zst \
  | tar --zstd -x -C ~
systemctl --user daemon-reload
```

This installs the tools to `~/.local/bin` and adds their user services, but doesn't start anything. To build from
source instead, run `just install`.

## Quick start

Turn on Moonshine's statistics socket in its `config.toml` and restart Moonshine:

```toml
[stats]
socket = "$XDG_RUNTIME_DIR/moonshine/stats.sock"
```

Every stream gets recorded to `~/moonshine-otel-results/`.

### With Grafana

```sh
systemctl --user enable --now moonshine-otel-stack.target moonshine-otel
```

|                |                                                  |
| -------------- | ------------------------------------------------ |
| Grafana        | <http://localhost:3000>                          |
| Prometheus     | <http://localhost:9090>                          |
| Tempo          | <http://localhost:3200>                          |
| OTLP collector | `localhost:4317` (gRPC), `localhost:4318` (HTTP) |

### Without Grafana

```sh
systemctl --user enable --now moonshine-otel
```

Sends to a collector on `localhost:4317`, or to `OTEL_EXPORTER_OTLP_ENDPOINT` set in
`~/.config/moonshine-otel/settings.env`.

### Moonshine in a container

Inside, set `MOONSHINE_OTEL_SPOOL` to a directory the host can see, in `~/.config/moonshine-otel/settings.env`:

```sh
systemctl --user enable --now moonshine-otel
```

On the host, set `MOONSHINE_OTEL_RELAY_SPOOL` to that directory:

```sh
systemctl --user enable --now moonshine-otel-stack.target moonshine-otel-relay
```

## Benchmark a change

Record a few streams of the same app, with the same Moonlight settings, on each build, then compare:

```sh
moonshine-otel watch --results-dir main     # with main's Moonshine running: stream 5 times, then Ctrl+C
moonshine-otel watch --results-dir mine     # the same with your branch's Moonshine
moonshine-otel compare main mine
```

Streams with the same settings count as repeats, and only differences larger than the noise between them are flagged.
`compare` exits 1 on a regression. Add `--format markdown` for a table you can paste into a pull request.

[moonshine-test-headless](https://github.com/porkloin/moonshine-test-headless) does all of this in one command with
`--baseline`.

## Charts

`moonshine-otel plot` draws charts as SVG and PNG, from result files or gamestream-test-client's output:

```sh
moonshine-otel plot clicks main=main.json mine=mine.json --out clicks
moonshine-otel plot timeline stream.csv --out timeline
moonshine-otel plot pacing main=main.csv mine=mine.csv --out pacing
moonshine-otel plot stages main=main.frames.csv mine=mine.frames.csv --out stages
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for what the numbers mean and how it all fits together.

## License

BSD-2-Clause
