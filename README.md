# Folder Test

A tiny throwaway iPhone app with one job: find out whether an app can keep access to a folder you pick in the
Files app (iCloud Drive, Dropbox...) after it is closed and reopened, and read the files in it.

It contains no Bass Buddy code, no songs and no personal data. It only lists and reads the folder you choose.

## What the test answers
1. Can the app list a picked iCloud Drive folder after being closed and reopened, with no prompt? (PASS/FAIL on screen)
2. Same for a Dropbox folder.
3. Can it read a file that is stored in the cloud but not downloaded to the phone? (READ OK / READ FAILED, with timing)

## How it is built
`.github/workflows/build.yml` builds it on a GitHub Mac and offers `FolderTest.ipa` as a download (an unsigned app).
AltStore signs it with your free Apple ID when you install it (valid for 7 days, which is plenty for a test).
