# h.wanderpad — configured beta
A little planning, a world of wandering.

Firebase web configuration is prefilled from your screenshot. No API key editing is needed. This is a beta, not a security-validated production release. Keep private data out until rules are validated. The original Palawan source was unavailable: five stays, six blank days and one poll are included; original tasks and itinerary are missing. Starter content is public source code.

## Deploy the sign-in preview
1. Extract the ZIP. In your h-wanderpad GitHub repository choose Add file > Upload files. Upload the extracted files (not the ZIP), commit to main. Pages is already set to main / root.
2. Open https://sparkkyyyy44.github.io/h-wanderpad/ after Pages deploys. Try Continue with Google. With current deny-all rules, the database will reject profile writes; this is expected. Do not use real travel data yet.
3. The included firestore.rules are a candidate, not emulator-tested. Before publishing, compile and test in Firebase Emulator Suite. Test owner create, member query, valid and invalid join, outsider denial, reset, removal, vote ownership, chat ownership and deleted trip denial. The build environment has no emulator and cannot download one.
4. Only after validation, paste rules into Firestore > Rules and Publish. Test with two Google accounts. If dashboard needs an index, follow the Firebase error link. Safari redirect may fail with cross-origin storage restrictions; popup is preferred.
5. iPhone Safari > Share > Add to Home Screen. Android Chrome > menu > Add to Home screen. No offline support.

Updates: replace static files, not Firestore data. Deletion is soft deletion, not physical erasure. Poll options fixed after creation. Group edits do not migrate old items. JavaScript syntax and archive integrity checked; live authentication, browser layout and rules execution not verified.
