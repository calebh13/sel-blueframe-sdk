# SEL Blueframe Python SDK

## Project summary

### One-sentence description of the project

A Python SDK that wraps SEL's existing SignalHub client so engineers can publish, subscribe to, and look up Blueframe signals from Python without learning Go or the Signal Hub protocol.

### Additional information about the project

This is the WSU CptS 421-423 capstone project for Spring to Fall 2026, sponsored by Schweitzer Engineering Laboratories (SEL).

Blueframe is SEL's hardened, Linux-based operating system for automation and monitoring in substations and other operational technology sites. Applications on Blueframe move real-time data through Signal Hub, a service with a low-level binary TCP protocol. SEL already has Signal Hub clients in Go and C#, but the automation and electrical engineers who would use them mostly work in Python.

The SDK does not port the protocol to Python. A third copy of the client would drift from the other two and double the maintenance work. Instead, the Python SDK wraps an existing client and hides the Go or C# details behind a small Python API that takes and returns numpy arrays and raises normal Python exceptions.

Sprint 4 tested three ways of wrapping the Go client (ctypes, cffi, and a gRPC subprocess bridge). All three worked, but only the bridge keeps a crash in the Go code from taking down the engineer's Python session. The research also found that most of the effort with Go goes into glue code. Joe agreed that moving to the C# client with Python.NET is the correct move. The details are in the [Sprint 4 planning documents](docs/Sprint4/).

In Sprint 5 the C# client was not available yet, so the Go bridge stayed as the working SDK and was hardened so it recovers from its own crash. A Python.NET spike with a stand-in C# class measured what the C# path will look like, and the team CI pipeline runs on every push. See the [Sprint 5 report](Sprints/Sprint_5/Sprint_Report.md).

Sprint 6 was the final sprint. The SDK moved onto SEL's C# client through Python.NET with the same Python API, and the Go bridge became the default transport for SEL's Go client. The SDK was tested against a real Signal Hub, on a Blueframe device, and on Windows x86_64 and Linux aarch64, gained credential handling and permission checks, and was packaged and signed as a Blueframe application. The SDK repository was handed over to SEL, and the client trained on it at the final review. See the [Sprint 6 report](Sprints/Sprint_6/Sprint_Report.md), the [User Manual](docs/Sprint6/01_User_Manual.md), and the [Final Report](Reports/03_Final_Report.pdf).

## Installation

### Prerequisites

SEL Blueframe Field SDK is required to develop for Blueframe off-site. The Vanguard SDK is required to develop on-site.

The Python SDK also needs the following.

* git
* Python 3.12 (3.10 and 3.13 also tested)
* Go 1.25 or newer, to build the bridge
* .NET 10 runtime and SEL's C# SignalHub client, for the C# transport
* gcc, only for the frozen ctypes and cffi transports
* Read access to SEL's SDK repository, since the client is SEL Confidential

The COMTRADE code in `code/` needs Go 1.21 or newer. The Python.NET spike in `code/pythonnet-spike` needs Python 3.10 to 3.13 and the .NET 10 SDK. The VS Code extension in `code/extension` needs Node.js, VS Code, Docker, and the Dev Containers extension.

### Add-ons

* **numpy** holds sample values and timestamps on the Python side.
* **grpcio** and **protobuf** carry calls between Python and the Go bridge process.
* **cffi** loads the Go shared library for the cffi transport.
* **pytest** and **pytest-timeout** run the test suite and stop tests that hang.
* **@vscode/vsce** packages the VS Code extension.
* **pythonnet** loads the .NET runtime into Python and calls SEL's C# client in the C# transport, and the stand-in class in the Python.NET spike.
* **Blueframe Field SDK** (from SEL) builds, packages, and signs Blueframe applications.

### Installation Steps

The Python SDK and its build steps are in SEL's repository because the client is SEL Confidential. With access, install it like this (full steps, Windows commands, and troubleshooting are in the [User Manual](docs/Sprint6/01_User_Manual.md)).

