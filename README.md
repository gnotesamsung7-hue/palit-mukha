# Palit-Mukha · AI video face swap

Swap a face in any video with a new face from a photo, several photos, or a video.
Expressions, head motion and lighting come from the clip; the identity comes from the new face.
Everything runs on the phone. Nothing is uploaded.

## Layout
- `docs/index.html` is the whole app (edit this one). `docs/vendor/` holds the face tracker
  (MediaPipe Face Landmarker, bundled for offline use) and the MP4 writer.
- `app/` is the Android wrapper: a full-screen WebView, file picker, and a bridge that saves
  exported videos to **Movies/Palit-Mukha** and opens the Share sheet.
- `.github/workflows/build-apk.yml` builds the APK on every push to `main`.

## First-time setup on GitHub
1. Create a new repository named `palit-mukha` (Public, no README).
2. Unzip this folder and upload **everything inside `palit-mukha/`** (Add file → Upload files).
3. The browser uploader often skips the hidden `.github` folder. If the **Actions** tab shows no
   "Build APK" workflow: Actions → *set up a workflow yourself* → name it `build-apk.yml` →
   paste the contents of `workflow-build-apk.yml` → Commit.
4. Wait about 4 minutes for the build (Actions tab, green check).

## Get the APK
https://github.com/gnotesamsung7-hue/palit-mukha/releases/tag/apk-latest

Every build is signed with the same key (kept in the 4 `ANDROID_…` secrets in **Settings → Secrets and variables → Actions**, never in the repo), so new builds install over
old ones. Needs Android 10 or newer.

## Optional web version
Settings → Pages → Branch `main`, folder `/docs` → Save. The app then also runs at
https://gnotesamsung7-hue.github.io/palit-mukha/
