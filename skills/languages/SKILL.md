---
name: languages
description: Make the agent understand and speak languages other than English (Spanish, German, French, Italian, Portuguese and more), or several at once, by setting AssemblyAI-STT-3.7-Realtime-Agent's language_codes, the TTS language and voice, and the instructions together. Use when users will speak a language other than English, switch between languages, or when the agent should reply in another language.
---

# Languages

Three parts of the agent each need to know the language. Change them together in `src/bot.py`.

## Ask

- Which languages will users speak? One, or a mix (for example English and Spanish)?
- Which language should the agent reply in? The user's, or always one?

## 1. Speech-to-text

AssemblyAI-STT-3.7-Realtime-Agent recognizes many languages and switches between them on its own, with no settings. When you know which to expect, steer it toward them for better accuracy on short or ambiguous answers:

```python
from pipecat.transcriptions.language import Language

AssemblyAISTTService.Settings(
    ...,
    language_codes=[Language.ES],                 # one language
    # language_codes=[Language.EN, Language.ES],  # or a mix, still switching between them
)
```

Up to 10. Leave it unset for anything-goes multilingual. It can change mid-call, without reconnecting, by pushing `STTUpdateSettingsFrame(delta=AssemblyAISTTService.Settings(language_codes=[...]))`.

## 2. Text-to-speech

AssemblyAI TTS speaks English, Spanish, German, French, Italian and Portuguese:

```python
tts = AssemblyAITTSService(
    api_key=api_key,
    settings=AssemblyAITTSService.Settings(
        model="assemblyai-tts-1",
        voice=TTS_VOICE,
        language=Language.ES,
    ),
)
```

Any voice recorded in one of the six speaks all six, but sounds best in its own. The agent's default voice, Montgomery, was recorded in English, so you can keep `TTS_VOICE`; for the best results, switch it to a voice recorded in the agent's language, such as `aai-antonioluis` for Spanish. To find voices recorded in a language, see the [tts-voice skill](../tts-voice/SKILL.md) (`&language=spanish`).

Leave `language` out and the voice's own language is used; set it whenever the replies are in another language, since the TTS doesn't detect it.

## 3. The words

- Translate `GREETING`.
- Add to `INSTRUCTIONS` which language to reply in: "Always reply in Spanish." or "Reply in the language the user speaks."
- Write `prompt` (if set) in the expected language.

## Mixed-language calls

AssemblyAI-STT-3.7-Realtime-Agent follows a user who switches languages mid-call. The TTS speaks one language per session, so for an agent that replies in the user's language, prefer a voice recorded in the main language and tell the user that the reply language is fixed per call unless they want to build switching.

## Check it

Run `uv run src/bot.py`, talk at http://localhost:7860/client in the language, and listen to the reply. Add a test in `tests/test_bot.py` with a user line in that language, judging that the reply is in the right language.
