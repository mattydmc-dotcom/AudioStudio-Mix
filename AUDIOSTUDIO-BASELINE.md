# AudioStudio Mix — baseline 0

Original MixCanvas v1.9.5, commit 6f45eee431531a21385f94e61ad401d0fb8d02a4.
Upstream: https://github.com/sebedard-creator/MixCanvas

No application code, branding, engine or original license changed. Added a manually triggered Windows CI workflow for frontend and Rust tests. Workflow not executed yet.

The source archive lacks three files required by the embed-resources feature: onnxruntime.dll, onnxruntime_providers_shared.dll, open-unmix-vocals-fp16.onnx. Obtain from verified upstream sources and compare SHA-256 against THIRD_PARTY_NOTICES.md before attempting the single-file build. Do not substitute unknown binaries. The two included beat models match the published hashes.

The first baseline deliberately does not produce a portable executable. Full portable build, listening tests and two-hour performance tests remain pending. Preserve AGPL-3.0 and third-party notices. Review distribution obligations before publishing binaries.
