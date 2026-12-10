HELLO — LABAN CONNECT
======================

This is a Vue + Firebase starter project.

WHAT IT DOES
- Email/password account registration and sign-in using Firebase Authentication.
- Saves user profiles in Cloud Firestore.
- Finds other registered HELLO users.
- Opens one-to-one conversations.
- Sends and receives live text messages using Firestore listeners.

IMPORTANT
- This is a starter, not a finished commercial messaging service.
- It does not include voice/video calls, image/file sharing, push notifications,
  phone-number verification, or end-to-end encryption.
- Test with two accounts before sharing publicly.
- The Firebase client configuration is included in the app. This is normal for
  Firebase web apps; security must be enforced with Firestore rules and Firebase
  Authentication. Do not put service-account private keys in this project.
- The supplied Firestore rules are a basic starting point. Review and strengthen
  them before a public launch, especially user-directory privacy and chat updates.

STACKBLITZ
1. In StackBlitz, use the project menu to import/upload this ZIP if available,
   or create a new Vite + Vue project and copy the files into the matching paths.
2. Make sure package.json includes the dependencies in this ZIP.
3. Wait for npm dependencies to install.
4. Open Preview.

FIREBASE
1. In Firebase Console, open Authentication > Sign-in method and enable Email/Password.
2. Open Firestore Database > Rules.
3. Replace the rules with the contents of firestore.rules and press Publish.
4. Test by registering two separate accounts and sending messages between them.

For a production launch, add abuse reporting, blocking, rate limits, privacy policy,
data deletion, monitoring, and a security review.
