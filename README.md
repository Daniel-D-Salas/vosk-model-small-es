# vosk-model-small-es

The small Spanish speech recognition model of [Vosk](https://alphacephei.com/vosk/models), served by GitHub Pages so that web apps can download it.

- File: `model.tar.gz` (39816581 bytes)
- SHA-256: `acbd7c3ac25f208f5d63c65ac35b27deb45fe6be6d049311d156d5554c864797`
- URL: https://daniel-d-salas.github.io/vosk-model-small-es/model.tar.gz

## Origin and license

`vosk-model-small-es-0.42`, Copyright AC Technologies LLC (Alpha Cephei), downloaded from https://alphacephei.com/vosk/models and distributed under the Apache License 2.0 (see `LICENSE`). The model files are unmodified.

## How it was packaged

The official zip repackaged as a gzipped tar, keeping its top folder (the format `vosk-browser` expects):

```sh
unzip vosk-model-small-es-0.42.zip
tar -czf model.tar.gz vosk-model-small-es-0.42
```
