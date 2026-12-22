# acquired-models

Model files that the Acquired app for Mac downloads once, for image search that runs on the Mac itself.

`siglip2-v1` is Google's SigLIP 2 ([google/siglip2-base-patch16-224](https://huggingface.co/google/siglip2-base-patch16-224)), converted to Core ML: the image part with 16-bit weights, the text part with 8-bit weights. The files are attached to the [release](../../releases/tag/siglip2-v1), split into parts of 45 MB. `manifest.json` lists every part with its SHA-256 checksum.

The model is by Google and licensed under the Apache License 2.0, see [LICENSE](LICENSE).
