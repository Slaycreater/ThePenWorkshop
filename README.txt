REPAIRHUB V2 — THE PEN WORKSHOP (NO GOOGLE SIGN-IN)
==================================================

WHAT THIS VERSION DOES
- Customers continue as guests; Firebase creates a private anonymous session.
- The workshop host signs in with an email address and password.
- Firestore listeners deliver real-time order updates.
- Each customer session can read only orders created by that session.
- The configured host can see all orders and change their status.
- Responsive layout and installable app shell.

IMPORTANT PRIVACY NOTE
Guest customer access is tied to the browser's saved Firebase session. If a
customer clears site data, uses private/incognito mode, or changes device/browser,
they will not be able to recover their old guest session or see its orders. The
workshop host can still see and manage those orders. For recoverable customer
accounts, a separate sign-in method would be needed.

SETUP
1. Open https://console.firebase.google.com/ and create a Firebase project.
2. Add a Web App and copy its config into firebase-config.js.
3. Set HOST_EMAIL in firebase-config.js to the workshop host's email address.
4. Firebase Console > Authentication > Sign-in method: enable BOTH
   Anonymous and Email/Password. Do not enable Google for this version.
5. In Authentication > Users, add a user for the host using the same email
   address and a password. Keep the password private; never put it in this app.
6. In Authentication > Settings > Authorized domains, add your GitHub Pages
   hostname, for example slaycreater.github.io (if that is still your account).
7. Create a Firestore database.
8. Open Firestore > Rules. Paste firestore.rules, replacing
   REPLACE_WITH_HOST_EMAIL with the exact host email, then Publish.
9. Upload all files from this folder directly into the ROOT of your GitHub repo:
   index.html, firebase-config.js, firestore.rules, manifest.webmanifest,
   sw.js, README.txt, icon.svg.
   The rules file must also be pasted into Firebase Console; GitHub does not
   automatically publish Firestore rules.
10. Open the site. Customers choose Continue as customer. The host enters their
    email and password in the Host sign in section.

PRIVACY TEST
- Open the site in a customer browser and choose Continue as customer.
- Place a test order. It should appear on the host dashboard and that browser.
- Open another browser/device and continue as a different customer. It must not
  see the first customer's order.
- Change the first order's status from the host dashboard; the first customer's
  screen should update live.

LIMITATIONS
- Real-time database access requires internet; only the app shell can work offline.
- Guest customer identity is browser-specific and is not recoverable if local
  browser data is erased. Host access is recoverable through the host login.
- Firebase free-tier quotas and service availability apply.
- No payments, SMS/email alerts, or public order lookup are included.
- Firebase web config is public by design. Never publish service-account keys,
  private keys, or passwords. Firestore Security Rules enforce data access.