```bash
git clone <sel-sdk-repo-url> gosignals
cd gosignals/pysdk
python3 -m venv .venv
.venv/bin/pip install numpy grpcio protobuf pythonnet
./build.sh bridge testhub
export PYTHONPATH=$PWD/python
./build/testhub   # in its own terminal; note the hub= port it prints
```

There is no seed data. The fake Signal Hub starts empty, and the publish and subscribe example loads its own 600 samples.

```bash
.venv/bin/python ../../sel-blueframe-sdk/docs/Sprint5/examples/pubsub_example.py <hub-port>
```

The public parts of this repo install like this, from a fresh clone on Linux. The same commands work on Windows with `.venv\Scripts\python` in place of `.venv/bin/python`.

```bash
git clone https://github.com/calebh13/sel-blueframe-sdk.git
cd sel-blueframe-sdk
```

COMTRADE reader and writer tests.

```bash
cd code
go test ./...
cd ..
```

Python.NET spike.

```bash
cd code/pythonnet-spike
python3 -m venv .venv
.venv/bin/pip install pythonnet numpy pytest
dotnet build csharp -c Release
.venv/bin/python -m pytest test_spike.py -v
.venv/bin/python spike.py
cd ../..
```

## Functionality

**Python SDK.** An engineer's script connects to Signal Hub, publishes a signal, and reads it back without touching Go.

```python
import numpy as np
import gosignals as gs

with gs.connect("127.0.0.1", 49000, name="relay-study", transport="bridge") as hub:
    va = gs.Signal("SUB1.BUS1", "VA", rate=60, dtype="float32")
    t0 = hub.rates.floor(1, hub.now()) - 20_000_000_000

    with hub.publisher(va, start=t0) as pub:
        pub.publish(t0, np.sin(np.arange(600) / 60))

    ts, vals = hub.fetch(va, start=t0, end=t0 + 2_000_000_000)
    last = hub.previous_sample(va, lookback=30)
```

Timestamps are int64 nanoseconds. Errors come back as Python exceptions such as `gs.GoSignalsError`. The same script runs on SEL's C# client by changing only the `transport` argument. With `auto_restart=True`, a crashed bridge restarts and subscriptions resume from the last timestamp. The [User Manual](docs/Sprint6/01_User_Manual.md) walks through publishing, subscribing, history, discovery, crash recovery, and errors, and the [Training Guide](docs/Sprint6/02_Training_Guide.md) has hands-on exercises.

**COMTRADE reader and writer.** `code/comtrade.go` reads and writes IEEE COMTRADE `.cfg` and `.dat` files. The tests write a sample file, read it back, and compare the two.

```bash
cd code
go test ./...
```

**Python.NET spike.** `code/pythonnet-spike` calls a stand-in C# hub class from Python to measure call cost, array copies, generic methods, callbacks and error handling. The results are in its [README](code/pythonnet-spike/README.md).

**VS Code extension.** `code/extension` extracts the Blueframe Field SDK, runs the SDK manager, and opens the devcontainer. Put `field-sdk.tgz` in `code/extension`, then package and install it.

```bash
cd code/extension
npm install
npm run package
```

Install the `.vsix` from the Extensions menu and run **BlueFrame SDK: Launch** from the Command Palette.

## Known Problems

* A fatal .NET error in SEL's C# client ends the Python process on the C# transport. Use the Go bridge with `auto_restart=True` when a script must survive a client crash. Run `.venv/bin/python spike.py` in `code/pythonnet-spike` and look at `crash_in_child_exit_code` to see the behavior.
* The frozen ctypes and cffi transports crash the Python process if the Go client exits or panics, and they hang in fork-based worker pools. They are kept for testing only.
* The fake Signal Hub does not build on Windows because `testhub/main.go` uses `SIGUSR1` and `SIGUSR2`. Run it on Linux and connect to it over the network.
* Users need the Go toolchain to build the bridge. Prebuilt wheels are recommended future work.
* Lazy production and connection events are not exposed to Python, and Blueframe interfaces other than Signal Hub (FR11) are not wrapped.
* Building the VS Code extension is slow because it bundles the 2.5 GB Field SDK archive.

## Contributing

