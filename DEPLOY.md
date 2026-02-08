# Firebase Deploy Steps

## Prerequisites

- Node.js installed
- Firebase CLI installed: `npm install -g firebase-tools`

## Steps to Deploy

### 1. Login to Firebase

```bash
firebase login
```

This opens your browser to sign in with your Google account. Complete the sign-in flow.

### 2. Initialize Firebase (if not already done)

If this is your first time, link the project:

```bash
firebase use --add
```

Select your Firebase project or create a new one.

### 3. Set Environment Variables

Create a `.env` file (copy from `.env.example`) and set:

**Required for Admin Panel:**
- `ADMIN_PANEL_KEY` – The key users must enter to access `/admin` (e.g. `terabapbskd`)

**Optional (Firestore/Storage):**
- `USE_FIREBASE=true` – enables Firestore instead of local JSON
- `FIREBASE_SERVICE_ACCOUNT` – JSON string of service account key, for local dev or non-Firebase hosting
- On Firebase App Hosting, Application Default Credentials are used automatically

For Firebase Hosting, set these in [Firebase Console](https://console.firebase.google.com) → App Hosting → Environment variables.

### 4. Deploy

```bash
firebase deploy
```

This deploys:
- **Hosting** – your Next.js app (builds automatically)
- **Firestore** – rules from `firestore.rules`
- **Storage** – rules from `storage.rules`

---

## Accessing the Admin Panel (After Deploy)

Once deployed, your site will be live at a URL like:

`https://<your-project>.web.app` or `https://<your-project>.firebaseapp.com`

### Admin Panel URL

Open:

```
https://<your-site-url>/admin
```

Example: `https://nightmare-bots.web.app/admin`

### What You Can Do in the Admin Panel

| Tab | Actions |
|-----|---------|
| **Bots** | Add, edit, delete bots. Set icon, banner, name, description, invite link, features. |
| **Servers** | Add, edit, delete partner servers. Set icon, name, description, invite link. |
| **Commands** | Add, edit, delete bot commands. Link to a bot, set name, description, category. |
| **Team Members** | Add, edit, delete team members. Set **id**, **name**, **username**, **description**, **rank**, **image**. |
| **Contacts** | View contact form submissions. |

### Editing Team Members

- **ID** – Unique identifier (e.g. `bruce`)
- **Name** – Display name (e.g. Bruce)
- **Username** – Handle without @ (e.g. `shadowsprint001`)
- **Description** – Short bio
- **Rank** – Role/title (e.g. Founder, Developer)
- **Image** – Upload a profile photo (optional)

Team members appear on the public **Team Members** page (`/creators`).

---

## Quick Reference

| Step | Command |
|------|---------|
| Login | `firebase login` |
| Select project | `firebase use <project-id>` |
| Deploy all | `firebase deploy` |
| Deploy hosting only | `firebase deploy --only hosting` |

## Troubleshooting

- **Build fails locally**: Run `npm install` then `npm run build`. The EPERM spawn error can be caused by antivirus blocking Node workers—try temporarily disabling it or excluding the project folder.
- **Firestore not loading**: Ensure `USE_FIREBASE=true` is set in Firebase App Hosting environment config.
- **Upload fails**: Check Storage rules and that `USE_FIREBASE=true` is set.
