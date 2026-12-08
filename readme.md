# NoteNest

NoteNest is a native Android app (Kotlin, Jetpack Compose) that turns a study chapter into Cornell notes: cue questions, key notes and a summary. It supports UN Sustainable Development Goal 4 (Quality Education). CM3147 Native Mobile Apps coursework.

- **Name:** Nijhu Zaman Chowdhury
- **Student ID:** `2427918`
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

## Usage of Ai
Generative Ai Antropic claude has been used to debug myy code and structure the graddle and also used to implement the Gemini API key which I was finding difficult.

