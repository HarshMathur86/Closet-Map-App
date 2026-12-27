<div align="center">
  <img src="./mobile/assets/adaptive-icon.png" width="128" height="128" alt="ClosetMap Icon">
  <h1>ClosetMap - The Wardrobe App</h1>
</div>

<a href="https://github.com/HarshMathur86/Closet-Map-App/releases/download/BETA-version-1.4.0/ClosetMap-Beta-v1.4.0.apk">
  <img src="https://img.shields.io/badge/Download-APK-brightgreen?style=for-the-badge&logo=android" alt="Download APK">
</a>


ClosetMap is a comprehensive mobile application designed to help you organize and track your wardrobe. It allows you to digitize your closet, manage clothes, and find items quickly.

## Version Information

**Current Release:** v1.4.7
**Release Date:** 2026-12-27

### Release Notes — v1.4.7
This release bumps the project version to v1.4.7 across both the frontend and backend, resolves all npm security vulnerabilities across `mobile` and `backend`, hardens install scripts, and updates backend deployment configuration.

---

#### 🔒 Security
- **Mobile Vulnerability Remediation:** Resolved all npm vulnerabilities in `mobile/` (including `shell-quote`, `@xmldom/xmldom`, `compression`, `follow-redirects`, `node-forge`, `source-map-js`, `brace-expansion`, `@grpc/grpc-js`, `decode-uri-component`, `zod`, `minimatch`, and `glob`) via `npm audit fix` and dependency overrides in `mobile/package.json`. Added a `patch-package` fix (`mobile/patches/deepmerge+4.3.1.patch`) applied on `postinstall` to block prototype poisoning in `deepmerge@4.3.1`.
- **Backend Dependency Upgrades:** Upgraded `mongoose` to `^9.13.6` (updating the underlying `mongodb` driver) and scoped `minimatch@^11.0.27` to `nodemon` so `swagger-jsdoc` (`glob@7.1.6`) continues resolving `minimatch@3.1.5` cleanly. Both `mobile/` and `backend/` now report **0 vulnerabilities** on `npm audit`.
- **Install Script Hardening:** Configured `allowScripts` in `backend/package.json` and `mobile/package.json` to deny unnecessary lifecycle scripts (`@firebase/util`, `protobufjs`, `fsevents`, and `@scarf/scarf`).

#### ⚙️ Maintenance & Tooling
- **Executable Backend Entrypoint:** Added `#!/usr/bin/env node` shebang and executable permissions to `backend/server.js`, along with a `"bin"` entry (`closetmap-backend`) in `backend/package.json`.
- **Node.js Engine Pinning:** Added `"engines": { "node": "26.13.0" }` to `backend/package.json` for consistent cloud deployments.

---

<details>
<summary><strong>Previous Release — v1.4.6 (2026-10-29)</strong></summary>

This release updates the project version to v1.4.5 across both the frontend and backend, resolves frontend and backend npm vulnerabilities, and fixes Expo SDK package version compatibility issues.

#### 🔒 Security
- **Frontend Vulnerability Remediation:** Addressed high-severity npm vulnerabilities in the mobile project (including the security flaw in the transient dependency `image-size` used by Metro) by applying an override in `mobile/package.json` (resolving to `npm:image-size-next@^2.1.1`).
- **Backend Dependency Upgrades:** Upgraded backend dependencies (`body-parser`, `js-yaml`, `mongoose`, `protobufjs`, and `websocket-driver`) to secure versions. Both mobile and backend projects now report **0 vulnerabilities** on `npm audit`.

#### ⚙️ Maintenance & Tooling
- **Expo SDK Compatibility Fixes:** Resolved package mismatch errors flagged by `expo-doctor` by upgrading dependencies (including `expo`, `expo-camera`, `expo-dev-client`, `expo-image-picker`, `expo-linear-gradient`, `expo-linking`, `expo-navigation-bar`, `expo-router`, `expo-sharing`, and `react-native`) to compatible versions required by Expo SDK 55.

</details>

---


<details>
<summary><strong>Previous Release — v1.4.5 (2026-07-02)</strong></summary>

This release updates the project version to v1.4.5 across both the frontend and backend, resolves frontend and backend npm vulnerabilities, and fixes Expo SDK package version compatibility issues.

#### 🔒 Security
- **Frontend Vulnerability Remediation:** Addressed high-severity npm vulnerabilities in the mobile project (including the security flaw in the transient dependency `image-size` used by Metro) by applying an override in `mobile/package.json` (resolving to `npm:image-size-next@^2.1.1`).
- **Backend Dependency Upgrades:** Upgraded backend dependencies (`body-parser`, `js-yaml`, `mongoose`, `protobufjs`, and `websocket-driver`) to secure versions. Both mobile and backend projects now report **0 vulnerabilities** on `npm audit`.

