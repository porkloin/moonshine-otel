# Architecture

- `cli/` is the `moonshine-otel` binary
- `exporter/` turns frames into metrics, traces and result files, and has the comparison and the relay
- `deploy/` has the systemd and Quadlet units, and `stage.sh`, which lays out an install
- `observability/` has the config for the collector, Prometheus, Tempo and Grafana

Nothing links against Moonshine. `watch` reads its statistics socket, which sends a line of JSON per encoded frame (see `src/stats_socket.rs` in Moonshine). If `watch` is slow, Moonshine drops lines instead of waiting, and `watch` counts them as lagged.

## What the numbers mean

- **Frame kinds** are `delta`, `key` and `idr_reencode`. A re-encode is sent when no new frame arrives in time. It skips capture and convert, so it's left out of the headline numbers.
- **Over budget** means a frame took longer in total than one frame at the target rate.
- **Interval** is the time between captured frames arriving at `watch`.
- **Pacing miss** is an interval more than 1.5 times the expected one. That's based on the app's recent frame rate, so a game running steadily at 66 fps in a 120 fps stream doesn't count as missing.
- **Unaccounted** is the total less the sum of the stages. `consumer_queue`, `gpu_encode` and `bitstream_ready` happen during `encode_wait`, so they aren't added to the sum.

GPU use comes from DRM fdinfo. The proprietary NVIDIA driver doesn't have that, so build with `--features nvml`.

Durations are in seconds and sizes in bytes. Histograms are exponential by default, which needs Prometheus 3.8 or newer for native histograms. Use the result JSON for exact numbers, since Prometheus's quantiles are estimates.

## Comparing builds

`compare` merges streams with the same settings into one run, and compares medians across streams. It flags a difference only if it's larger than all of these:

- 5% of the baseline (`--rel-threshold`)
- 3 times the combined spread (`--k`), which is `1.4826 × √(MAD_baseline² + MAD_candidate²)`
- a minimum for the metric, such as 20 µs for latency

With a single stream there's no spread to measure, so the verdict is marked low confidence. Five streams of 20 seconds or more is a good start.

Percentiles need at least 10 frames beyond them in each stream to count as a regression. That's 1,000 frames for p99 and 10,000 for p99.9.

A comparison is invalid (exit 2) if the GPUs differ, no streams match, or a stream was cut short or lost more than 0.1% of its frames. Other differences between the machines, such as the driver or kernel, are warnings.

## Traces

By default, `watch` sends a span for each frame that's over budget or misses its pacing. `--trace-mode` changes that. Stages are attributes on the span, not child spans, because they overlap.

With `--stream-key-file`, each frame gets its own trace. The trace id is a hash of the key and the frame number (`exporter/src/frame_ids.rs`). The client knows both too, so `moonshine-otel client` can add its spans to the same trace without the two sides talking. Clicks work the same way, using the click's id.

`client` and `app` read the logs of [gamestream-test-client](https://github.com/porkloin/gamestream-test-client), [clickflash](https://github.com/porkloin/clickflash) and [hdrneon](https://github.com/porkloin/hdrneon). They only convert what's in the log. Deciding what counts as a freeze or a corrupt picture is up to the client.

The gap between Moonshine's span and the client's is the network, as long as their clocks agree. On two machines, the client has to measure the offset with its `--clock` option.

## The spool and relay

A sandboxed `watch` can write its telemetry to a directory with `--otlp-spool`, and then makes no network connections. It deletes files after 10 minutes or beyond 64 MiB. `moonshine-otel-relay` runs outside the sandbox and forwards them.

The relay doesn't trust the spool, since anything in the sandbox could write to it:

- It only reads regular files with the expected names, up to 4 MiB, and never follows symlinks.
- It decodes each batch and only forwards `moonshine.*` metrics and this tool's spans.
- It labels everything with its source and forwards at most 64 MiB a minute.

Run it as a user the sandbox can't touch, and make sure nothing above the spool's parent directory is writable from inside.

## Summaries

`summary` turns a bundle from [moonshine-test-headless](https://github.com/porkloin/moonshine-test-headless) into Markdown. It loads the metrics into a temporary Prometheus and runs the queries it's given, which come from the same generator as the test board. The queries and targets belong to moonshine-test-headless, so new metrics are added there.

## The stack

The four containers share a podman network, and their ports are only published on 127.0.0.1. To change one, set it in `~/.config/moonshine-otel/settings.env` and restart `moonshine-otel-stack.target`:

| Variable | Default |
|---|---|
| `MOONSHINE_OTEL_GRAFANA_PORT` | 3000 |
| `MOONSHINE_OTEL_PROMETHEUS_PORT` | 9090 |
| `MOONSHINE_OTEL_TEMPO_PORT` | 3200 |
| `MOONSHINE_OTEL_OTLP_GRPC_PORT` | 4317 |
| `MOONSHINE_OTEL_OTLP_HTTP_PORT` | 4318 |

Grafana's login for editing is `admin`/`admin`. To use your own Prometheus, turn on its OTLP receiver and native histograms as in `observability/prometheus.yaml`, and import the boards from `observability/grafana/dashboards/Moonshine/`.

## Development

```sh
just check              # fmt, clippy and tests
just check-container    # the same, without a local Rust toolchain
just synthetic          # send fake frames to the stack
just dashboards         # after editing observability/grafana/generate.py
just update-snapshots   # after changing the result format or compare's output
```

Don't edit the dashboard JSON, since it's generated. The commands in the README are checked by a test.

release-please opens release PRs from the commit messages on `main`. Merging one tags it and uploads the tarball that the install command downloads.
