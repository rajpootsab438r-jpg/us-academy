# Umer Science Academy website

This is a static Firebase Hosting site. The visitor website uses Firebase Web SDK 10.12.2, Cloud Firestore realtime listeners, Firebase Authentication (email/password), and Firebase Storage uploads. It has no build step or npm dependencies.

## Firebase setup

1. Create a Firebase project and register a Web app. Enable **Cloud Firestore**, **Firebase Storage**, and **Email/Password** under Authentication → Sign-in method.
2. In `public/index.html`, replace every `YOUR_...` value in `firebaseConfig` with the Web app configuration from Firebase Project settings. The `databaseURL` is included as a configuration placeholder but this site uses Firestore.
3. Replace `your-firebase-project-id` in `.firebaserc` with the Firebase project ID.
4. Create the administrator account in Firebase Authentication. Verify its email address, then set the same email in:
   - `ADMIN_EMAIL` in `public/index.html`
   - The email check in `firestore.rules`
   - The email check in `storage.rules`

   Set `ADMIN_USERNAME` in `public/index.html` to the username administrators will enter at sign-in (defaults to `admin`). That username maps to `ADMIN_EMAIL`; Firebase still verifies the actual account password, and Firestore/Storage rules continue to authorize only the matching verified email. Do not put an admin password or other credential in the website.

   The rules intentionally require this exact, verified account rather than granting write access to every signed-in user. Do not remove that restriction or publish a service-account credential in this website.
5. Deploy the site and rules from this folder:

   ```sh
   firebase login
   firebase deploy
   ```

   The Firebase CLI uses `firebase.json` to publish `public/` to Hosting and deploy the Firestore and Storage rules. You can also deploy only Hosting with `firebase deploy --only hosting`.

## Live content

Classes are stored as documents in the `classes` collection, notices in `notices`, and the CEO/app settings in `site/content`. Visitors receive updates via Firestore `onSnapshot` listeners. The built-in class cards remain visible alongside academy-added classes and are display-only defaults; they are not automatically written to Firestore. The welcome notice is a display-only fallback that is replaced once the first notice is published.

The admin panel is at the **Admin** navigation link. It supports add/edit/delete for stored classes and notices, and uploads CEO photos and APK files to the `academy/` Firebase Storage path. The download link may also be entered directly. Admin writes will work only after Firebase is configured, the matching verified admin account exists, and the rules are deployed.

Public website content and uploaded files are readable by anyone. Never upload private student records or sensitive information to these public paths.
