# FactLens

Check the claims in a video, a podcast clip or a transcript. FactLens transcribes the speech, picks out the factual claims worth checking, searches the web for each one, and shows a verdict with its sources.

**Live:** https://factlens-mmbm.surge.sh

## How it works

1. Drop in an audio or video clip, or paste a transcript.
2. Speech is transcribed with Whisper (`openai/whisper-large-v3`).
3. A text model (`x-ai/grok-4.7`) extracts up to six checkable claims.
4. Each claim is searched with Exa (`web_search_exa`) through the Pollinations MCP server.
5. The model judges each claim only from the pages it found: true, false, mixed or unverifiable, with links.

## Pollinations

- Players sign in with the Pollinations Connect button and pay from their own balance. No key is pasted or stored.
- The whole default flow runs on quest credit: free speech and text models, and Exa search.
- Pollinations is the only backend. The app runs entirely in the browser.

Verdicts are AI-generated from web sources and can be wrong. Open the links and judge for yourself.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)
