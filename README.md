# Group HQ

A public request board for friends. The page is hosted on GitHub Pages and uses Cloud Firestore to share and persist requests.

**Privacy:** Anyone with the page URL can read the board and submit a request. Requests are public and cannot be edited or deleted through the page. Do not post private or sensitive information. Firestore's public write rules can be abused; this setup is intended for a small group, not sensitive or high-traffic use.

## Set up Firebase

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/) and add a web app.
2. In the web app settings, copy its Firebase configuration into `firebase-config.js`, replacing each `REPLACE_...` value. These web configuration values are public; never use a service-account key in this file.
3. Create a Cloud Firestore database.
4. In Firestore **Rules**, paste the contents of `firestore.rules` and publish them. These rules allow anyone to read and add requests, while blocking edits and deletes.
5. Commit and push the updated `firebase-config.js` to the `main` branch. The GitHub Actions workflow will publish the site.

The first 100 most recent requests are shown. Firebase's free quota and pricing limits still apply.
