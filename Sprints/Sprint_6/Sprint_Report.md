# Sprint 6 Report (Dates from Sprint 11/1 to Sprint 11/30)

## YouTube link of Sprint 6 Video
The Sprint 6 video is the recording of the final client demonstration on December 4, 2026, as the assignment allows. Unlisted YouTube link: to be added after the recording is uploaded.

## What's New (User Facing)
 * The Python SDK runs on SEL's C# SignalHub client through Python.NET, with the same Python API as the Go bridge (#61)
 * The bridge is now the default transport, so a crash in SEL's Go client no longer ends the engineer's Python session unless they opt out (#66)
 * Credentials are never written to logs or error messages, and application permissions are checked before protected operations (FR9, FR10) (#65)
 * The SDK was tested against a real Signal Hub (#63), on Windows x86_64 and Linux aarch64 (#64), and on a Blueframe device
 * The SDK is packaged and signed as a Blueframe application (#67)
 * Final [User Manual](../../docs/Sprint6/01_User_Manual.md), [Training Guide](../../docs/Sprint6/02_Training_Guide.md), and [Handover and Deployment](../../docs/Sprint6/03_Handover_and_Deployment.md) documents
 * [Final Report](../../Reports/03_Final_Report.pdf)

## Work Summary (Developer Facing)
Sprint 6 was the final sprint, and its goal was to finish the SDK on SEL's C# client, test it on real SEL systems, and hand it over. SEL's C# client, a real Signal Hub, and Blueframe hardware became available to the team only in this sprint, and all of them are SEL Confidential, so the team did the Sprint 6 work on SEL's systems and shared all of it equally in rotating pairs. Because the Python API and the test suite had been kept independent of the transport since Sprint 4, the move to C# needed a new adapter but no changes to user code or to the tests. The Python.NET spike from Sprint 5 had already answered the hard questions (generic methods, callbacks from a C# thread, and block array copies), so the adapter followed that design. The same benchmarks as Sprint 4 were repeated on the C# client, as the client asked on October 26. The team then ran contract tests against a real Signal Hub and the bridge tests on Windows and aarch64, added credential handling and permission checks and tested them on a device, packaged and signed the SDK, moved the full suite into CI in the private repository, and handed the repository to SEL. At an informal review in November, the team trained the client on the SDK, and he stated that the work met his expectations. The main lesson was that keeping one API and one test suite over interchangeable transports let the team change the underlying client in the last sprint without risk.

## Unfinished Work
All Sprint 6 issues were completed. FR11 (wrapping Blueframe interfaces other than Signal Hub) is Priority Level 2 and stays deferred, as agreed. The final demonstration and formal delivery to the client are on December 4, 2026, after the end of the sprint.

## Completed Issues/User Stories
Here are links to the issues that we completed in this sprint:

 * https://github.com/calebh13/sel-blueframe-sdk/issues/61
 * https://github.com/calebh13/sel-blueframe-sdk/issues/62
 * https://github.com/calebh13/sel-blueframe-sdk/issues/63
 * https://github.com/calebh13/sel-blueframe-sdk/issues/64
 * https://github.com/calebh13/sel-blueframe-sdk/issues/65
 * https://github.com/calebh13/sel-blueframe-sdk/issues/66
 * https://github.com/calebh13/sel-blueframe-sdk/issues/67
 * https://github.com/calebh13/sel-blueframe-sdk/issues/68
 * https://github.com/calebh13/sel-blueframe-sdk/issues/69
 * https://github.com/calebh13/sel-blueframe-sdk/issues/70

 ## Incomplete Issues/User Stories
 Here are links to issues we worked on but did not complete in this sprint:

 * None. All Sprint 6 issues were completed.

## Code Files for Review
The Sprint 6 SDK code is SEL Confidential and is in SEL's repositories. Please review the following public files, which were updated during this sprint, for quality:
 * [tests.yml](https://github.com/calebh13/sel-blueframe-sdk/blob/main/.github/workflows/tests.yml)
 * [01_User_Manual.md](https://github.com/calebh13/sel-blueframe-sdk/blob/main/docs/Sprint6/01_User_Manual.md)
 * [02_Training_Guide.md](https://github.com/calebh13/sel-blueframe-sdk/blob/main/docs/Sprint6/02_Training_Guide.md)
 * [03_Handover_and_Deployment.md](https://github.com/calebh13/sel-blueframe-sdk/blob/main/docs/Sprint6/03_Handover_and_Deployment.md)

## Retrospective Summary
Here's what went well:
  * One Python API and one test suite over every transport made the move to C# low risk.
  * The Python.NET spike in Sprint 5 meant the C# adapter had no surprises.
  * Rotating pairs spread knowledge of every part of the SDK across the whole team before handoff.

Here's what we'd like to improve:
   * Sprint 6 issues were recorded on GitHub at the end of the sprint instead of as the work happened.
   * Access to SEL's client and hardware came late, which pushed all real-system testing into the last sprint.
   * Both Sprint 6 client meetings were informal, and the minutes of the logistics meeting were written after the fact instead of within a day.

Here are changes we plan to implement in the next sprint:
   * This was the final sprint. For SEL: publish wheels with prebuilt bridge binaries so users do not need Go.
   * Publish the documentation as a searchable site with generated reference pages.
   * Extend the same wrapping approach to other Blueframe interfaces (FR11).
