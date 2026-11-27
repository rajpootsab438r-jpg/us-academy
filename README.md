# Umar Science Academy website

This is a static Firebase Hosting site. The visitor website uses Firebase Web SDK 10.12.2, Cloud Firestore realtime listeners, and Firebase Authentication (email/password). It has no build step or npm dependencies and does not use Firebase Storage.

## Firebase setup

1. The website is configured for the Firebase project `us-academy-1`. Enable **Cloud Firestore** and **Email/Password** under Authentication → Sign-in method.
2. Add the trusted administrator account under Firebase Authentication → Users → Add user. Both admin forms sign in directly with that account's email and password; no email or username alias is configured in the website.

   Firestore rules allow writes from any signed-in Firebase Authentication account, and reject signed-out visitors. Only create trusted accounts in Firebase Authentication; if public account creation is enabled for this project, disable it or use stricter rules before deployment. Do not publish a service-account credential in this website.
3. Deploy the site and rules from this folder:

   ```sh
   firebase login
   firebase deploy
   ```

   The Firebase CLI uses `firebase.json` to publish `public/` to Hosting and deploy Firestore rules. You can also deploy only Hosting with `firebase deploy --only hosting`.

## Live content

Classes are stored as documents in the `classes` collection, notices in `notices`, and the CEO/app settings in `site/content`. CEO portraits selected in the dedicated admin page are resized and compressed into a JPEG Data URL below 450 KB before being saved with the profile document. Academy logos use a direct image URL, and app releases use a direct APK download URL; neither requires Firebase Storage. Visitors receive updates via Firestore `onSnapshot` listeners. The built-in class cards remain visible alongside academy-added classes and are display-only defaults; they are not automatically written to Firestore. The welcome notice is a display-only fallback that is replaced once the first notice is published.

The dedicated admin panel is available at `public/admin.html` and from the **Admin** navigation link. It supports add/edit/delete for stored classes and notices, updates the shared CEO/app settings, compresses CEO photos into Firestore-friendly Data URLs (or accepts a direct image URL), and accepts direct URLs for academy logos and APK files. Admin writes will work only after Firebase is configured, the matching verified admin account exists, and the rules are deployed.

Public website content and linked images/files are readable by anyone. Never publish private student records or sensitive information.
