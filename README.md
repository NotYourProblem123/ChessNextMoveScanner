# Chess Next Move Scanner (Android starter)

This is an Android Studio Kotlin starter project for a screen-capture-based chess **analysis** app.

## Included
- Android MediaProjection consent flow and foreground capture service.
- Engine result model designed for Stockfish UCI `MultiPV = 3`.
- Board-recognition interface and FEN result model.
- Minimal launcher UI.

## Not yet implemented
This is a starter scaffold, **not a finished APK**:
1. OpenCV board localization and piece classification.
2. Crop selection / board orientation correction and FEN validation UI.
3. Stockfish Android native binary (`arm64-v8a` / optionally `armeabi-v7a`) and UCI process adapter.
4. Rendering the three candidate moves and PV arrows on a board.
5. Automated tests with sample Chess.com board screenshots.

No Stockfish binary is bundled. Add a legally sourced Android Stockfish build under `app/src/main/jniLibs/<abi>/` and implement `ChessEngine` using its UCI protocol (`uci`, `isready`, `setoption name MultiPV value 3`, `position fen ...`, `go depth 18`).

## Build
- Android Studio with JDK 17.
- Android SDK Platform 35.
- Open this folder in Android Studio, sync Gradle, then Build > Build Bundle(s) / APK(s) > Build APK(s).

The app requests Android's explicit screen-capture permission. Android displays a system prompt before capture begins. The capture service currently creates a virtual display; frame processing is deliberately left as a TODO until the board-recognition pipeline is added.

Use this for study positions, puzzles, and post-game review. Do not use move suggestions as assistance during live rated games; follow Chess.com's fair-play rules.


## Build APK from a phone using GitHub Actions
1. Create a new **public or private** GitHub repository in the GitHub mobile app/browser.
2. Upload the extracted project files and folders to the repository root (not the ZIP file itself).
3. Ensure `.github/workflows/build-apk.yml` is included.
4. Open the repository's **Actions** tab and select **Build Android APK**.
5. Tap **Run workflow** if it has not started automatically after the first push.
6. When the run finishes successfully, open it, scroll to **Artifacts**, and download `ChessNextMove-debug-apk`.
7. Extract the artifact ZIP and install `app-debug.apk`. Android may ask you to allow installs from that browser/file manager.

This produces a debug APK of the current starter scaffold. It does **not** add the unfinished board recognition or Stockfish implementation.
