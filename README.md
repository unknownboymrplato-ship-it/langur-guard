# LANGUR GUARD — Static website

A lightweight bilingual Hindi/English website. No framework, paid API, database, or build step is required.

## Preview on your computer

Open `index.html` in Chrome. The UI works locally. Use **Load Audio** to test an MP3/WAV on that device. A file chosen with this button is NOT uploaded to the public website.

## Make an authentic recording available to every visitor

1. Obtain a recording you have permission to publish (check its licence/terms).
2. Create an `audio` folder if it does not exist.
3. Name the sound file exactly `langur-call.mp3` and place it in `audio/`.
4. Publish the updated files to GitHub Pages. The site automatically checks for `audio/langur-call.mp3`.

No fake sound is generated or shipped as a langur call. Until an owner-provided recording is added, playback remains unavailable except for a visitor's own locally selected file.

## Publish free with GitHub Pages

1. Sign in to your own GitHub account and create a **public** repository named `langur-guard` (or another name you prefer).
2. Upload all files and folders from this package. Make sure `index.html` is at the repository root.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main`, folder `/ (root)`, then save.
6. GitHub will show the public site URL in the Pages section. It normally follows `https://YOUR-USERNAME.github.io/langur-guard/`.

To manage the site later, edit files in your GitHub repository. Each commit to the selected branch is deployed automatically. GitHub Pages is free for public repositories under GitHub Free; its site and repository are public.

## Editing the site

- Text and layout: edit `index.html`.
- Theme colours: edit the CSS variables at the top of the `<style>` section.
- Playback settings: search for `selectedMode`, `volume`, and `duration` in the script.
- Public audio: replace `audio/langur-call.mp3` with a recording you are authorised to distribute.

## Safety

This is a sound-playback interface, not a scientifically validated monkey deterrent. Effectiveness is not guaranteed. Start at low volume, use short playback, do not corner or harm wildlife, and avoid loud sound near children or pets. The displayed volume percentage is not a calibrated decibel measurement.
