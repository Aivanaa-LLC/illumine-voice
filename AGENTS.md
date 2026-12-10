# AGENTS.md: Illumine voice files

This repo hosts the optional on-device "Natural voice" files (Kokoro-82M ONNX model, voices and pronunciation packs) as GitHub release assets for the Illumine Bible app (`Aivanaa-LLC/Illumine`). Read README.md first.

## Rules

- Ship only files whose licences are documented in README.md (Apache-2.0 model and voices, data from public-domain texts and the app's own content). Add a licence line for anything new.
- Never rename or delete a release asset the shipped app downloads; publish a new release instead and update the app.
- The voice runs on the phone. Never add anything that sends reader data anywhere.
- Never submit the Illumine app to App Review without the owner's OK.
- Commit, push and merge every change to `main` on GitHub. Never leave work on a branch or only on a local machine.
- Never put secrets (API keys, passwords, tokens) in the repo.