#### ⚙️ Maintenance & Tooling
- **Expo SDK Compatibility Fixes:** Resolved package mismatch errors flagged by `expo-doctor` by upgrading dependencies (including `expo`, `expo-camera`, `expo-dev-client`, `expo-image-picker`, `expo-linear-gradient`, `expo-linking`, `expo-navigation-bar`, `expo-router`, `expo-sharing`, and `react-native`) to compatible versions required by Expo SDK 55.

</details>

---

<details>
<summary><strong>Previous Release — v1.4.4 (2026-07-02)</strong></summary>

This release resolves Node.js / Metro bundler security vulnerabilities surfaced by `npm audit`.

#### 🔒 Security
- **Metro Node Vulnerability Fix:** Addressed known security vulnerabilities in transitive dependencies pulled in by Metro bundler (the React Native / Expo JavaScript bundler). Applied targeted `overrides` in `mobile/package.json` to pin affected packages (`tar`, `send`, `semver`, `brace-expansion`, `postcss`, `protobufjs`, `ws`, `uuid`) to their patched versions. Both backend and mobile projects now report **0 vulnerabilities** on `npm audit`.

</details>

---

<details>
<summary><strong>Previous Release — v1.4.3 (2026-05-30)</strong></summary>

This release addresses dependency security vulnerabilities and fixes a critical Android bundling issue.

#### 🐛 Bug Fixes
- **Android Bundling Fixed:** Resolved a Metro bundler crash caused by a missing `buffer` polyfill dependency. The `services/api.ts` module imported `Buffer` from `'buffer'` (used for base64 PDF export), but the package was never added to `package.json`. Installed the `buffer` package to restore successful Android builds.

#### 🔒 Security
- **Dependency Vulnerability Remediation:** Ran `npm audit fix` across both backend and mobile projects, resolving all known vulnerabilities. Both projects now report **0 vulnerabilities** on audit.

</details>

---

<details>
<summary><strong>Previous Release — v1.4.2 (2026-04-04)</strong></summary>

#### 🐛 Bug Fixes
- **Android Keyboard Overlap Fixed:** Resolved the issue where the on-screen keyboard would cover input fields (Owner, Notes) in the "Add Cloth" modal. Implemented `react-native-keyboard-aware-scroll-view` with `softwareKeyboardLayoutMode: "resize"` for robust keyboard avoidance.
- **Android Navigation Bar Overlap Fixed:** Fixed UI elements being obscured by the system navigation bar. Applied proper safe area insets across all screens to prevent content from rendering behind system UI.

#### ✨ Improvements
- **Edge-to-Edge Display:** Achieved a fully immersive Android UI where the app footer and system navigation bar blend seamlessly, with dynamic icon contrast based on the app's theme.
- **Safe Area Handling:** Added `useSafeAreaInsets` throughout the app to ensure consistent padding and prevent overlap with system bars on all device types.
- **Version Display Cleanup:** Simplified the version label on the Profile screen — removed the BETA tag and release suffix for a cleaner display.
- **Dependency Security Updates:** Addressed npm audit vulnerabilities in backend dependencies (`fast-xml-parser`, `@tootallnate/once`, and others via overrides).

</details>

<details>
<summary><strong>Previous Release — v1.4.1 (2026-02-24)</strong></summary>

- **Move Items Between Bags Fixed:** Users can now seamlessly move clothes from one bag to another.
- **Color Selection Palette:** Improved the color selection interface for better usability.
- **Login Experience:** Resolved issues with login expiration after 60 minutes.
- **Barcode Generation Fixed:** The barcode generation system is now fully functional, allowing for reliable bag tracking and organization.
- **Swagger API Documentation:** Added Swagger UI for real-time API exploration and testing (available at `/api-docs` in dev mode).
- **Cloth Inventory:** The core inventory management system is stable and working as expected.
- **Improved TypeScript Configuration:** Resolved JSX configuration issues for a better development experience.

</details>

## Known Issues

- **Category Classification:** The current category options are broad. We are working on a more discrete and granular classification system to help you organize better.

## Getting Started

To run the project locally:

1.  **Backend:**
    ```bash
    cd backend
    npm install
    npm run dev
    ```

2.  **Mobile:**
    ```bash
    cd mobile
    npm install
    npx expo start -c
    ```

## Feedback

We welcome your feedback! Please report any additional bugs or feature requests to our issue tracker.
