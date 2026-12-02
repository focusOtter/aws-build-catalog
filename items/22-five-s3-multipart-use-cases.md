# Five S3 multipart use cases

## What it is

**Proposed builds** using the S3 part-ready notification and `GetPart`:

1. **Highlights:** Detect candidate plays in decodable video clips.
2. **Transcription:** Feed ordered, supported audio chunks to Amazon Transcribe streaming.
3. **Transcoding:** Stage decodable input segments for MediaConvert; do not assume it can read unfinished parts directly.
4. **Big imports:** Stage complete records, carry partial records across boundaries, and commit after upload succeeds.
5. **Upload scanning:** Begin incremental checks, but quarantine the upload and require a complete-file verdict before release.

## Why it fits our stack

Try a shared Next.js upload interface with independent CDK-managed processors for each file type.

## Gotchas

S3 parts are byte ranges, not record, frame, or security boundaries. Test arbitrary boundaries, retried parts, and aborted uploads.

## Official sources

- [S3 part-read launch](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/)
- [GetPart API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetPart.html)
- [Multipart upload workflow](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Amazon Transcribe streaming](https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html)
- [MediaConvert job inputs](https://docs.aws.amazon.com/mediaconvert/latest/ug/specify-input-settings.html)
- [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
