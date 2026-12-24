# Nova: Mac assistant build plan

Dec 10, 2026 · @Yash Pattar

## Goal and honest take

Nova is a voice assistant that lives on your MacBook Air, wakes on a phrase, understands what you ask, and then actually does it on the Mac: opens apps, moves windows, reads and writes files, drives the browser, sends messages, and tells you what it did.

The hard part is not voice. Wake word, speech to text and text to speech are close to solved on Apple silicon. The hard part is the agent in the middle: turning a sentence into a safe, reliable sequence of Mac actions, recovering when a step fails, and not doing something destructive by mistake.

So "not just an API" should mean you own the architecture: the audio pipeline, the tool layer that controls macOS, the permission and confirmation rules, and the memory. The reasoning model itself can be local or cloud and should be swappable. A fully local model will be noticeably weaker at multi-step planning than a frontier cloud model, so the plan below keeps both behind one interface and lets you route by task.

## How Nova should behave

Nova should work the way Claude Duet works for you now: you give it commands and it carries them out, but it runs by itself on your laptop. A chief of staff on your Mac, not a chatbot.

- **Knows your context:** your projects, your schedule and what’s open on the Mac, so you don’t have to explain.
- **Speaks up only when it matters:** a meeting about to start or a build that finished, and stays quiet otherwise.
- **Gives the answer, not more work:** does the legwork and tells you the result in a line or two.
- **Asks before any action:** nothing runs on your Mac until you say yes.
- **Learns from you:** remembers your corrections and preferences, all stored locally.

## What it has to do on macOS

Eight layers, and each one that touches the Mac needs its own privacy permission in System Settings > Privacy & Security. Permissions attach to the app's code signature, bundle ID and path, so build it as a signed .app early; a loose Python script or a rebuilt binary tends to lose its grants.

| Layer | What it does | macOS permission |
| --- | --- | --- |
| Wake word | Listens all the time for one phrase, cheaply | Microphone |
| Speech to text | Turns your command into text, ideally streaming | Microphone; Speech Recognition if you use Apple's Speech framework |
| Reasoning and planning | Decides which tools to call and in what order | None (local model) or network (cloud model) |
| App and system control | Opens apps, clicks buttons, reads window contents, types | Accessibility |
| App scripting | Drives scriptable apps (Mail, Calendar, Finder, Music, Safari) through AppleScript, JXA or Shortcuts | Automation, granted once per target app |
| Screen understanding | Screenshots for the cases the Accessibility tree can't describe | Screen Recording |
| Files, shell and browser | Reads and writes files, runs commands, fills web pages | Files and Folders or Full Disk Access; browser automation needs its own setup |
| Memory and voice reply | Remembers your preferences and past tasks, speaks the answer | None |

A global push-to-talk hotkey is a useful backup to the wake word. Registering a hotkey is fine without extra grants, but reading every keystroke would need Input Monitoring, so avoid that.

## Options for each layer

Every layer except the reasoning model has a good free, on-device option on Apple silicon today. Picks marked "Start here" are my suggestion for a first build; checked against the sources at the end on 10 Dec 2026.

