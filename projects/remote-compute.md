# Remote computing and game streaming

A private remote-computing setup designed to access a Windows desktop from a Mac laptop without moving workload onto the laptop.

**My contribution:** Defined the need for use away from home, directed setup and testing, compared display quality and latency, evaluated remote gaming and AI workload behaviour, and prioritized keeping the computer usable without exposing it directly to the public internet.

**Approach:** Private remote connectivity, authenticated access, remote development and hardware-accelerated game streaming. AI-supported troubleshooting helped configure and test the system.

**Learning:** Remote computing does not pool two computers' memory. Network latency, encoding quality and hardware resources affect whether a streamed application feels usable. Security and recovery matter when the machine is unattended.

**Status:** Personal system. No network addresses, access details, credentials or configuration files disclosed.

## Choosing where a workload runs

| Workload | What the remote setup changes | What still limits it |
|---|---|---|
| Local AI inference on a desktop | The laptop can request work without loading the model locally. | The desktop's model memory, compute resources and availability. |
| Interactive application streaming | The desktop renders the application and sends compressed frames. | Network latency, encoding quality, decoding and input responsiveness. |
| Cloud-hosted AI | A local upgrade can make the surrounding workflow more responsive. | Model availability, service limits and network round trips; local hardware does not directly accelerate cloud inference. |

The practical distinction is between moving **a task** to another machine and adding hardware to the laptop. The former is possible; the latter is not how remote computing works.

## What testing taught me

During AI-assisted setup and troubleshooting, a lower-bandwidth stream remained usable but fine details became visibly less sharp. A higher-quality stream improved clarity, with a higher configured bitrate. Gaming prioritizes responsive inputs and consistent frame delivery, while coding can prioritize text readability.

A useful evaluation procedure for future changes:

1. Start with a known-good connection and one application; record responsiveness and image quality.
2. Adjust one variable at a time, such as resolution or bitrate, rather than changing several settings together.
3. Compare the same scene or activity before and after the change; note dropped frames, compression artifacts and perceived input delay separately.
4. Test how the session handles a normal disconnect and reconnect before considering it reliable for unattended work.
5. Keep private access controls intact throughout testing.

The qualitative observations come from personal testing supported by AI-assisted troubleshooting. The procedure is a proposed repeatable checklist, not a claim of a published performance benchmark. This documentation was prepared with AI assistance; no connection identifiers, configuration or source code are included.
