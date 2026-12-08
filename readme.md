# NoteNest

NoteNest is a native Android app (Kotlin, Jetpack Compose) that turns a study chapter into Cornell notes: cue questions, key notes and a summary. It supports UN Sustainable Development Goal 4 (Quality Education). CM3147 Native Mobile Apps coursework.

- **Name:** Nijhu
- **Student ID:** `[YOUR STUDENT ID]`
- **Branch for marking:** `main`

## Documents

- [design.md](design.md) – app description and design
- [security-review.md](security-review.md) – privacy and security review
- [tool-review.md](tool-review.md) – tool evaluation and reflection

## Features

- Upload a PDF, text file or photo of a page, or paste text
- Optional subject and level (e.g. O Level Physics)
- Cornell page with cues, notes and summary, plus a "test yourself" mode
- Share or delete notes
- Clear error messages and automatic retry when the AI service is busy

## Build and Run

1. Get a free Gemini API key at aistudio.google.com.
2. Add `GEMINI_API_KEY=your_key` to `local.properties` (this file is never committed). Optional: `GEMINI_MODEL=gemini-2.5-flash`.
3. Open the project in Android Studio, sync Gradle, and run `app` on an emulator (API 26+, internet on).
4. Unit tests: right-click `app/src/test` → *Run Tests*.

Targets API 36 (Google Play requirement from 31 August 2026).

## Generative AI Declaration

I used Claude (Anthropic) as a development assistant for starter code, debugging help and documentation drafts. I reviewed, tested, debugged and edited all output.