| Layer | Option | Runs | Strength | Catch | Pick |
| --- | --- | --- | --- | --- | --- |
| Wake word | [openWakeWord](https://raw.githubusercontent.com/dscripka/openWakeWord/HEAD/README.md) | Local | Free code (Apache 2.0); train your own phrase from synthetic clips | Pre-trained models are non-commercial (CC BY-NC-SA) and English only; needs threshold tuning | Start here |
| Wake word | [Picovoice Porcupine](https://picovoice.ai/platform/porcupine) | Local | Very accurate, easy custom phrases | [Free tier ended 30 June 2026](https://community.home-assistant.io/t/fyi-picovoice-confirmed-free-tier-accesskeys-will-stop-working-after-june-30-2026/1012744); enterprise only now | Skip |
| Speech to text | [Apple SpeechAnalyzer](https://developer.apple.com/documentation/speech/speechanalyzer) + SpeechTranscriber | Local | Built into macOS 26+, streaming results, no model to ship | Language list is per device; check `supportedLocales` for Hindi or Kannada before relying on it | Start here (English) |
| Speech to text | [WhisperKit](https://www.github.com/argmaxinc/WhisperKit/releases) v1.1.1 | Local, Core ML | Multilingual Whisper, live mic streaming, Swift package | Model files take disk space; heavier than Apple's engine | Use for Hindi or mixed speech |
| Speech to text | [mlx-audio](https://github.com/Blaizzy/mlx-audio) (Parakeet, Whisper, Voxtral Realtime) | Local, Python | Many models, some streaming | Python process to manage; check each model's license | Good for experiments |
| Reasoning | [Apple Foundation Models](https://developer.apple.com/documentation/updates/foundationmodels) | Local, free | About 3B on-device model, tool calling, structured output; macOS 27 model is better at instructions | Small model: fine for simple commands, weak at long multi-step plans | Fast path for simple commands |
| Reasoning | [MLX-LM server](https://developer.apple.com/videos/play/wwdc2026/232/) with a Qwen model | Local | OpenAI-compatible API with tool calling; M5 speeds up prompt processing | 16 GB RAM is shared with everything else, so expect a 4B to 8B quantized model (my estimate) | Offline mode |
| Reasoning | [Claude API](https://platform.claude.com/docs/en/about-claude/pricing) (Haiku 5.5 or Sonnet 5.5) | Cloud | Much stronger planning and tool use | Costs money and needs internet; Haiku 5.5 is $0.10 in / $0.50 out per million tokens (prompts up to 100k), Sonnet 5.5 is $2 / $10 | Later, once you choose to pay |
| Mac control | Accessibility API (AXUIElement) | Local | Reads real buttons, menus and text fields; fast and precise | Some apps expose a poor tree; needs Accessibility grant | Start here |
| Mac control | AppleScript / JXA through `osascript` | Local | Clean control of scriptable apps | Each app asks for Automation permission once | Start here |
| Mac control | [Shortcuts CLI](https://support.apple.com/guide/shortcuts-mac/apd455c82f02/mac) `shortcuts run "Name" -i in -o out` | Local | You build actions visually, the agent just calls them | Only as good as the shortcuts you make | Start here |
| Mac control | [Claude computer use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) (GA since 19 Aug 2026) | Your Mac executes, Claude decides | Works on any app by looking at the screen | Slow and costly (about 1,000 to 1,800 tokens per screenshot), reference setup is Linux, prompt-injection risk; Anthropic advises a sandboxed machine | Fallback only, with confirmation |
| Voice reply | Built-in macOS voices (AVSpeechSynthesizer) | Local | Instant, zero setup | Sounds robotic | Start here |
| Voice reply | [Kokoro-82M via kokoro-mlx](https://github.com/gabrimatic/kokoro-mlx) | Local | Natural voice, Apache 2.0 weights, has Hindi voices, streaming | Python and MLX dependency | Upgrade in phase 3 |
| Memory | SQLite plus local embeddings | Local | Private, simple, searchable | You design what to keep | Start here |

The honest trade-off: fully local means private, free and offline, but the planner will make more mistakes on multi-step tasks. Cloud reasoning is far more capable but sends your commands (and screenshots, if used) to a server. A router that sends simple commands to the local model and complex ones to the cloud gets most of both.

## Architecture

*Diagram: Every action passes the safety gate before it touches the Mac (assistant architecture · voice in, safety gate, Mac tools)*

Agent core, Swift menu-bar app\
Mac tools, one MCP server\
Listen · wake word or push-to-talk\
Speech to text · SpeechTranscriber or WhisperKit\
Voice reply · system voice, later Kokoro\
Memory · SQLite plus local embeddings · your preferences, past tasks\
Planner loop · picks tools, reads results, · retries or asks you\
Safety gate · every action waits for · your spoken yes\
On-device model · Foundation Models or MLX · simple commands, offline\
Cloud model, later · Claude Haiku or Sonnet · multi-step plans\
Accessibility · menus, buttons, text · Accessibility grant\
AppleScript · Mail, Calendar, Music · Shortcuts CLI\
Files and shell · allowlisted commands · Spotlight search\
Screen fallback · Vision OCR, then · computer use\
asks or reports\
approved actions

The planner never touches the Mac directly. Every tool call passes the safety gate, and one MCP tool server serves both the on-device and the cloud model, so you can swap models without rewriting tools.

## Build plan

Start with push-to-talk and five safe tools, get that reliable, then add the wake word, real app control, memory and vision in that order. Each phase ends with something you can use every day.

1. **Phase 0, setup.** Settle the questions below. Create a signed menu-bar app (Swift) and grant Microphone, Speech Recognition and Accessibility once, so grants survive rebuilds.
2. **Phase 1, first milestone: "push-to-talk command runner".** Hold a hotkey, speak, release. SpeechTranscriber turns it into text, the planner picks from five tools (open app, quit app, set volume, run a named Shortcut, find a file with Spotlight's `mdfind`), and a system voice says what it did. Every action goes to a log. Done when a set of 20 everyday commands you write works reliably.
3. **Phase 2, safety and wake word.** Every action waits for your spoken "yes" before it runs. Tag each tool as read-only, reversible or risky anyway, so you can relax the rule later without rewriting tools. Train an openWakeWord model for your phrase and keep the hotkey as backup.
4. **Phase 3, real Mac control.** Add an Accessibility tool that lists the front window's buttons and fields and presses them, AppleScript tools for Mail, Calendar, Music and Finder, file operations, and a shell tool limited to an allowlist. Add the local and cloud router. Swap in Kokoro for a natural voice.
5. **Phase 4, memory and context.** Store preferences and past tasks in SQLite with local embeddings, so "do what I did yesterday for the report" works. Add on-screen text reading with Apple's Vision OCR when the Accessibility tree is empty.
6. **Phase 5, vision fallback and browser.** For apps nothing else can drive, hand the step to computer use with screenshots, behind the same confirmation tiers. Add browser control for web tasks.

Build the Mac tools as one MCP (Model Context Protocol) server. Then the same tools work with Apple's model, a local MLX model or Claude without rewriting them, which is what makes this yours rather than a wrapper.

## First test commands

The first build is tested against these commands, agreed on 21 Dec 2026. Full Mac control is the long-term goal; this set proves the basics first.

1. Open an app, like VS Code or KiCad.
2. Find a file and open it.
3. Set the volume or brightness.
4. Open a website in the browser.
5. Search the web and read out the answer.
6. Take a screenshot.
7. Create a folder and move files into it.
8. Tell you the time, battery and Wi-Fi status.
9. Read out what’s on the screen.
10. Run one of your Shortcuts.

Nova should also work inside any app you ask it to open, not just launch it: search, open, pick and click the way you would. These are only the first test cases:

- **VS Code:** open a project, then pick a file and open it.
- **Spotify:** search for music using its search bar.
- **Spotify:** open your saved library.

The in-app commands and number 9 need the Accessibility tool to read and press things inside a window. The plan adds that tool in phase 3, so to test these in the first build it would have to move earlier.

## What makes Nova feel alive

Three qualities, built in this order: personality and natural voice first, then knowing your context, then speaking up on its own. Each one sits on top of the build phases above rather than replacing them, and every action it suggests still waits for your yes.

| Order | Pillar | What it means in practice | Built during |
| --- | --- | --- | --- |
| 1 | Personality and natural voice | One fixed persona (name, tone, short spoken replies) kept in a system prompt that every model uses; Kokoro voice instead of the system voice | Phases 2 and 3 |
| 2 | Knows your context | Knows your projects (an index of your project folders plus memory), your schedule (Calendar and Reminders, which need their own macOS permissions) and your Mac’s state (front app, open windows, recent files) | Phase 4 |
| 3 | Speaks up on its own | A background watcher with a few triggers, such as a meeting in 10 minutes, a long build finished or low battery; quiet hours and a limit on how often it talks, so it doesn’t get annoying | A new phase 6, after the rest works |

Proactive comes last because it’s the hardest to get right: an assistant that interrupts too often gets switched off.

## Self-learning, fully local

It learns from your corrections in two layers, both on your Mac. The first works from day one; the second is an optional upgrade once enough corrections pile up.

1. **Correction memory (build in phase 4).** When an answer or action is wrong and you correct it, it saves what you asked, what it did and what you wanted in SQLite with a local embedding. Before each reply it looks up similar past corrections and follows them. This takes effect immediately, and you can list or delete what it learned.
2. **LoRA fine-tune with MLX (later option).** Once there are a few hundred corrections (my estimate), it runs a small LoRA fine-tune of the local MLX model overnight while plugged in; [MLX-LM supports fine-tuning](https://developer.apple.com/videos/play/wwdc2026/232/). It tests the new adapter on held-out corrections before switching to it and keeps the old one for rollback.

The honest caveat: with few examples a fine-tune can overfit and get worse, so the correction memory gives most of the benefit. The fine-tune applies to the MLX model; I didn’t check whether Apple’s built-in model can be adapted the same way.

## Questions to settle before coding

1. **Local, cloud or hybrid reasoning?** Decided on 10 Dec 2026: hybrid design, but no spending for now. The cloud model stays switched off and everything runs on-device until you choose to turn it on.
2. **Which languages will you speak to it?** Decided on 10 Dec 2026: English only, so speech to text uses Apple's SpeechTranscriber.
3. **What are the first 10 tasks it must do?** Decided on 21 Dec 2026: the long-term scope is full Mac control, meaning anything you can do with the trackpad and keyboard. The starter test commands were settled the same day; see First test commands above. With no paid cloud, the screen-reading fallback in phase 5 would need a local vision model instead of Claude computer use, which I expect to be less reliable, so Accessibility and AppleScript should carry most of the work.
4. **Wake word or push-to-talk?** Decided on 10 Dec 2026: push-to-talk hotkey first, wake word added in phase 2. Wake phrase: “Hey Nova”.
5. **Swift or Python?** Decided on 10 Dec 2026: a Swift app with a small Python helper for the wake word and MLX models.
6. **How much should it do without asking?** Decided on 10 Dec 2026: it asks before every action. The risk tiers stay in the code so this can be relaxed later.
7. **How much disk can it use?** Decided on 10 Dec 2026: up to 10 GB, enough for one 4B to 8B local model plus speech and voice models.
8. **Which macOS version is on the Mac?** Settled on 10 Dec 2026: macOS 27, so SpeechAnalyzer and the newer on-device Foundation Model are both available.
9. **Personal tool or something you'll demo or release?** Decided on 19 Dec 2026: personal only, nothing to sell, so any free model can be used.

## Sources

- [Apple SpeechAnalyzer documentation](https://developer.apple.com/documentation/speech/speechanalyzer)
- [Apple SpeechTranscriber documentation](https://developer.apple.com/documentation/speech/speechtranscriber)
- [Foundation Models updates, Apple](https://developer.apple.com/documentation/updates/foundationmodels)
- [Foundation Models framework announcement, Apple Newsroom](https://www.apple.com/in/newsroom/2025/09/apples-foundation-models-framework-unlocks-new-intelligent-app-experiences/)
- [WWDC26: Run local agentic AI on the Mac using MLX](https://developer.apple.com/videos/play/wwdc2026/232/)
- [Ollama on MLX, The New Stack](https://thenewstack.io/ollama-taps-apples-mlx/)
- [WhisperKit releases](https://www.github.com/argmaxinc/WhisperKit/releases)
- [mlx-audio](https://github.com/Blaizzy/mlx-audio)
- [kokoro-mlx](https://github.com/gabrimatic/kokoro-mlx)
- [openWakeWord README](https://raw.githubusercontent.com/dscripka/openWakeWord/HEAD/README.md)
- [Picovoice free tier ending, Home Assistant community](https://community.home-assistant.io/t/fyi-picovoice-confirmed-free-tier-accesskeys-will-stop-working-after-june-30-2026/1012744)
- [Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)
- [Computer use generally available, Claude changelog](https://claude.com/changelog/computer-use-generally-available)
- [Run shortcuts from the command line, Apple Support](https://support.apple.com/guide/shortcuts-mac/apd455c82f02/mac)
- [OpenClaw macOS permissions notes](https://docs.openclaw.ai/platforms/mac/permissions)
