CLIPPER APK - PHONE-ONLY CLOUD BUILD

1. In your phone browser, open https://github.com/new
2. Sign in, create a repository named Clipper, choose Public or Private, then tap Create repository.
3. In the new repository, use Add file > Upload files.
4. Upload BOTH items from this package:
   - Clipper-Android-Project.zip
   - .github/workflows/build-apk.yml
   IMPORTANT: GitHub's normal upload screen may hide dot-folders. If you cannot upload .github/workflows/build-apk.yml from your phone, use the alternative below.
5. Commit the uploaded files.
6. Open the repository's Actions tab. Select “Build Clipper APK” and tap “Run workflow” if it did not start automatically.
7. Wait for the workflow to finish with a green check mark.
8. Open the completed run and find Artifacts > Clipper-APK. Download it and extract app-debug.apk.
9. Open app-debug.apk on your phone and allow installation from your browser/files app if Android asks.

ALTERNATIVE FOR THE HIDDEN .github FOLDER:
In the repository, tap Add file > Create new file. In the filename field enter:
.github/workflows/build-apk.yml
Then paste the full contents of the build-apk.yml file from this package and commit it. Upload Clipper-Android-Project.zip separately.

The APK is not included in this package. GitHub Actions compiles it in the cloud. The current Clipper project is an MVP using visual-frame activity scoring; it is not a trained semantic AI editor and does not yet add auto-captions or 9:16 reframing.
