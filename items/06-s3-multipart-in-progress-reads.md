# S3 reads of in-progress multipart uploads

## What it is

`GetPart` reads a whole part or a byte range during and after multipart upload. The `s3:MultipartUpload:PartUploaded` notification signals a ready part. AWS documents the API for general purpose buckets.

## Why it fits our stack

Put early file processing in a CDK-managed S3 and Lambda backend for a Next.js uploader on Vercel or Amplify.

## Gotchas

Parts can upload out of order, and reusing a part number replaces the earlier part. Keep early results provisional and check GetPart permissions for the worker.

## Official sources

- [AWS S3 part-read launch](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/)
- [GetPart API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetPart.html)
- [Multipart upload process](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
