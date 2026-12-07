# Kana Practice

Android app (Kotlin + Jetpack Compose) for self-testing hiragana and katakana writing.

## Run it
1. Open this folder in Android Studio (Koala or newer; JDK 17).
2. Let Gradle sync, then press Run on a device or emulator (Android 8.0+).

## How it works
- Home: pick Hiragana or Katakana. Past first-pass scores (date + %) are listed per script.
- Quiz: romaji prompt at top, draw in the top half, tap Reveal in the bottom half,
  then mark Correct or Repeat.
- Round 1 covers all 46 characters in random order. Repeats are reshuffled into
  further rounds until everything is marked Correct.
- Only the round 1 score is saved (when round 1 finishes), so quitting during
  repeat rounds still records it. Each run is saved as its own row.
