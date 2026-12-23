# FonadaLabs speech to text and text to speech

This fork supports Kapture 3.1 for transcription and Klone V3 Flash for generated speech. Configure each service independently in **Admin Settings → Audio**. The integration is available on this fork's `feat/fonadalabs` branch; the standard Open WebUI release does not include it.

## Speech to text

Open WebUI can use FonadaLabs Kapture 3.1 to transcribe dictated chat prompts and voice notes. Open WebUI branding and the rest of its audio settings remain unchanged.

An administrator can select **FonadaLabs Kapture 3.1** in **Admin Settings → Audio → Speech to Text**, enter a FonadaLabs API key, and choose the default source language. Keys are available from the [FonadaLabs console](https://fonadalabs.ai/console). The API base URL defaults to `https://api.fonada.ai`.

Supported source languages are auto-detect (`auto`), English (`en`), Bengali (`bn`), Gujarati (`gu`), Hindi (`hi`), Kannada (`kn`), Malayalam (`ml`), Marathi (`mr`), Odia (`or`), Punjabi (`pa`), Tamil (`ta`), and Telugu (`te`). A user may choose one of these in personal audio settings; leaving the personal language at **Default** uses the administrator's language. Set **Detect automatically** for language detection. Code-mix keeps English words in Latin script and supports auto, Hindi, Tamil, and Telugu.

The provider sends each completed recording as a multipart file request to `/v1/speech-to-text` with `model=kapture_v3_1`, `language`, and `mode`. Browser formats that Kapture 3.1 does not accept are converted to MP3 before upload. With preprocessing enabled, FonadaLabs recordings are split by both duration (at most 60 seconds) and size (at most 20 MB), including the final partial chunk. This avoids sending a long compressed recording as one request simply because it is small in bytes. Chunks run sequentially with a six-second pause between requests; rate-limit responses receive bounded delayed retries. Both chat uploads and the transcription page use this pipeline. Any failed chunk fails the request visibly instead of returning a successful partial transcript. This integration returns final transcripts after each recording; it does not display word-by-word interim text.

For environment-based configuration, set `AUDIO_STT_ENGINE=fonadalabs`, `AUDIO_STT_FONADALABS_API_KEY`, and optionally `AUDIO_STT_FONADALABS_API_BASE_URL`, `AUDIO_STT_FONADALABS_LANGUAGE`, and `AUDIO_STT_FONADALABS_MODE`.

## Direct audio-file transcription

Open **Transcribe audio** in the sidebar or visit `/transcribe`. Select an audio file and source language, then choose **Transcribe with FonadaLabs**. The raw ASR result appears on the same page and can be copied or downloaded as a text file. This flow does not use an LLM or the document indexing pipeline. It uses the administrator's FonadaLabs credentials and the existing STT permission check.

Service failures are displayed instead of an empty result. Temporary upstream failures are retried at most twice; retries cannot guarantee service availability. Word-by-word streaming and speaker labels are not provided.

## Chat attachments

With FonadaLabs selected, audio/video uploads in the chat composer are transcribed before sending. Video audio is extracted by the server. A transcript preview appears on success; the full text is attached for the chat model. Failed or pending transcription keeps the message in the composer, with retry/remove available. Retry requires the original file to remain in the current browser page; after a reload, remove and reattach a failed upload. Videos without an audio track fail explicitly. Configured MIME/extension restrictions still apply. Machine filesystem uploads retain their existing behavior.

## Text to speech

Select **FonadaLabs Klone V3 Flash** under **Admin Settings → Audio → Text to Speech**. Enter the API key and select the speech language. Choose a Voice Arena voice from the list, or enter its eight-character share ID in the voice field. The share ID must belong to a voice that supports the selected language. Save the settings, then use the speaker button on an assistant message to play the generated reply. Users can also turn on automatic response playback in their personal audio settings.

Klone V3 Flash supports Bengali (`bn`), English (`en`), Gujarati (`gu`), Hindi (`hi`), Kannada (`kn`), Malayalam (`ml`), Marathi (`mr`), Odia (`or`), Punjabi (`pa`), Tamil (`ta`), Telugu (`te`), and Urdu (`ur`). The voice list shows all voices FonadaLabs returns for the selected language; entering a share ID manually works if the catalog is unavailable.

The provider sends multipart form fields to `POST /v1/text-to-speech` with `model=klone_v3_flash`, `share_id`, `language`, `text`, and `output_audio_codec=mp3`. Open WebUI returns browser-playable MP3 and caches completed speech. This integration uses the one-shot API; playback begins after generation completes. It does not stream audio chunks or use the FonadaLabs WebSocket endpoint.

Environment configuration: `AUDIO_TTS_ENGINE=fonadalabs`, `AUDIO_TTS_FONADALABS_API_KEY`, `AUDIO_TTS_FONADALABS_LANGUAGE`, and `AUDIO_TTS_VOICE`. Optionally set `AUDIO_TTS_FONADALABS_API_BASE_URL`.

## Manual verification

1. Configure FonadaLabs under admin Audio settings. Use HTTPS or a forwarded localhost URL for microphone access, and allow the browser microphone permission.
2. Dictate a short prompt and check the resulting text before sending it.
3. Open **Transcribe audio**, upload a recording with known speech at its beginning and end, and compare the displayed and downloaded transcripts.
4. Repeat with a recording longer than 60 seconds. Check that the final spoken words are included; backend logs identify each processed chunk.
5. Attach an audio file and a video with an audio track in chat. Wait for transcription, inspect the transcript preview, and ask the chat model to summarize it. Verify the answer refers to the recording.
6. Check that a failed transcription stays visible in the composer, blocks sending, and can be retried or removed. Confirm an ordinary text-only chat still works.
7. Select Klone V3 Flash, configure a share ID for the selected language, save, and play an assistant reply with its speaker button. Confirm the MP3 plays, replaying the same text works from cache, and an invalid share ID gives a visible error.
8. Change the TTS language and select a matching voice. Confirm the previous language's voice is cleared and the new voice speaks in the selected language.

## Contribution scope

This change adds FonadaLabs ASR and TTS configuration, recorded speech and uploaded-media transcription, generated speech, and transcript context for chat. It also fixes Gemini tool-call replay and reports empty model responses explicitly. Open WebUI branding is preserved and no runtime dependencies are added.

Upstream submission requires an explicit maintainer invitation under the repository's contribution policy. A future PR must target `dev`, link the confirmed issue or discussion and invitation, include UI screenshots and verification results, and retain the CLA section for the contributor's own acceptance. Publishing this branch to a personal fork does not submit an upstream PR.
