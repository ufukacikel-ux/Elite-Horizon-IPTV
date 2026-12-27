# Privacy Policy — Elite Horizon IPTV

[Türkçe](gizlilik-politikasi.md)

- **Application:** Elite Horizon IPTV (`com.aistudio.elitehorizon.iptvkzm`)
- **Version Scope:** v52.0 and later
- **Data Controller / Developer:** Horizon Desing Software
- **Contact Email:** ufukacikel@gmail.com
- **Effective / Last Updated:** December 27, 2026

## 1. Scope and Bring-Your-Own-Content (BYO) Model

**Elite Horizon IPTV** is a media player application that enables users to organize and play their own legally obtained IPTV playlists (**Xtream Codes API**, **M3U / M3U8**, and **Stalker Portal**) across Android phones, tablets, Android TV, and Android Auto (audio-only).

Elite Horizon IPTV **does not provide, host, distribute, or sell any TV channels, movies, series, media streams, or subscriptions**. Playlists and provider credentials configured by the user are never transmitted to developer-operated servers as media catalogs.

## 2. Data We Process and Sources

### 2.1. Data Stored Locally on Your Device by Default

- **IPTV Provider Credentials:** Server URLs, Xtream usernames/passwords, Stalker MAC addresses, and provider tokens added by you (encrypted on-device via Android Keystore AES-256-GCM).
- **Profiles & Parental Controls:** User profiles, Kids Mode preferences, daily screen-time limits, and versioned `PBKDF2-HMAC-SHA256` PIN hashes with cryptographic salts. Plaintext PINs are never stored.
- **Playback & App Preferences:** Favorites, watch history, resume playback positions, search history, scheduled EPG broadcast reminders, offline VOD files saved in app-specific storage, and UI/player settings.

### 2.2. Stability & Diagnostic Data (Optional, Off by Default)

This data is collected only if you turn on **Settings → Diagnostics and crash reports**. The option is off by default and you can turn it off again at any time; while it is off, no crash reports or usage statistics are sent to Firebase. While it is on, Google Firebase services are used strictly for crash reporting and app stability diagnostics:
- **Firebase Crashlytics:** Processes crash stack traces, exception types, device manufacturer/model, Android OS version, API level, free/total RAM metrics, and a Crashlytics Installation UUID when a crash or critical error occurs.
- **Firebase Analytics:** Processes screen transitions and basic non-content feature interactions (such as entering Picture-in-Picture mode or voice search query character length) associated with a Firebase App Instance ID.
- **No Advertising ID:** The app displays no ads. In Google Play builds, `AD_ID` and `ACCESS_ADSERVICES_*` permissions are removed from the merged AndroidManifest.

### 2.3. Optional Features & User-Connected Third-Party Services

- **User-Configured IPTV Servers:** Stream playback, catalog sync, and EPG downloads connect directly between your device and the IPTV server URLs you configure.
- **Google Drive Cloud Sync (Strictly Optional):** If you choose to connect your Google account, OAuth 2.0 requests only the minimal `https://www.googleapis.com/auth/drive.appdata` scope to store app backups exclusively inside your **own private Google Drive `appDataFolder`**. Your personal Google Drive files are never accessed, and no developer-operated cloud sync server is used. Your account name and email address are kept on the device only to show which account is connected and are not sent to the developer.
- **What the Drive Backup Contains and How It Is Protected:** The backup contains favorites, watch history, settings, and the IPTV sources you added (server address, username, password, MAC address). IPTV sources are encrypted with `AES-256-GCM`. If you do not set a sync passphrase, the decryption key is stored in the same backup; the backup is then protected by the security of your Google account, and signing in with that account is enough to restore your lists. If you set your own passphrase in settings, the key is not written to the backup and the sources can only be opened with that passphrase.
- **Trakt.tv & Simkl (Optional):** If you connect Trakt or Simkl via OAuth, watch progress and watchlist updates are sent to that platform.
- **TMDB & OpenSubtitles (Optional):** When metadata enrichment or subtitle lookup is requested, media titles or file hashes are queried over HTTPS.
- **File Picker, Camera & Microphone:** Local M3U and subtitle files are opened via the zero-permission Android Storage Access Framework picker (SAF `GetContent`; broad `READ_MEDIA_VIDEO` gallery permission is not used). `CAMERA` is used strictly on-device when scanning QR codes; `RECORD_AUDIO` is used only when pressing Voice Search to pass speech to the system recognizer.
- **Google Cast & DLNA:** When casting to a local receiver on your network, the selected stream URL and title metadata are transmitted to that device.

## 3. Purposes of Processing

- **App Functionality:** Playing user-provided streams, rendering EPG schedules, managing offline VOD downloads, and enforcing profile isolation and parental controls.
- **Analytics & Stability:** Identifying and fixing crashes, ANRs, and playback errors across mobile, tablet, and TV devices.
- **Security:** Encrypting credentials in hardware-backed Android Keystore and verifying backup integrity.
- **User-Initiated Sync:** Synchronizing state only with external accounts explicitly linked by the user.

We **do not sell** user data and **do not share** data for third-party advertising.

## 4. Data Security and Retention

- **Android Keystore Encryption:** Sensitive credentials and tokens are encrypted on-device with `AES-256-GCM`.
- **Transport Security:** Static third-party APIs (TMDB, Trakt, Simkl, OpenSubtitles, Google APIs, and DoH resolvers) enforce **HTTPS/TLS** via Android `network_security_config`.
- **Encrypted Backups:** Automatic OS cloud backup is disabled (`android:allowBackup="false"`). User-exported `.iptvbackup` files are encrypted with `AES-256-GCM` and passphrase-derived `PBKDF2-HMAC-SHA256` (100,000 iterations).
- **Log Redaction:** Passwords, tokens, MAC addresses, and sensitive URL query parameters are automatically redacted from diagnostic logs.

## 5. Data Deletion and Account Controls

- **Deleting All On-Device Data:** You can permanently erase all local databases, encrypted credentials, profiles, favorites, and watch history at any time via **Settings → Security → Wipe All Sensitive Data** inside the app, or via **Android Settings → Apps → Elite Horizon IPTV → Storage → Clear Data** (or by uninstalling the app).
- **Deleting Google Drive App Backups:** If you connected Google Drive sync, you can delete all app backups inside `appDataFolder` directly in-app via **Settings → Google Drive Cloud Sync → Delete App Cloud Backup** (without deleting local data or personal Drive files), disconnect via **Disconnect Google Account**, or remove hidden app data from Google Drive (*Settings → Manage Apps → Elite Horizon IPTV → Delete hidden app data*).
- **Revoking Third-Party Integrations:** Trakt and Simkl OAuth tokens can be disconnected in-app and revoked from your Trakt or Simkl account security settings.
- **No Developer-Hosted User Accounts:** Elite Horizon IPTV does not create user accounts or store user sync databases on developer-operated servers. For any privacy inquiries, contact **ufukacikel@gmail.com**.

## 6. Children's Privacy

Elite Horizon IPTV is a general-audience / adult (18+) media player utility and is not directed to children. Optional local **Kids Mode** and **Parental PIN** controls are provided solely to assist adult device owners in restricting playback on their household devices.

## 7. Your Privacy Rights and Contact

Depending on your jurisdiction (including GDPR, KVKK, and applicable regional privacy laws), you may request access, correction, deletion, or restriction of processing by contacting the data controller (**Horizon Desing Software**) at **ufukacikel@gmail.com**.
