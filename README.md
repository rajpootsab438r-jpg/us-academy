# Umer Science Academy website

This is a static Firebase Hosting site. The visitor website uses Firebase Web SDK 10.12.2, Cloud Firestore realtime listeners, Firebase Authentication (email/password), and Firebase Storage uploads. It has no build step or npm dependencies.

## Firebase setup

1. The website is configured for the Firebase project `us-academy-1`. Enable **Cloud Firestore**, **Firebase Storage**, and **Email/Password** under Authentication → Sign-in method.
2. Create the administrator account in Firebase Authentication. Verify its email address, then set the same email in:
   - `ADMIN_EMAIL` in `public/index.html` and `public/admin.html`
   - The email check in `firestore.rules`
   - The email check in `storage.rules`

   Set `ADMIN_USERNAME` in `public/index.html` and `public/admin.html` to the username administrators will enter at sign-in (defaults to `admin`). That username maps to `ADMIN_EMAIL`; Firebase still verifies the actual account password, and Firestore/Storage rules continue to authorize only the matching verified email. Do not put an admin password or other credential in the website.

   The rules intentionally require this exact, verified account rather than granting write access to every signed-in user. Do not remove that restriction or publish a service-account credential in this website.
3. Deploy the site and rules from this folder:

   ```sh
   firebase login
   firebase deploy
   ```

   The Firebase CLI uses `firebase.json` to publish `public/` to Hosting and deploy the Firestore and Storage rules. You can also deploy only Hosting with `firebase deploy --only hosting`.

## Live content

Classes are stored as documents in the `classes` collection, notices in `notices`, and the CEO/app settings in `site/content`. CEO portraits uploaded through the dedicated admin page are resized and compressed into a JPEG Data URL below 450 KB before being saved with the profile document. Visitors receive updates via Firestore `onSnapshot` listeners. The built-in class cards remain visible alongside academy-added classes and are display-only defaults; they are not automatically written to Firestore. The welcome notice is a display-only fallback that is replaced once the first notice is published.

The dedicated admin panel is available at `public/admin.html` and from the **Admin** navigation link. It supports add/edit/delete for stored classes and notices, updates the shared CEO/app settings, compresses CEO photos into Firestore-friendly Data URLs (or accepts a direct image URL), and uploads academy logos and APK files to the `academy/` Firebase Storage path. Admin writes will work only after Firebase is configured, the matching verified admin account exists, and the rules are deployed.

Public website content and uploaded files are readable by anyone. Never upload private student records or sensitive information to these public paths.
