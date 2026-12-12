# GBrams 1.3.3 - Vivo Universal Glass

This repository-ready source tree contains the Vivo Universal Glass UI change.

## GitHub upload from a phone

1. Extract this ZIP on your phone.
2. Open the extracted `GBrams-1.3.3` folder.
3. Upload the *contents* of this folder to the root of your GitHub repository (not this ZIP as one file).
4. Every individual file is below GitHub's 25 MB browser upload limit. The large base Gboard APK is stored as three ordered chunks in `prebuilt/`; `build_clean_apk.py` reassembles them automatically and checks `base_gboard.apk.sha256`.
5. Commit to the `main` branch. GitHub Actions will start from `.github/workflows/android.yml`.

Do not rename or reorder `base_gboard.apk.part00`, `.part01`, and `.part02`.
