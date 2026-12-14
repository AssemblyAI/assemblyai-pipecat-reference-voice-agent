---
name: tts-voice
description: Choose the agent's AssemblyAI text-to-speech voice, find and preview voices in the 4,000+ voice library, or use a cloned voice. Use when setting up a new agent's persona, or when the user wants a different voice (male, female, young, older, British, American, warm, deep, energetic, calm...), wants to hear voices, or wants their own or their brand's voice.
---

# TTS voice

The agent speaks with Pipecat's `AssemblyAITTSService` for AssemblyAI streaming TTS. The voice is set in `src/bot.py`:

```python
TTS_VOICE = "aai-montgomery"  # Montgomery
ASSISTANT_NAME = "Montgomery"
...
tts = AssemblyAITTSService(
    api_key=api_key,
    settings=AssemblyAITTSService.Settings(model="assemblyai-tts-1", voice=TTS_VOICE),
)
```

`ASSISTANT_NAME` is used in the greeting, the instructions and the STT's key terms. When the voice changes, change the name to the voice's name, unless the user wants the agent called something else.

## Ask

- Who's the agent for, and what should it sound like? Gender, age, accent, energy (calm, warm, upbeat, fast-paced).
- Does the user have a brand or person's voice to clone?
- What language will it speak? If not English, also use the [languages skill](../languages/SKILL.md).

## Find candidates

Every voice has an `id` (a UUID that never changes), a `name`, a `language`, a `description` and `tags`: `gender:female`/`gender:male`, `age:young`/`age:middle-aged`/`age:old`, `accent:british`/`accent:irish`/`accent:south-african`, and style tags such as `warm`, `deep`, `soft-spoken`, `energetic`, `expressive`, `fast-paced`, `breathy`, `unhurried`.

```console
set -a; . ./.env.local; set +a
curl -s "https://tts.us.assemblyai.com/v1/voices?scope=public&language=english&limit=100" \
  -H "Authorization: $ASSEMBLYAI_API_KEY" \
  | jq -r '.voices[] | select(.tags | index("accent:british") and index("gender:female")) | "\(.id)  \(.name)  \(.description)"'
```

`language` is one of `english`, `spanish`, `german`, `french`, `italian`, `portuguese`. Results come 100 at a time; while `has_more` is true, add `&cursor=<next_cursor>` for the next page. Offer the user two or three voices that fit, with their descriptions.

These twenty-three voices are the best starting points for a voice agent: conversational and natural, in this order:

| Voice | `TTS_VOICE` | Voice | `TTS_VOICE` |
|---|---|---|---|
| Montgomery | `aai-montgomery` | Hipolito | `aai-hipolito` |
| Selena | `aai-selena` | Horst Peter | `aai-horstpeter` |
| Wallace | `aai-wallace` | Hoyt | `aai-hoyt` |
| Charlotte | `aai-charlotte` | Irwin | `aai-irwin` |
| Arno | `aai-arno` | Jose Adrian | `aai-joseadrian` |
| Antonio Luis | `aai-antonioluis` | Kendra | `aai-kendra` |
| Arvid | `aai-arvid` | Lawanda | `aai-lawanda` |
| Brayden | `aai-brayden` | Leonce | `aai-leonce` |
| Darla | `aai-darla` | Malvina | `aai-malvina` |
| Ernest | `aai-ernest` | Nancy | `aai-nancy` |
| Gregorio | `aai-gregorio` | Peter | `aai-peter` |
| Gunther | `aai-gunther` | | |

Every voice recorded in one of the six languages speaks all six, but sounds best in its own. `assemblyai-tts-1` doesn't speak the voices recorded in other languages.

## Let the user hear them

One request turns a sentence into a WAV file. Use the agent's own greeting:

```console
curl -sS --fail-with-body https://tts.us.assemblyai.com/v1/speech \
  -H "Authorization: $ASSEMBLYAI_API_KEY" -H "Content-Type: application/json" \
  -d '{"text": "Hi, I'\''m Montgomery. How can I help?", "voice_id": "aai-montgomery", "container": "wav"}' \
  -o voice.wav && afplay voice.wav
```

`afplay` is macOS; on Linux use `aplay`; otherwise tell the user where the file is. To hear a voice speak another language, add `"language": "spanish"` (a name, not a code).

## Set it

Set `TTS_VOICE` to the voice's `id` (prefer ids to slugs: slugs can change) and `ASSISTANT_NAME` to its name. Run `uv run src/bot.py`, open http://localhost:7860/client and let the user hear the greeting.

## A cloned voice

Voices are cloned in the [AssemblyAI dashboard](https://www.assemblyai.com/dashboard), not in code. Set `TTS_VOICE` to the id the dashboard shows. A cloned voice sounds best in the language it was recorded in, and exists only in the region it was created in (see the [data-residency skill](../data-residency/SKILL.md)). See [Voice cloning](https://www.assemblyai.com/docs/tts/cloned-voices).

## If it fails

The TTS checks the voice when it connects, and the error is in the bot's log: `3012 voice_not_found` for an unknown id or slug, `3006` for a language the model doesn't speak, and `3014` `voice_not_paired` for a voice the model isn't ready on.
