# Momento Local

A Locket-inspired installable web app. No Supabase, no account or server, no fake photos or simulated camera recordings. Captured photos and videos, captions, local contacts and notes are stored in IndexedDB in the current browser profile. Settings use localStorage. Contacts and chat are local labels and notes only. Use History > Share to share a media file using the system share sheet when supported, otherwise download it. No cross-device synchronization, native widget, push notification or real messaging. Clearing browser data removes local moments; export important media.

## Run locally

```sh
python3 -m http.server 8080
```

Open http://localhost:8080 on the same device. For a phone use HTTPS hosting (GitHub Pages). Camera and microphone require permission and a secure context; browser support varies. Tap for a photo, hold 350ms to record up to 15s, release to finish. Gallery import is limited to 8 MB for video.

## GitHub Pages

Create an empty repository named Momento. Upload these files at its root or run the following from this folder (after creating the repository):

```sh
git init
git add .
git commit -m "Initial Momento local PWA"
git branch -M main
git remote add origin https://github.com/Raizo02/Momento.git
git push -u origin main
```

Enable Settings > Pages > Deploy from a branch > main / (root). GitHub Pages availability depends on repository visibility and plan. GitHub hosts code only; private media is not uploaded to GitHub. Install from Chrome or Safari after opening the HTTPS site.
