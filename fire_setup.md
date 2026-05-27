# Firebase Setup Guide for Sticky Notes Widget

Follow these steps to set up your Firebase project and connect it to your Tauri application.

## 1. Create a Firebase Project
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Click **Add project** and give it a name (e.g., `StickyNotesWidget`).
3. (Optional) Enable Google Analytics and click **Create project**.

## 2. Register a Web App
1. On the Project Overview page, click the **Web icon (`</>`)** to add an app.
2. Give your app a nickname (e.g., `StickyNotes-Web`).
3. Click **Register app**.
4. You will see a `firebaseConfig` object. **Copy these values**.

## 3. Update the Code
1. Open `src/firebase.ts` in your project.
2. Paste your copied configuration into the `firebaseConfig` object:
   ```typescript
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_AUTH_DOMAIN",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_STORAGE_BUCKET",
     messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```

## 4. Enable Cloud Firestore
1. In the Firebase left sidebar, click **Build** -> **Firestore Database**.
2. Click **Create database**.
3. Choose a location and click **Next**.
4. Select **Start in test mode** for development (this allows anyone with the config to read/write for 30 days).
   - *Note: For production, you must set proper security rules.*
5. Click **Create**.

## 5. (Recommended) Configure Security Rules
To ensure your notes are persisted and accessible, your rules should look like this in the **Rules** tab of Firestore:

```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    match /notes/{note} {
      allow read, write: if true; // Only for development!
    }
  }
}
```

## 6. Local Development
Once the config is updated and Firestore is enabled, your app will automatically connect to your cloud database when you run:
```bash
npm run tauri dev
```
