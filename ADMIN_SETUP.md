# Admin access setup

KitabuSwap uses the existing Firebase Authentication login for both parents and administrators. Admin access is assigned separately in Firestore; no admin password or role is hard-coded into the website.

## 1. Publish Firestore Security Rules

In Firebase Console, open **Firestore Database → Rules**, copy the rules from `firestore.rules`, and publish them. These rules protect the admin registry and restrict account, proposal, and guide data. If the Firebase project already has custom rules, review and merge them before publishing rather than overwriting them blindly.

## 2. Create the admin login

1. Open the deployed KitabuSwap site and create or sign in to the account intended for the administrator using Google or email/password.
2. In Firebase Console, open **Authentication → Users** and copy that account's UID.
3. In **Firestore Database → Data**, create a collection named `admins`.
4. Create a document whose document ID is exactly the copied UID. Add a field such as `enabled` with boolean value `true`.

The `admins/{uid}` document must be created in Firebase Console or with a trusted Admin SDK. Client-side writes to this collection are denied by the rules.

## 3. Share the website

Host `index.html` on a public HTTPS host (for example, Firebase Hosting or GitHub Pages) and share that public URL with the administrator. They sign in using the account added above; the **Admin** button then opens the dashboard. The dashboard reads live listings, proposals, guides, and parent accounts from Firestore.

## Existing listing privacy

Older listing documents may contain an `ownerEmail` field from the previous version. Firestore cannot hide individual document fields from public readers, so remove that field from existing listing documents in Firebase Console. New listings no longer store parent email in the public `listings` collection.
