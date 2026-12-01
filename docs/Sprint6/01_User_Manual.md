# Blueframe Python SDK User Manual (Final, Sprint 6)

This manual is for automation and electrical engineers who want to publish, subscribe to, and look up Signal Hub signals from Python. It replaces the [Sprint 5 user guide](../Sprint5/01_User_Guide.md) and covers the final SDK that was handed over to SEL in Sprint 6.

The SDK source code is SEL Confidential and now lives in SEL's repositories. This public manual only shows the Python API, the install steps, and examples that contain no SEL code.

## Contents

1. [What the SDK does](#1-what-the-sdk-does)
2. [Before you start](#2-before-you-start)
3. [Install](#3-install)
4. [Pick a transport](#4-pick-a-transport)
5. [Your first script](#5-your-first-script)
6. [Signals and timestamps](#6-signals-and-timestamps)
7. [Publishing](#7-publishing)
8. [Subscribing](#8-subscribing)
9. [History](#9-history)
10. [Discovering signals](#10-discovering-signals)
11. [Credentials and permissions](#11-credentials-and-permissions)
12. [Crash recovery](#12-crash-recovery)
13. [Errors](#13-errors)
14. [Running on a Blueframe device](#14-running-on-a-blueframe-device)
15. [Troubleshooting](#15-troubleshooting)
16. [API reference](#16-api-reference)
17. [Getting help](#17-getting-help)

## 1. What the SDK does

Blueframe applications share real-time measurements through Signal Hub. SEL has Signal Hub clients in Go and C#. The SDK wraps those clients so that a Python script can work with Signal Hub data as NumPy arrays and handle failures as ordinary Python exceptions.

You do not need to know Go, C#, or the Signal Hub protocol. The SDK does not reimplement the protocol, so it behaves the same way as SEL's own clients.

| You want to | Use |
|---|---|
| Connect to a hub | `gs.connect(...)` |
| Send samples | `client.publisher(...)`, then `publish(t0, values)` |
| Receive samples as they arrive | `client.subscribe(...)` with `read()` or an `on_data` callback |
| Read stored samples | `client.fetch(...)` and `client.previous_sample(...)` |
| Find signals by name | `client.monitor_signals(query)` |

## 2. Before you start

You need:

* Python 3.12. Python 3.10 and 3.13 were also tested.
* NumPy.
* Read access to SEL's SDK repository. Ask the SDK maintainer at SEL.
* A Signal Hub to connect to. On a Blueframe device this is the device's own hub. On a developer machine you can use the fake Signal Hub that ships with the SDK (section 3.3).

For the Go bridge transport you also need Go 1.25 or newer to build the bridge. For the C# transport you need the .NET 10 runtime and SEL's C# SignalHub client assembly.

Supported platforms:

| Platform | Go bridge | C# (Python.NET) |
|---|---|---|
| Linux x86_64 (Ubuntu 24.04) | Supported | Supported |
| Windows x86_64 (10 and 11) | Supported | Supported |
| Linux aarch64 | Supported | Supported |
| Blueframe device | Supported | Supported |

## 3. Install

### 3.1 Set up a development machine (optional)

To build Blueframe applications off site, use SEL's Blueframe Field SDK. The team's VS Code extension sets it up in one step.

1. Put SEL's `field-sdk.tgz` in `code/extension` in this repository.
2. Build and install the extension:

   ```bash
   cd code/extension
   npm install
   npm run package
   ```

3. In VS Code, open the Extensions view, choose **Install from VSIX...**, and select the `.vsix` file.
4. Open the Command Palette and run **BlueFrame SDK: Launch**. It extracts the Field SDK, runs the SDK manager, and opens the development container.

### 3.2 Install the SDK

Run these commands from the folder where you keep your projects. Replace `<sel-sdk-repo-url>` with the address of SEL's SDK repository.

Linux:

```bash
git clone <sel-sdk-repo-url> gosignals
git clone https://github.com/calebh13/sel-blueframe-sdk.git
cd gosignals/pysdk
python3 -m venv .venv
.venv/bin/pip install numpy grpcio protobuf pythonnet
./build.sh bridge testhub
export PYTHONPATH=$PWD/python
```

Windows (PowerShell):

```powershell
git clone <sel-sdk-repo-url> gosignals
git clone https://github.com/calebh13/sel-blueframe-sdk.git
cd gosignals\pysdk
python -m venv .venv
.venv\Scripts\pip install numpy grpcio protobuf pythonnet
bash ./build.sh bridge testhub
$env:PYTHONPATH = "$PWD\python"
```

`build.sh` writes the bridge and the fake hub into `build/`. The SDK finds the bridge there on its own.

Check the install:

```bash
python -c "import gosignals as gs; print('gosignals imported')"
```

### 3.3 Start a hub to test against

If you are not on a Blueframe device, start the fake Signal Hub in its own terminal. It uses SEL's own hub packages, so it speaks the real wire protocol. It prints its ports when it starts:

```bash
./build/testhub
# PORTS hub=33631 graph=45251 nats=45069 ctl=35739
```

Use the `hub` port in your scripts. The port numbers change every time.

## 4. Pick a transport

The transport is how the SDK reaches SEL's client. Your script code is the same for every transport. Only the `transport` argument to `gs.connect` changes.

| Transport | Wraps | Use it when | Trade-off |
|---|---|---|---|
| `"bridge"` (default) | SEL's Go client, in a separate process | You need the script to keep running if the client crashes | About 17 us per call, so data moves in batches |
| C# (Python.NET) adapter: pass its transport name from the SDK README in SEL's repository | SEL's C# client, inside the Python process | You want the lowest call cost | A fatal .NET error ends the Python process |
| `"ctypes"`, `"cffi"` | SEL's Go client, inside the Python process | Testing and comparison only | Frozen. A Go crash ends Python, and they hang after `fork()` |

If you are not sure, use the bridge with `auto_restart=True`.

## 5. Your first script

This publishes ten seconds of a 60 Hz signal and reads the first two seconds back. Save it as `first.py` and run it with the hub port: `python first.py 33631`.

```python
import sys
import numpy as np
import gosignals as gs

port = int(sys.argv[1])

with gs.connect("127.0.0.1", port, name="relay-study", transport="bridge",
                auto_restart=True, unique_name=True) as hub:
    va = gs.Signal("SUB1.BUS1", "VA", rate=60, dtype="float32")
    t0 = hub.rates.floor(1, hub.now()) - 20_000_000_000   # 20 s ago, on a whole second

    with hub.publisher(va, start=t0) as pub:
        sent = pub.publish(t0, np.sin(np.arange(600) / 60))
    print("sent", sent, "samples")

    ts, vals = hub.fetch(va, start=t0, end=t0 + 2_000_000_000)
    print("fetched", len(vals), "samples")
```

The full publish and subscribe example is [`docs/Sprint5/examples/pubsub_example.py`](../Sprint5/examples/pubsub_example.py). Run it the same way. Expected output:

```
published 600 samples
subscriber received 600 samples, finished: True
fetch returned 600 samples, first three [0.         0.10452846 0.20791169]
```

## 6. Signals and timestamps

A signal is named by its measurement point, quantity, rate, and data type:

```python
va = gs.Signal("SUB1.BUS1", "VA", rate=60, dtype="float32")
trip = gs.Signal("SUB1.BRK1", "TRIP", rate=gs.VARIABLE_RATE, dtype="uint8")
ia_q = gs.Signal("SUB1.BUS1", "IA", rate=60, dtype="float64", metadata=True)
```

* `rate` is samples per second, or `gs.VARIABLE_RATE` for samples that carry their own timestamps.
* `dtype` is a NumPy type name: `float32`, `float64`, `int32`, `int64`, `uint8`, `uint16`, `uint32`, or `uint64`.
* `metadata=True` adds quality metadata (trigger time, time quality, quality) to each sample. With and without metadata, that gives 16 encodings.
* Timestamps are always `int64` nanoseconds since the Unix epoch. Do not use floats: a `float64` cannot hold a nanosecond timestamp exactly.

Useful time helpers on every client:

| Helper | What it gives you |
|---|---|
| `client.now()` | The current time in nanoseconds |
| `client.rates.floor(rate, t)` | `t` rounded down to a sample boundary for `rate` |
| `client.rates.ceiling(rate, t)` | `t` rounded up to a sample boundary |
| `client.rates.time_at_index(rate, i)` | Timestamp of sample index `i` |
| `client.rates.index_at_time(rate, t)` | Sample index at time `t` |
| `client.rates.samples_in_period(rate, seconds)` | How many samples fall in a period of `seconds` |

These use the same integer math as SEL's client, so your timestamps line up with the hub's.

## 7. Publishing

Fixed-rate signals:

```python
with hub.publisher(va, start=t0) as pub:
    pub.publish(t0, block_of_values)          # returns the number of samples sent
    pub.publish(t0 + 10_000_000_000, next_block)
```

Send blocks of samples, not one sample per call. A block of hundreds or thousands of samples costs about the same as one sample.

Other publishers:

| Publisher | Use it for |
|---|---|
| `hub.timestamped_publisher(signal, start=0)` | Samples that each carry their own timestamp. Call `publish(timestamps, values)` |
| `hub.control_publisher(signal)` | Control values. Call `publish(t, value)` or `publish_many(timestamps, values)` |

Always open publishers in a `with` block, or call `close()` when you are done.

## 8. Subscribing

Read samples yourself:

```python
with hub.subscribe(va, start=t0) as sub:
    ts, vals = sub.read(timeout=1.0)       # the next batch
    ts, vals = sub.read_all(timeout=10.0)  # everything until the subscription ends
```

Or get each batch through a callback, which runs on a separate Python thread:

```python
def on_data(timestamps, values):
    print(len(values), "new samples, last value", values[-1])

with hub.subscribe(va, start=hub.now(), on_data=on_data) as sub:
    ...  # keep the script running
```

If your callback raises an exception, delivery keeps going. When the subscription closes, the SDK raises `CallbackError` with your original exception as its `__cause__`. `sub.callback_errors` lists them all.

Several signals:

| Call | Result |
|---|---|
| `hub.subscribe_many([va, vb, vc], start=t0)` | Batches for each signal, on one subscription. `read(which)`, `read_all()` returns a dict by signal, and `on_data(signal, timestamps, values)` |
| `hub.subscribe_aligned([va, vb, vc], start=t0)` | One row per timestamp, with the signals lined up on one time grid |

Leave out `end` (or pass `gs.LIVE`) to keep receiving live data. Pass `end=` to stop at a time.

## 9. History

```python
ts, vals = hub.fetch(va, start=t0, end=t0 + 2_000_000_000)   # [start, end)
latest = hub.previous_sample(va, lookback=30)                 # newest sample in the last 30 s, or None
if latest is not None:
    print(latest.timestamp, latest.value)
```

An empty range returns empty arrays. It is not an error.

## 10. Discovering signals

Publishers announce their signals in the hub's signal directory, called the Graph. To use discovery, connect with the Graph address, for example `gs.connect(..., graph=("127.0.0.1", graph_port))`. Then watch the Graph with a Graph query:

```python
QUERY = "{Signal+(IsLive:true){Id MeasurementPoint Quantity Rate Encoding}}"

with hub.monitor_signals(QUERY, requestor="my-app") as mon:
    signals = mon.next_signals(timeout=10)   # list of gs.Signal, or None on timeout
    for s in signals or []:
        print("found", s.measurement_point, s.quantity, s.rate)
```

The SDK reports the full set of matching signals each time it changes. You can also pass `on_change=callback`, which receives a list of signal-info dictionaries on a separate thread.

## 11. Credentials and permissions

On a Blueframe device, the SDK checks your application's permissions before protected operations and raises a Python exception if a permission is missing.

Credentials are never written to logs or included in error messages. Pass them to `gs.connect` instead of putting them in your script's output or in environment dumps.

The credential arguments and the permission error raised on a device are listed in the SDK README in SEL's repository, because they depend on SEL's Blueframe security configuration.

## 12. Crash recovery

With the bridge transport and `auto_restart=True`:

1. If the bridge process exits unexpectedly, the SDK starts a new one and reconnects with the same client name.
2. Every subscription continues from the last timestamp it received. The tests showed no gaps and no duplicates.
3. Every publisher raises `BridgeRestartedError` once, because samples sent just before the crash may be lost. Catch it and resend if that matters to you:

```python
try:
    pub.publish(t, values)
except gs.BridgeRestartedError:
    pub.publish(t, values)   # the bridge restarted; resend this block
```

Without `auto_restart`, a bridge crash raises `TransportError` and you must open a new client.

Other things the SDK protects you from:

* **Ctrl+C** stops your script within about half a second. No call blocks for more than 250 ms at a time.
* **Timeouts.** Every call has a deadline. A Python `TimeoutError` also cancels the call in Go.
* **`fork()`.** A client used in a forked child process raises a clear error instead of hanging. Create a new client inside each worker process.
* **Duplicate names.** Two open clients with the same name raise `ClientNameInUseError`. Pass `unique_name=True` in notebooks and scripts that you run more than once.

## 13. Errors

All errors are ordinary Python exceptions. No Go or C# stack traces are shown.

| Exception | Raised when | What to do |
|---|---|---|
| `GoSignalsError` | The hub or client rejects a call, for example a signal with no measurement point | Check the signal and arguments named in the message |
| `TransportError` | The bridge exited and `auto_restart` is off | Reopen the client, or connect with `auto_restart=True` |
| `BridgeRestartedError` | Once per publisher after a bridge restart | Resend the last block if it matters |
| `ClientNameInUseError` | Another open client already uses the name | Use a different name or `unique_name=True` |
| `CallbackError` | Your `on_data` callback raised | Look at `__cause__` and `callback_errors` |
| `ValueError` | Input is invalid, for example arrays of different lengths | Fix the input |
| `TimeoutError` | A call took longer than its deadline | Check that the hub is running and reachable |

## 14. Running on a Blueframe device

Blueframe only runs signed, containerized applications.

1. Develop and test your script on a development machine against the fake hub (section 3.3).
2. Package your script and the SDK as a Blueframe application with the Field SDK tooling.
3. Sign the application with SEL's application signing process.
4. Install it on the device. On the device, connect to the device's own Signal Hub.

The SDK was tested on a Blueframe device in Sprint 6 with both transports.

## 15. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: gosignals` | `PYTHONPATH` is not set | Run `export PYTHONPATH=$PWD/python` in `gosignals/pysdk` (Windows: `$env:PYTHONPATH = "$PWD\python"`) |
| Bridge not found | `build.sh` was not run | Run `./build.sh bridge testhub` |
| `TimeoutError` on connect | Wrong port, or the hub is not running | Use the `hub=` port that `testhub` printed |
| `ClientNameInUseError` | A previous run is still connected, or a notebook cell ran twice | Pass `unique_name=True` |
| Python exits with no traceback | A fatal error in the C# client, or the frozen ctypes/cffi transports | Use the bridge transport with `auto_restart=True` |
| Script hangs in a worker pool | A client was created before `fork()` | Create the client inside each worker |
| Fake hub does not build on Windows | It uses Linux-only signals | Run the fake hub on Linux and connect to it over the network |

## 16. API reference

Everything is imported from `gosignals`, usually as `import gosignals as gs`.

| Name | Description |
|---|---|
| `connect(host, port, name, transport="bridge", *, timeout=5.0, packet_rate=10, source_priority=0, nats=None, graph=None, publish_signals=False, auto_restart=False, unique_name=False)` | Opens a `Client`. `nats` and `graph` are `(host, port)` tuples. Use it in a `with` block |
| `Signal(measurement_point, quantity, rate, dtype="float32", metadata=False, units="")` | Names a signal |
| `VARIABLE_RATE`, `LIVE` | Constants for variable-rate signals and open-ended subscriptions |
| `Client.publisher(signal, start)` | Fixed-rate publisher. `publish(t0, values)` returns the number of samples sent |
| `Client.timestamped_publisher(signal, start=0)` | Publisher whose samples carry their own timestamps |
| `Client.control_publisher(signal)` | Publisher for control values |
| `Client.subscribe_control(signals, on_data=None)` | Subscribes to control signals |
| `Client.subscribe(signal, start, end=LIVE, on_data=None)` | One signal. `read()`, `read_all()`, `callback_errors`, `restarts` |
| `Client.subscribe_many(signals, start, end=LIVE)` | Several signals on one subscription |
| `Client.subscribe_aligned(signals, start, end=LIVE)` | Several signals on one time grid |
| `Client.fetch(signal, start, end, timeout=10.0)` | `(timestamps, values)` for `[start, end)` |
| `Client.previous_sample(signal, now=None, lookback=60.0, timeout=5.0)` | Newest `Sample(timestamp, value)` in the lookback window, or `None` |
| `Client.monitor_signals(query, requestor="", on_change=None)` | Returns a `Monitor`. `next()`, `next_signals()` |
| `Client.now()` | Current time in int64 nanoseconds |
| `Client.rates` | `floor`, `ceiling`, `time_at_index`, `index_at_time`, `samples_in_period`, `ns_per_sample` |
| `Client.close()` | Closes the client and its bridge. Safe to call twice |

## 17. Getting help

* Training material: [Training Guide](02_Training_Guide.md)
* Handover, deployment, and maintenance: [Handover and Deployment](03_Handover_and_Deployment.md)
* Design, tests, and results: [Final Report](../../Reports/03_Final_Report.pdf)
* Adding a new client function to the SDK: section 4 of the [Documentation and Extensibility Plan](../Sprint4/04_Documentation_and_Extensibility_Plan.md)
