SATHYA CHAT WEBSITE — SETUP

This package contains:
- index.html: responsive English chat website
- firestore.rules: basic Firestore access rules

IMPORTANT
This is a deployable starter, but it is NOT live until you connect your own Firebase project and deploy it. Do not put passwords, private keys, or personal credentials in the HTML file.

1. Create a Firebase project at https://console.firebase.google.com/
2. In Project settings > General > Your apps, add a Web app (</> icon).
3. Copy the Firebase web app config and replace the six PASTE_... values in index.html.
4. In Authentication > Sign-in method, enable Email/Password.
5. In Firestore Database, create a database.
6. Open Firestore Rules, replace the rules with the contents of firestore.rules, and Publish.
7. To host: install Firebase CLI on your computer, run:
     npm install -g firebase-tools
     firebase login
   In this folder, create firebase.json containing:
     {"hosting":{"public":".","ignore":["firebase.json","**/.*","**/node_modules/**"]}}
   Then run:
     firebase init hosting
     firebase deploy

Notes:
- Users register with an email address, display name, and password. This starter uses email/password authentication, not phone-number login.
- Each account can chat privately with another registered member.
- Do not use dates of birth as passwords. Use unique, strong passwords.
- The Firestore rules allow signed-in users to read member profiles so the member list can work. Avoid putting sensitive information in public profile documents.
- Test with two separate accounts before sharing the website link.
