# Conversational voice agents on WebRTC with Amazon IVS

## What it is

**Reference architecture and Linux Broadcast SDK** pairing **Amazon IVS Real-Time Streaming** (managed global WebRTC with audio latency as low as 80 ms) with **Amazon Nova 2.5 Sonic** (`InvokeModelWithBidirectionalStream`) for full-duplex voice agents. Browsers and mobile apps join an IVS stage with short-lived participant tokens via the IVS Web/iOS/Android SDKs, while a server-side bridge joins the same stage using the **Amazon IVS Linux Broadcast SDK** (C library + Go `ivsclient` wrapper), handling barge-in interruptions, S3 recording, CloudWatch metrics, EventBridge events, and optional multi-participant human takeover or supervisor coaching.

## Why it fits our stack

Gives a Next.js web app (or mobile app) resilient UDP/WebRTC voice transport—avoiding TCP head-of-line blocking stalls that degrade WebSocket voice on congested networks—without operating self-hosted WebRTC SFU/TURN infrastructure.

## Gotchas

- **Not a Lambda workload:** The bridge runs as a stateful Linux process (the sample uses a Go service on Amazon Linux 2023 EC2—e.g. `t3.small` or `t4g.small` for one conversation—requiring `glibc >= 2.34` and `libcurl >= 7.68`, with no inbound security-group rules since both WebRTC media and Bedrock streams are outbound).
- **8-minute Bedrock bidirectional stream limit:** Amazon Bedrock closes `InvokeModelWithBidirectionalStream` connections after 8 minutes, so the bridge must proactively open a fresh Nova 2.5 Sonic stream for the participant before the cutoff and resample audio to 24 kHz in 32 ms frames.
- **Region & pricing scope:** Confirm both Amazon IVS Real-Time Streaming and Amazon Nova 2.5 Sonic are available in your target Region; costs span EC2/container compute, active IVS stage participants, and Bedrock model usage.

## Official sources

- [AWS Machine Learning Blog: Build conversational voice agents on WebRTC with Amazon IVS](https://aws.amazon.com/blogs/machine-learning/build-conversational-voice-agents-on-webrtc-with-amazon-ivs/)
- [Amazon IVS Real-Time Streaming User Guide](https://docs.aws.amazon.com/ivs/latest/RealTimeUserGuide/what-is.html#what-is-aws)
- [Amazon Bedrock `InvokeModelWithBidirectionalStream` API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithBidirectionalStream.html)
