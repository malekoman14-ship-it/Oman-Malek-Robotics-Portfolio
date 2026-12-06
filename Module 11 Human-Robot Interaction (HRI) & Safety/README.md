# Module 11 · Human-Robot Interaction (HRI) & Safety

**Oman Malek**

## Lab 11 · PiDog voice interaction

I compared four text-to-speech tools (Espeak, Pico2Wave, Piper, and OpenAI TTS) and tested offline speech recognition with Vosk. I used the wake phrase “hey buddy” to start command input and observed how the PiDog responded.

[Read the Lab 11 and 12 report](Lab_11_and_12_Report.docx)

## What I learned

Piper sounded the most natural among the offline voices I tried. Vosk handled some short, clearly spoken phrases, while longer requests and nearby conversations led to incorrect transcripts. A misheard request could still produce a movement command. Push-to-talk, an approved command list, and confirmation before ambiguous movements are possible next steps.
