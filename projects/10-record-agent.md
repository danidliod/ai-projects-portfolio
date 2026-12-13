# Record Agent — from a meeting recording to a Hebrew summary in the inbox

**🟢 Live · in daily use for real meetings · from plan to first real summary in about 12 hours**

> A background service that picks up a consultant's meeting recordings, transcribes them in Hebrew on a GPU, has Claude write a structured Hebrew summary, archives everything to Drive and emails her the result — with no one pressing a button.

| | |
|---|---|
| **Timeline** | 13 December 2026: planning started just after midnight, the first commit at 00:39, deployed and verified on a sample by 07:40, and the first real Fathom meeting summarised and emailed at 12:45 — about 12 hours from plan to production |
| **Scale** | 19 commits · 72 test functions in 7 test files · ~3,000 lines of Python including tests · 7 build stages, each with a written report |
| **Sources** | Fathom recordings (polled automatically) + manually added audio/video files (mp4, m4a, mp3, wav) |
| **Output** | Transcript (text + subtitles), Hebrew summary, a dated Drive folder, an email |
| **Built with** | Python 3.12 · SQLite · Docker · RunPod serverless GPU · Claude Code (headless) · Google Drive and Gmail APIs |

## The problem
A consultant spends her day in meetings. Each one needs a transcript, a decision-and-tasks summary and a tidy place to file it. Doing that by hand takes real time, and the tools in the middle do not talk to each other: the recorder, a Hebrew speech model, a summariser, Drive and email. Hebrew makes it harder — general-purpose transcription is weak on it, and a summary has to be written in Hebrew, right to left, in a fixed structure she can rely on.

## What it does
1. **Finds recordings.** Every five minutes it asks Fathom for new meetings and requests a fresh download link for each (links expire, so it never reuses one). Files can also be added by hand with a single command.
2. **Cleans the audio.** ffmpeg converts it to mono 16 kHz, then checks for silence. A recording with no speech is stopped early and reported, instead of producing an empty summary.
3. **Transcribes in Hebrew.** The audio is cut at natural pauses into chunks, sent to a Hebrew-tuned Whisper model on a serverless GPU, and merged back with correct timestamps. Optional speaker labels are on in production.
4. **Summarises with Claude.** A headless Claude Code call writes a seven-section Hebrew summary from a fixed template. Long transcripts are summarised in parts first and then combined.
5. **Archives.** A Drive folder per meeting, organised by month and date, holding the recording, the transcript in two formats and the summary.
6. **Delivers.** A right-to-left HTML email with the summary, a link to the Drive folder and the transcript attached.
7. **Cleans up.** Temporary working files are deleted.

**When something fails:** the state is saved after every step, so a retry resumes from the step that failed instead of starting over. A failure sends a short email that names the step and the retry command, without including any transcript text.

## Architecture

```mermaid
flowchart LR
  F["Fathom API<br/>polled every 5 min"] --> Q["Job queue<br/>SQLite state"]
  M["Manual file<br/>ingest command"] --> Q
  Q --> A["ffmpeg<br/>audio and silence check"]
  A --> R["RunPod GPU<br/>Hebrew Whisper"]
  R --> C["Claude Code<br/>Hebrew summary"]
  C --> D["Google Drive<br/>dated folder"]
  D --> G["Gmail<br/>summary email"]
  G --> X["Cleanup"]
  Q -. "failure" .-> E["Failure email"]
```

The pipeline is a fixed list of seven steps: fetch, extract audio, transcribe, summarise, archive, notify, cleanup. Each job records the step it has reached, which is what makes retries safe.

## Technologies
- **Language and packaging:** Python 3.12, a command-line interface (run once, loop, retry, status, ingest)
- **State:** SQLite, with automatic schema migration of older databases
- **Transcription:** an ivrit-ai Hebrew Whisper model, run on a RunPod serverless GPU; a local CPU path with faster-whisper remains as a fallback
- **Summaries:** Claude Code run headlessly, on a subscription token, with tools disabled
- **Media:** ffmpeg, Opus chunking
- **Google:** Drive and Gmail APIs over OAuth with narrow scopes
- **Packaging and tests:** Docker, pytest (72 tests with the network mocked)

## Deployment
It runs as a Docker container on a small ARM cloud server, restarting automatically after a reboot, polling every five minutes. The container runs as a non-root user, logs rotate, and a deploy script syncs the code, rebuilds and fails loudly if the container or the status check is unhealthy. Secrets live in an environment file on the server and never in the repository; settings that are not secret sit in a config file.

It is live: real Fathom meetings are picked up automatically and the consultant receives the Hebrew summary by email. On the first real meetings, each job took about four to five minutes from being picked up to the email going out. Before that, the manual path was verified with a five-minute Hebrew sample (about seven minutes from adding the file to the email, including the five-minute poll wait), a 102-minute meeting was run end to end, a repeated ingest was not reprocessed, a deliberately corrupt file failed cleanly at the audio step, and speaker labelling was checked on a real 34-minute meeting.

## From plan to production in one day
| Time (13 Dec 2026) | Milestone |
|---|---|
| 00:30 | Planning starts from the written spec: decisions on where it runs, the source and the GPU |
| 00:39 | First commit |
| 07:40 | Seven build stages done, deployed to the server, verified end to end on a sample |
| 08:31 | A 102-minute meeting passes end to end |
| 12:45 | First real Fathom meeting summarised in Hebrew and emailed |
| 12:59 | Speaker labels added and checked on a real meeting |

## Decisions and challenges
- **Measure, then move the work.** The first plan transcribed on the server's CPU. Measured speed was about 4× slower than real time, so an hour-long meeting would take over four hours. The work moved to a serverless GPU, which measured around 0.2× real time, and the CPU path was kept as a fallback.
- **Idempotent by design.** Each recording has a unique ID, so overlapping polls and repeated manual ingests never create duplicates, and the summary email carries a stored message ID so a retry does not send it twice.
- **A real bug found by the acceptance run.** The final cleanup step was still a placeholder, so every job ended as failed after the email had gone out. It was caught only by running the whole chain, fixed, and covered by a test.
- **Privacy-minded alerts.** Failure emails contain the meeting name and the step, never transcript text or raw error output. Logs record sizes and timings only.
- **An honest trade-off on Drive access.** The narrow Drive scope cannot see files dropped into a folder by hand, so a "drop a file in Drive" inbox was not possible. Rather than request a broad, restricted scope, manual files go in through one command.
- **A channel that was dropped.** A WhatsApp alert was built but turned off, because the existing bridge has no way to send to a single person. Email is the only alert; the client stays behind a flag.
- **Handling messy API output.** The GPU service returns results nested several layers deep; the first parser silently returned nothing, which was found, fixed and tested.
- **Speaker labels as voices, not names.** The summary prompt treats the speaker labels as separate voices and names people only when the conversation makes it clear.
