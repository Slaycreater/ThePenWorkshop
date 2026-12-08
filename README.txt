REPAIRHUB V2 — THE PEN WORKSHOP
================================

WHAT V2 ADDS
- Google sign-in for host and customers.
- Live Firestore updates using real-time listeners (onSnapshot).
- Customers see only orders belonging to their Google account.
- The authorised host account sees all orders and can update status.
- Other customers cannot read another customer's orders.
- Responsive layout and an installable web-app shell.

IMPORTANT
This is a deployable starter project, not a live configured service yet.
You must create/configure a Firebase project and paste its web app settings.
Do not publish until the host email in BOTH firebase-config.js and
firestore.rules matches your own workshop Google account.

SETUP
1. Create a Firebase project at https://console.firebase.google.com/
2. Add a Web App to the project and copy its Firebase config.
3. Replace the placeholders in firebase-config.js with that config.
4. Set HOST_EMAIL in firebase-config.js to the workshop owner's Google email.
5. In Firebase Console > Authentication > Sign-in method, enable Google.
6. In Authentication > Settings > Authorized domains, add your GitHub Pages
   hostname: slaycreater.github.io (if that is still your hosting account).
7. In Firestore Database, create a database.
8. Open Firestore > Rules. Paste firestore.rules, replacing
   REPLACE_WITH_HOST_GOOGLE_EMAIL with the exact host Google email.
   Publish the rules.
9. Upload ALL files in this folder directly to the ROOT of your GitHub repo:
   index.html, firebase-config.js, firestore.rules, manifest.webmanifest,
   sw.js, README.txt
   (The rules file is copied manually into Firebase Console; it is not applied
   automatically just because it is in GitHub.)
10. Wait for GitHub Pages to publish, then open the site and sign in.

TEST THE PRIVACY MODEL
- Sign in with the host Google account on your computer: this is the host view.
- Open the website on a second device/browser and sign in with a different
  Google account: this is a customer view.
- Place an order from the customer device. It should appear on the host screen
  and the customer's screen in real time.
- Sign in with a third customer account: it should NOT see the first customer's
  order.
- Change the order status on the host screen: the first customer's screen
  should update automatically.

HOW ACCESS IS RESTRICTED
- Every order stores the creator's Firebase UID in ownerUid.
- Customers query only documents where ownerUid equals their own UID.
- Firestore security rules allow reads only to the owner or the configured host.
- Only the host email in the rules can update/delete orders.
- Do not weaken or remove the Firestore rules.

LIMITATIONS / NOTES
- Firebase free-tier quotas and Google/Firebase service availability apply.
- Real-time sync requires internet access. The app shell may load offline, but
  placing orders and receiving live updates require an internet connection.
- This version does not take payments, send SMS/email notifications, or provide
  a public order lookup. Orders are private to the owner and host.
- Host email is a public configuration value; the actual access control is
  enforced by Firestore Security Rules, not by hiding the host email.
- Firebase web config is designed to be public. Never put service-account keys,
  private keys, passwords, or secret credentials in this project.
