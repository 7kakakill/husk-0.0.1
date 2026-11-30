# Build Husk from VS Code on Windows

This project is an iOS app. VS Code can edit the source on Windows, but **Windows
cannot run Xcode or build an iOS IPA directly**. This folder adds a GitHub
Actions workflow that builds on a hosted macOS machine with Xcode.

## Steps

1. Extract this project and open the `Husk-3.4` folder in VS Code.
2. Create a new GitHub repository and upload/push the complete project folder.
   Keep `.github/workflows/build-husk.yml` in that exact location.
3. On GitHub, open **Actions** → **Build Husk IPA and TIPA**.
4. Choose **Run workflow**. Wait for the build to finish.
5. Open the completed run and download the `Husk-iOS-builds` artifact.
   It contains `Husk.ipa` and `Husk.tipa` if the build succeeds.

You can also trigger a build by pushing a commit to `main` or `master`.

## Important

- The workflow compiles the supplied Husk 3.4 source; it does not modify the
  Android compatibility layer or guarantee that a particular APK/game will run.
- The repository's own `scripts/ci_build.sh` builds dependencies, QEMU, the app,
  then packages both `.ipa` and TrollStore `.tipa`.
- This is a large native build and can take a long time. It may fail if an
  upstream dependency, SDK, or project script is incompatible with the hosted
  Xcode image. Read the failing step's log rather than treating a generated
  archive as a successful build.
- A `.tipa` is intended for TrollStore. A normal `.ipa` is for supported
  sideloading workflows. Neither is signed with your personal Apple account by
  this workflow.
- Use only apps/APKs you have the right to use. The project is GPL-2.0-or-later;
  preserve its licence and notices when distributing modified builds.
