# App Hub

## Put it online (GitHub Pages)
1. Create a public repo, e.g. `app-hub`, and upload every file in this folder.
2. Settings > Pages > Deploy from a branch > main, / (root) > Save.
3. Your hub: https://YOUR-USERNAME.github.io/app-hub/

## Add a new app for everyone
Edit `apps.json` on GitHub (pencil icon), add one line under "apps", commit:
  { "id": "my-new-app", "name": "My New App", "url": "https://...", "topic": "tools" }
Names can be in two languages: "name": { "fr": "Santé", "en": "Health" } (works for apps and topics).
Optional: "color": "#2a5bd7", "icon": "https://.../icon-192.png"
To add a group, add a line under "topics": { "id": "travel", "name": "Travel" }
Every user sees the change the next time they open the hub, with a "New" badge.
Keep each "id" the same forever, or users will see the app as new again.

## For users
Open the hub link, then "Add to Home Screen". They can still add their own apps;
those stay on their phone. Topic hubs: open .../app-hub/#tools and add that too.
