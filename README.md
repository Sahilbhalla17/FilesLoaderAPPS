# Files Loader: desktop app downloads

**Files Loader** bulk-imports a folder tree of documents into Salesforce Files and attaches each file to the right record, by Salesforce Id or by a legacy ID field. It's built for acquisitions and data migrations.

The desktop app runs **entirely on your computer**. Files go straight from your PC to your Salesforce org, and there's no website or server in between.

## Download

| Platform | File |
|---|---|
| Windows 10 / 11 (64-bit) | [Files-Loader-Setup.exe](https://github.com/Sahilbhalla17/FilesLoaderAPPS/releases/latest) |
| Mac with Apple Silicon (M1–M4) | [Files-Loader-arm64.dmg](https://github.com/Sahilbhalla17/FilesLoaderAPPS/releases/latest) |
| Mac with Intel | [Files-Loader-x64.dmg](https://github.com/Sahilbhalla17/FilesLoaderAPPS/releases/latest) |

All versions are listed under [Releases](https://github.com/Sahilbhalla17/FilesLoaderAPPS/releases).

## Install

**Windows:** run the installer. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**. This appears because the installer isn't code-signed yet. Then open **Files Loader** from the Start menu.

**Mac:** open the `.dmg` and drag **Files Loader** into **Applications**. The first time, macOS says it can't verify the app: go to **System Settings → Privacy & Security** and click **Open Anyway**. This appears because the app isn't notarized yet.

## One-time Salesforce setup (admin)

In your org's External Client App for Files Loader:

- **Callback URL:** `http://localhost:47815/oauth/callback`
- **CORS allowed origin** (Setup → CORS): `http://localhost:47815`

The app's built-in **Setup guide** shows these with copy buttons, along with the rest of the steps (OAuth scope `api`, PKCE on, no client secret).

## Web version

Prefer not to install anything? Use **https://filesloader.vercel.app**, or try the **demo** with a simulated org (no Salesforce needed): **https://filesloader-demo.vercel.app**.
