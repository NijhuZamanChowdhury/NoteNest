# NoteNest – Tool Review

> Check every sentence below matches what you actually did, and rewrite in your own words before submitting.

## Tools Used

- **Android Studio** – editor, Gradle, Compose Previews, Refactor → Rename, Logcat, Build Output.
- **Android Emulator** – rotation, airplane mode, testing PDF/text uploads.
- **Google AI Studio** – creating the Gemini API key and checking available models.
- **JUnit + fakes** – unit tests for validation, retries and the repository.
- **Git/GitHub** – `[how often you committed]`.

Android Studio's refactoring tools were the most useful: renaming the package across 24 files without breaking imports. Lint also flagged `isShrinkResources`, which I added. I kept `targetSdk 36` despite the IDE suggesting 37, because 36 meets Play's requirement and the lab machines may not have SDK 37. `[Add your own experience.]`

## Third-party Code

Patterns follow the Android Basics with Compose codelabs (AppContainer, ViewModel factory, type-safe navigation) and the official Retrofit and Gemini API documentation. `[Harvard references for any tutorials you used.]`

## Generative AI Reflection

**Key prompts and strategies:** gave Claude the coursework brief and asked for a grade-B Cornell-notes app in cyan and white, with no fabricated data; then sent screenshots of each error to debug step by step.

**AI errors found and corrected:**

1. **Missing import.** After adding retry code, the build failed with 10 "Unresolved reference" errors. The Build Output showed they all traced to `GenerateResponse` at line 122; I added the missing import and the build succeeded.
2. **Server errors treated as final.** The first version called Gemini once, so every 503 "model overloaded" reply showed an error. Testing on the emulator revealed this; the fix retries 5xx errors, falls back to other models, and logs Google's error message in debug builds.

**My design choices versus AI suggestions:** I chose SDG 4 and the Cornell-notes idea after the AI proposed air-quality and SDG apps; I picked the NoteNest name and a neutral `com.notenest` package. `[Add others.]`
