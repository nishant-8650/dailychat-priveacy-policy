# Privacy Policy for DailycHat

**Effective Date:** December 13, 2026  
**Application:** DailycHat (`com.dailychat.app`)  
**Support Contact:** nr3364768@gmail.com

## 1. Overview
DailycHat is a real-time messaging application supporting private 1-on-1 chats, group chats, and a shared Daily Global Chat room. This Privacy Policy describes what data the application currently collects, how it is processed and stored across Firebase services, the application server, and your device, and which retention or operational details cannot be verified from the application codebase alone.

## 2. Authentication & Account Information
- **Firebase Authentication:** Account sign-in and verification are handled by **Google Firebase Authentication**, supporting:
  - **Google Sign-In** (via Google OAuth on web or native Android sign-in).
  - **Email & Password** registration, sign-in, email verification, and password reset emails.
- **Optional Legacy Account Migration ("Old ID"):** Users migrating from an earlier account system can optionally verify an existing legacy username/email and password or recovery key through the application backend (`/api/migration/*`) to prefill and link their profile. For active Firebase-authenticated accounts, passwords and recovery keys are not stored by DailycHat itself; authentication is managed by Firebase Authentication.

## 3. Information Stored in Cloud Firestore
DailycHat stores account, directory, conversation, and message data in **Google Cloud Firestore**:

- **Private Account Record (`users/{uid}`):** Stores your Firebase UID, username, display name, email address, optional profile photo URL (`avatarUrl`), optional "About" bio, app preferences (dark/light theme mode, keyboard theme, preset wallpaper selection, chat bubble color, and notification preferences), and account/activity timestamps (`createdAt`, `lastSeenAt`). Your email address is stored only in this private document and is restricted by Firestore Security Rules to your signed-in account.
- **Public User Directory (`users_public/{uid}`) & Username Registry (`usernames/{usernameLower}`):** Stores your UID, username, display name, profile photo URL, "About" bio, online indicator (`isOnline`), discoverability flag (`isDiscoverable`), and timestamps. This directory information is readable and searchable by other email-verified DailycHat users so they can find you and start conversations.
- **Conversations & Messages (`conversations/{convId}`, `members/{memberId}`, `messages/{msgId}`):**
  - **Private & Group Chats:** Stores conversation metadata (name, description, group photo URL, member roles), text messages, stickers, reply previews, media attachment metadata (URL, file name, size, MIME type), and delivery/seen receipt lists (`deliveredTo`, `seenBy`). Firestore Security Rules restrict access to email-verified members of each conversation (with group settings and membership management restricted to group `admin` members).
  - **Daily Global Chat (`daily-global-chat`):** DailycHat automatically enrolls email-verified accounts into the shared Daily Global Chat room. Messages, attachment links, usernames, display names, and profile photos shared in Daily Global Chat are visible to all email-verified DailycHat users participating in that room.

## 4. Uploaded Media Storage & Access
- **Server-Hosted Uploads (`POST /api/media/upload`):** Profile photos, group photos, and chat attachments (supported images, videos, audio/voice notes, and documents up to 25 MB per file) are uploaded by verified users to the DailycHat Express application server (`uploads/` directory) and referenced by URL inside Cloud Firestore records.
- **Media URL Access Limitation:** Uploaded files are served from `/uploads/<generated-filename>` without per-conversation authentication checks on the media download route itself. Anyone who obtains the specific generated file URL can access that file.

## 5. Device-Local Storage & IndexedDB Chat Wallpapers
- **Custom Gallery Chat Wallpapers:** Custom images you choose from your device gallery for Private Chats, Group Chats, or Daily Global Chat are compressed in the browser/WebView and stored **only locally on your device** in **IndexedDB** (`dailychat_local_media_v1`), scoped per account UID and conversation ID. They are not uploaded to the application server or Cloud Firestore and can be replaced or removed in Settings or cleared locally.
- **Local Auth/UI Helper Storage:** Temporary client state (such as pending signup username or legacy migration claim data) may be stored locally in browser `sessionStorage` or `localStorage`.

## 6. Device Permissions (Android & Web)
Based on `android-release/AndroidManifest.xml` and browser/WebView APIs:
- **Internet & Network State (`INTERNET`, `ACCESS_NETWORK_STATE`):** Required for Firebase Authentication, Cloud Firestore real-time synchronization over HTTPS, and uploading/loading media.
- **Microphone (`RECORD_AUDIO`, optional):** Requested only when you actively tap the voice-message microphone button inside a chat.
- **Notifications (`POST_NOTIFICATIONS` / Browser `Notification` API, optional):** Requested only when enabled to show incoming message alerts.
- **Media & File Selection:** Photos, videos, audio, and documents are selected on demand via the system file/photo picker without requesting broad background storage permissions (`READ_EXTERNAL_STORAGE` / `MANAGE_EXTERNAL_STORAGE`).

## 7. Security Scope & Limitations
- Transport relies on HTTPS, and database access relies on Firebase Authentication email verification and Cloud Firestore Security Rules.
- **No End-to-End Encryption Claim:** Chat messages are **not** end-to-end encrypted on the client; message content and metadata are stored as structured Cloud Firestore documents accessible according to Firestore Security Rules and Firebase/Google Cloud infrastructure controls.

## 8. Data Retention, Deletion & Unverified Operational Details
- **In-App Deletion Behavior:**
  - Senders (and group admins within their groups) can delete individual messages. Deleting a message updates the Cloud Firestore document (`isDeleted: true` and clears `content`, `mediaUrl`, and `mediaName`), rather than hard-deleting the document, and **does not automatically delete** any previously uploaded file from the server's `uploads/` directory.
  - Group admins can delete group conversation records, and members can leave groups.
  - There is currently **no self-service "Delete Account" control** inside the app UI, and Firestore Security Rules disallow direct client deletion of `users/{uid}`, `users_public/{uid}`, and `messages/{msgId}` documents.
- **Details That Cannot Be Verified From the Codebase:**
  - **Retention Periods:** The application defines no automated data-retention period or scheduled purge/TTL policy for Cloud Firestore records, Firebase Authentication accounts, or server `uploads/` files.
  - **Manual Deletion Turnaround & Third-Party Hosting Terms:** Account/data deletion requests must be handled manually via the support email below; exact fulfillment timelines, server backup retention, and Google Cloud / Firebase regional hosting or subprocessor retention terms cannot be verified from the codebase alone.

## 9. Children's Privacy
DailycHat is not directed toward children under 13 (or the applicable age of digital consent in your jurisdiction).

## 10. Contact
For privacy inquiries or to request account and data deletion, contact:  
**Email:** nr3364768@gmail.com
