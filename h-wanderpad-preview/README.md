# h.wanderpad — development preview
A little planning, a world of wandering.

This is a development preview, not a security-validated production release. Do not publish the included draft rules to a database containing private data until they pass emulator tests. Original Palawan source was unavailable; the starter includes five known stays, six blank day entries and one poll, not the original tasks or full itinerary. Because GitHub is public, starter content in seed.js is public too: remove personal details before uploading.

## Setup
1. Firebase project settings > General > Your apps > SDK setup and configuration. Copy the web apiKey into firebase-config.js replacing PASTE_YOUR_WEB_API_KEY. Never add service account keys.
2. Google sign-in, Firestore production mode, and GitHub authorized domain are already configured in your screenshots. Keep existing deny-all rules until draft rules are validated.
3. For a visual preview, upload extracted files to repository root using Add file > Upload files > Commit changes. Pages is already set to main / root. With placeholder key the landing screen shows setup required. No real data is accessible with deny-all rules.
4. Before enabling data access, use Firebase Emulator Suite to compile rules and test owner, invited user, outsider, removed user, invalid invite, invite reset, cross-user votes and chat deletes, and deleted trip access. Draft rules are not emulator-tested. A composite index may be requested for the dashboard query; follow Firebase error link if so.
5. After validation only, publish matching rules in Firestore > Rules and test with two separate Google accounts. Verify sign-in, create trip, invite, edit, vote, chat, remove, deny access. Safari redirect may fail with cross-origin storage restrictions on GitHub Pages; popup is preferred. No offline support or service worker.
6. iPhone Safari > Share > Add to Home Screen. Android Chrome > menu > Add to Home screen (installation availability varies).

Updates: replace static files in GitHub; do not delete Firestore data. Trip deletion is soft deletion (hidden and blocked, not physical erasure). Invite title can become stale after rename. Poll options are fixed in UI after creation. Group edits do not migrate old items. No exact original itinerary or tasks were recovered. Syntax checked only; live auth, browser layout and rules have not been verified.