The SDK is SEL Confidential and was handed over to SEL, so this repository is not open to public contribution. SEL engineers who maintain the SDK should follow section 8 of the [Training Guide](docs/Sprint6/02_Training_Guide.md) and the [Documentation and Extensibility Plan](docs/Sprint4/04_Documentation_and_Extensibility_Plan.md).

## Additional Documentation

  * [Sprint 1 Report](https://github.com/calebh13/sel-blueframe-sdk/blob/main/Sprints/Sprint_1/Sprint_Report.md)
  * [Sprint 2 Report](https://github.com/calebh13/sel-blueframe-sdk/blob/main/Sprints/Sprint2/Sprint_Report.md)
  * [Sprint 3 Report](https://github.com/calebh13/sel-blueframe-sdk/blob/main/Sprints/Sprint_3/Sprint_Report.md)
  * [Sprint 4 Report](https://github.com/calebh13/sel-blueframe-sdk/blob/main/Sprints/Sprint_4/Sprint_Report.md)
  * [Sprint 5 Report](Sprints/Sprint_5/Sprint_Report.md)
  * [Sprint 6 Report](Sprints/Sprint_6/Sprint_Report.md)
  * [Final Report](Reports/03_Final_Report.pdf)
  * [User Manual](docs/Sprint6/01_User_Manual.md)
  * [Training Guide](docs/Sprint6/02_Training_Guide.md)
  * [Handover and Deployment](docs/Sprint6/03_Handover_and_Deployment.md)
  * [Sprint 6 Minutes of Meetings](Sprints/Sprint_6/MoM/)
  * [Sprint 6 Presentation](Sprints/Sprint_6/Sprint%206%20Presentation.pptx)
  * [Sprint 5 User Guide](docs/Sprint5/01_User_Guide.md)
  * [Sprint 5 Compatibility Matrix](docs/Sprint5/02_Compatibility_Matrix.md)
  * [Sprint 5 Deployment Plan](docs/Sprint5/03_Deployment_Plan.md)
  * [Sprint 5 Minutes of Meetings](Sprints/Sprint_5/MoM/)
  * [Sprint 4 Python Binding Requirements and Architecture Plan](docs/Sprint4/01_Python_Binding_Architecture_Plan.md)
  * [Sprint 4 Compatibility, Maintenance, and Performance Plan](docs/Sprint4/02_Compatibility_Maintenance_Performance_Plan.md)
  * [Sprint 4 Testing and Development Process Plan](docs/Sprint4/03_Testing_and_Development_Process_Plan.md)
  * [Sprint 4 Documentation and Extensibility Plan](docs/Sprint4/04_Documentation_and_Extensibility_Plan.md)
  * [Sprint 4 Prototype Overview](docs/Sprint4/05_Prototype_Overview.md)
  * [Sprint 4 Minutes of Meetings](Sprints/Sprint_4/MoM/)
  * [Project Description](Reports/01_Project_Description.pdf) and [Requirements and Specifications](Reports/02_Requirements_and_Specifications.pdf)
  * Sprint videos for [Sprint 1](https://youtu.be/a1FaINWTAow), [Sprint 2](https://youtu.be/2cOXRF26fVw), [Sprint 3](https://youtu.be/-EzL6DnFo0w), [Sprint 4](https://www.youtube.com/watch?v=aWu-euDfJv8), and [Sprint 5](https://youtu.be/2oUGGHlFGZo), and Sprint 6 (the final client demonstration recording, linked in the [Sprint 6 report](Sprints/Sprint_6/Sprint_Report.md)), plus the [Sprint 5 demo recording](docs/PresentationsVideos/sprint_5_demo.mp4)
  * [Python wrapper demo video](https://youtu.be/ylGSQu6aIVY)
  * [Google Drive with Additional Documentation](https://drive.google.com/drive/u/1/folders/1l-EKSdQvaO1z8Cdv-wOVbb2EH3CFL6S-)

## License

No open-source license is granted. The project is being built for SEL, and the SDK code is in SEL's confidential repositories, so a `LICENSE.txt` is not included.
