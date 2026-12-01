# User Training Guide (Sprint 6)

This guide collects the material for training SEL users on the Python SDK and records the training given to the client at the final review. It is written so that an SEL engineer can run the same session for new users after handoff.

## 1. Session record

| Item | Details |
|---|---|
| Date | November 2026, at the informal final review |
| Trainers | Team 03-SEL-BFSDK |
| Trainees | Joe Stanley (SEL), client and future owner of the SDK |
| Material | The final SDK and the demonstration application. The material is now collected in this guide and the [User Manual](01_User_Manual.md) |
| Outcome | The client reviewed the final SDK, including the C# version, and stated that the work met his expectations. See the [November MoM](../../Sprints/Sprint_6/MoM/) |

## 2. Who the training is for

* **Engineers** who will write Python scripts against Signal Hub (parts A to D).
* **SDK maintainers** at SEL who will build, test, and extend the SDK (part E).

No Go, C#, or networking background is needed for parts A to D.

## 3. Agenda (about 60 minutes)

| Part | Topic | Time | Hands-on |
|---|---|---|---|
| A | What the SDK is and how it fits Blueframe | 5 min | No |
| B | Install, start a hub, run the example | 15 min | Exercise 1 |
| C | Publish, subscribe, fetch, discover | 20 min | Exercises 2 and 3 |
| D | Crash recovery and errors | 10 min | Exercise 4 |
| E | Maintaining and extending the SDK | 10 min | Walkthrough |

## 4. Part A: the big picture

Points to cover:

1. Blueframe applications share real-time data through Signal Hub.
2. SEL already has Go and C# clients. The SDK wraps them instead of porting them, so SEL keeps one client per language.
3. The Python API is the same over both clients. Only the `transport` argument changes (User Manual section 4).
4. Data goes in and out as NumPy arrays. Timestamps are int64 nanoseconds. Errors are Python exceptions.

Show the layered architecture figure (Figure 2 in the [Final Report](../../Reports/03_Final_Report.pdf)).

## 5. Part B: install and first run

Follow User Manual section 3 on the trainee's machine.

**Exercise 1.** Start the fake hub and run the example:

```bash
./build/testhub
# in a second terminal, with the hub= port it printed:
python ../../sel-blueframe-sdk/docs/Sprint5/examples/pubsub_example.py <hub-port>
```

Success looks like this:

```
published 600 samples
subscriber received 600 samples, finished: True
fetch returned 600 samples, first three [0.         0.10452846 0.20791169]
```

## 6. Part C: the core API

Walk through User Manual sections 5 to 10, then:

**Exercise 2: publish and read back.** Change `first.py` from User Manual section 5 so that it publishes a 120 Hz `float64` signal named `FEEDER1.IA` for 30 seconds, then fetch seconds 10 to 20 and check that you get 1,200 samples.

**Exercise 3: subscribe with a callback.** Subscribe to `FEEDER1.IA` with `on_data`, print the number of samples in each batch, and publish again from a second client. Then make the callback raise on purpose, close the subscription, and look at the `CallbackError` that comes out.

## 7. Part D: when things go wrong

Open the demonstration application:

```bash
cd gosignals/pysdk
PYTHONPATH=python python3 demo/server.py
# open http://127.0.0.1:8765
```

Add two publishers and one subscriber, discover the signals on the Graph, subscribe, and stream.

**Exercise 4: crash recovery.** Press **Kill bridge** on a publisher. In the activity log, check that:

1. The bridge process was killed.
2. The SDK started a new bridge and reconnected within the same second.
3. The publisher reported the restart once, and the subscriber kept receiving data with no gap.

Then go through the error table in User Manual section 13 and the troubleshooting table in section 15.

## 8. Part E: for SDK maintainers

1. Build: `./build.sh bridge testhub` in `gosignals/pysdk`.
2. Test: run the full suite on every transport before every change. It ran 2,161 tests on October 30, 2026, and runs in CI in SEL's repository.
3. Add a client function: follow the process in section 4 of the [Documentation and Extensibility Plan](../Sprint4/04_Documentation_and_Extensibility_Plan.md). Add the facade function, add the call to the `.proto` file and regenerate the stubs, then add the Python method, tests on every transport, and a row in the User Manual API table.
4. Release: package and sign the application with SEL's signing process (see [Handover and Deployment](03_Handover_and_Deployment.md)).

## 9. Check for understanding

A trainee is ready when they can:

* Install the SDK and run the example without help.
* Explain when to use the bridge and when to use the C# transport.
* Publish a block of samples, subscribe to it, and fetch it back.
* Say what happens to a subscription and a publisher when the bridge crashes with `auto_restart=True`.
* Find the right exception in the error table for a failed call.

## 10. Feedback from the training

| Feedback | Response |
|---|---|
| The client reviewed the final SDK, including the C# version, and stated that the work met his expectations | Final SDK accepted for handoff to SEL |
| Earlier requests carried into the final SDK: performance-critical use, surviving restarts and crashes (Oct. 12), and the same benchmarks on the C# client (Oct. 26) | Crash recovery (FR7), the Go bridge as the default transport (#66), and the C# benchmarks (#62) |
