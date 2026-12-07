# OBD2 Assistant — OTA Update Server

Public release distribution server for **OBD2 Assistant** (`com.obd2assistant.app`).

## Endpoints

- **Primary OTA Manifest (instant update via GitHub Releases):**
  `https://github.com/agoy507/OBD2_AssistantServer/releases/latest/download/update.json`
- **Mirror Manifest (`main` branch):**
  `https://raw.githubusercontent.com/agoy507/OBD2_AssistantServer/main/update.json`
- **Releases & APK Archive:**
  https://github.com/agoy507/OBD2_AssistantServer/releases

All APK releases are signed with the official RSA-4096 release certificate and verified client-side by file size and SHA-256 checksum before installation.
