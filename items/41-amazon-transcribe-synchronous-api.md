# Amazon Transcribe synchronous API (TranscribeAudio)

## What it is

**Generally available.** `TranscribeAudio` returns a complete transcript in a single synchronous request and response within seconds—no S3 upload job to start, no polling, and no persistent streaming connection. It uses the same engine as batch transcription and supports word-level timestamps, always-on smart formatting, language identification, speaker diarization (2–30 speakers), channel identification (up to 2 channels), inline or stored custom vocabularies and filters, and PII redaction (`RedactedResults`). Pricing is `$0.0070` per minute of audio, billed per second.

## Why it fits our stack

Ideal for CDK-managed Lambda API routes behind a Next.js app that handle already-recorded audio—voice notes, push-to-talk agent turns, voicemail, or uploaded clips—where the user is waiting for the transcript and setting up an S3 + EventBridge + polling batch pipeline is unnecessary overhead. Keep streaming for live barge-in/full-duplex voice and batch for files over 1 hour or bulk jobs.

## Gotchas

- **Size, duration, and format limits:** Accepts audio from 0.5 seconds to 1 hour, up to **25 MB** inline (`MediaBytes`) or **500 MB** from Amazon S3 (`WAV`, `MP3`, `FLAC`, `M4A`, `MP4`, `Ogg`, `WebM`, `AMR`; prefer lossless FLAC or 16-bit PCM WAV for accuracy).
- **Client timeouts:** Longer recordings take longer to return; raise your HTTP/Lambda/SDK client timeout above the expected processing time and rely on SDK exponential backoff for throttling.
- **Language, Region, and PII redaction limits:** Supports 11 languages across 13 launch Regions (`us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-northeast-2`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `ca-central-1`, `eu-central-1`, `eu-west-1`, `eu-west-2`, `sa-east-1`). PII redaction supports 6 languages (English, Spanish, French, Italian, German, Portuguese) and is available in all launch Regions except `sa-east-1` (São Paulo).
- **Data opt-out:** By default, Amazon Transcribe can use processed content to improve the service; configure an AWS Organizations AI services opt-out policy if required.

## Official sources

- [AWS Machine Learning Blog: Amazon Transcribe synchronous API](https://aws.amazon.com/blogs/machine-learning/get-transcripts-in-seconds-with-the-new-amazon-transcribe-synchronous-api/)
- [TranscribeAudio API Reference](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_TranscribeAudio.html)
- [Amazon Transcribe Developer Guide](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html)
- [Supported languages and language-specific features](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html)
- [Opting out of using your data](https://docs.aws.amazon.com/transcribe/latest/dg/opt-out.html)
