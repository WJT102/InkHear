<p align="center"><img src="icon.png" width="132" alt="InkHear"></p>
<h1 align="center">InkHear · 听墨</h1>
<p align="center"><em>Listen quietly. Think clearly.</em></p>
<p align="center">English · <a href="README.zh-CN.md">简体中文</a></p>

InkHear is a local-first meeting assistant for macOS. It transcribes conversations on your Mac, helps you ask follow-up questions during a call, and turns your notes into editable meeting minutes.

**Development preview** · This repository currently contains the project overview, icon and license. The application source and installer are pending public release.

## From an invitation to a follow-up

| Stage | What you can do in the development build |
| --- | --- |
| Prepare | Review your calendar, add context for the assistant and open a meeting link. |
| Listen | Capture microphone and system audio without inviting a bot. Follow the local Qwen transcript and review speaker labels. |
| Participate | Ask a question about the discussion, request a follow-up question or draft a reply. Save frequently used prompts. |
| Take notes | Mark important moments and use the recent transcript to complete a thought. |
| Share | Apply different custom templates to the same transcript to generate meeting minutes in different formats. Choose the output language and export an editable Word document. |
| Follow up | Organize meetings by project, search past discussions and track open tasks. |

For example, during a project review you can ask *“Which deadlines did we agree on, and which were only proposed?”* After the call, use your notes and the transcript to prepare a short update for the team.

## Privacy and language

The local transcription workflow runs on your Mac. AI assistance depends on your provider settings. A cloud provider may receive transcript excerpts, notes and selected context. Choose a local provider such as Ollama to process those prompts locally. Review speaker names, figures and decisions before sharing minutes.

The interface supports English and Simplified Chinese. Reports can follow the meeting language or use a language you select.

## Credits and license

InkHear is independently maintained and based on [Parrot](https://github.com/turantekin/Parrot). Thanks to the original author and contributors. InkHear builds on their work with local Qwen transcription, bilingual workflows, Tencent Meeting integration and Word export.

[GNU General Public License v3.0](LICENSE)
