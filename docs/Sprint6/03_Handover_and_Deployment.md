# Handover and Deployment (Sprint 6)

This document records how the final SDK was deployed and delivered to SEL, where every project material is, and what SEL needs to maintain the SDK. It follows the [Sprint 5 deployment plan](../Sprint5/03_Deployment_Plan.md).

## 1. Delivery status

| Step | Status | Evidence |
|---|---|---|
| SDK moved onto SEL's C# client with Python.NET (#61) | Done | Final Report Tables 26 and 33 |
| C# benchmarks repeated with the Sprint 4 measurements (#62) | Done | Final Report Section V.3 |
| Contract tests against a real Signal Hub (#63) | All tests passed | Final Report Table 26 |
| Bridge tests on Windows x86_64 and Linux aarch64 (#64) | All tests passed | Final Report Table 30 |
| Credentials and permission checks (FR9, FR10) on a Blueframe device (#65) | All tests passed | Final Report Table 26 |
| Bridge made the default transport (#66) | Done | User Manual section 4 |
| SDK packaged and signed as a Blueframe application (#67) | Done with SEL's signing process | Final Report Table 22 |
| Full SDK suite in CI in the private repository (#68) | Done | Final Report Section V.1 |
| Private SDK repository handed over to SEL (#69) | Done | Section 3 below |
| Final client review | The client stated that the work met his expectations | [November MoM](../../Sprints/Sprint_6/MoM/) |
| User training | Held at the November review | [Training Guide](02_Training_Guide.md) |
| Final demonstration and formal delivery | Scheduled for December 4, 2026 | Final Report Section IX |

The Sprint 6 work used SEL's C# client, a real Signal Hub, and Blueframe hardware, so it was done on SEL's systems. The code and test logs stay with SEL because they contain SEL Confidential code.

## 2. Deployment environment

Deployment is on premise. Blueframe runs signed, containerized applications on SEL-3350, SEL-3355, and SEL-3360 computers and on virtualized servers. An engineer's script ships inside a Blueframe application together with the SDK, and connects to the Signal Hub on the same device.

| Environment | What runs there |
|---|---|
| Developer machine (Linux x86_64, Windows x86_64, Linux aarch64) | SDK, fake Signal Hub, demonstration application, Field SDK devcontainer |
| SEL test environment | SDK against a real Signal Hub, with SEL's Go and C# clients |
| Blueframe device | Signed application with the SDK and the engineer's script |

## 3. Deployment process

There is no continuous delivery. Each release is built with the build script, tested in CI, and signed by SEL.

1. **Set up the developer machine.** Install the team's VS Code extension and run **BlueFrame SDK: Launch** (User Manual section 3.1).
2. **Build.** In `gosignals/pysdk`, run `./build.sh bridge testhub` and install the Python packages (User Manual section 3.2).
3. **Test locally.** Run the full suite on every transport against the fake hub, then the publish and subscribe example.
4. **Push.** CI in SEL's repository runs the full SDK suite. CI in this public repository runs the [Tests workflow](../../.github/workflows/tests.yml) (COMTRADE, Python.NET spike, VS Code extension).
5. **Package and sign.** Package the script and the SDK as a Blueframe application with the Field SDK tooling and sign it with SEL's application signing process.
6. **Install on the device.** The application connects to the device's Signal Hub.

## 4. Handed-over materials

| Material | Location | Owner after handoff |
|---|---|---|
| Python SDK source, Go bridge, Python.NET adapter, fake Signal Hub, test suite, demonstration application, build script | SEL's repositories (SEL Confidential). Formerly `calebh13/gosignals` | SEL |
| Public repository: COMTRADE tools, Python.NET spike, VS Code extension, all documentation | https://github.com/calebh13/sel-blueframe-sdk | Team, shared with SEL |
| User Manual | [docs/Sprint6/01_User_Manual.md](01_User_Manual.md) | SEL |
| Training Guide | [docs/Sprint6/02_Training_Guide.md](02_Training_Guide.md) | SEL |
| Final Report | [Reports/03_Final_Report.pdf](../../Reports/03_Final_Report.pdf) | Team |
| Design and planning documents | [docs/Sprint4](../Sprint4/), [docs/Sprint5](../Sprint5/) | Team |
| Sprint reports and meeting minutes | [Sprints/](../../Sprints/) | Team |
| Blueframe Field SDK archive | Provided by SEL, not redistributed | SEL |

No SEL equipment remains with the team.

## 5. Maintenance notes for SEL

* **Keep the client unmodified.** All adaptation is in the Go facade and the Python.NET adapter. If a client signature changes, the facade build fails and names the function to update.
* **Run the full suite before every release,** on every transport and on the C# client.
* **Choose the transport per application.** Use the Go bridge with `auto_restart=True` when a session must survive a client crash. Use the C# transport for the lowest call cost.
* **Adding a function** takes 40 to 60 lines of facade or adapter code. The steps are in the [Documentation and Extensibility Plan](../Sprint4/04_Documentation_and_Extensibility_Plan.md).

## 6. Known limitations

| Limitation | Recommendation |
|---|---|
| A fatal .NET error in the C# client ends the Python process | Use the Go bridge when a session must survive crashes, or host .NET in a child process like the bridge |
| ctypes and cffi end Python on a Go crash | Kept frozen for testing only |
| Users need the Go toolchain to build the bridge | Publish wheels with prebuilt bridge binaries |
| Lazy production and connection events are not exposed to Python | Add them as the client interfaces allow |
| Blueframe interfaces other than Signal Hub (FR11) are not wrapped | Apply the same wrapping approach |
| Documentation is Markdown files, not a searchable site | Publish with MkDocs and generated reference pages |
