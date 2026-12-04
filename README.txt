ASCENSION X — V1.0
Independent alternative to Saiyan Ascension V20.2.

DEPLOY AS A SEPARATE APP
1. Export a backup in the original Saiyan Ascension app if you want to copy your history.
2. Create a NEW GitHub repository, suggested name: ascension-x. Do not upload these files into your existing saiyan-ascension repository.
3. Extract this ZIP. Upload the contents (index.html, manifest.json, scripts, artwork, etc.) directly to the new repository root.
4. In the new repository, Settings > Pages, choose Deploy from a branch, main, / (root), then Save.
5. Wait for the Pages deployment to succeed in Actions. Open the Pages URL provided in Settings > Pages and use your browser's Install app / Add to home screen option.
6. Use the existing backup/restore controls under Progress to import a copy of your old fitness history, if desired. Progress photos and custom audio are separately stored on the device; they are not automatically migrated. A fitness backup can include existing theme data and settings, which may alter the default look of the new app.

CHANGES
- New name, distinct app icon, dedicated cache, local storage and IndexedDB namespaces.
- Full-width power card using original emblem, selective angular gold/blue frames, slimmer bottom navigation, six macro tiles, compact shortcuts and expandable supplementary information.
- Meal plan, shopping list and pantry tabs with original underlying meal and pantry logic.
- Existing V20.2 workout/nutrition/progress features, artwork, preview and theme tools carried over.
- Fixed inherited scope error in lifetime achievement/personal record tracking.
- AI photo recognition remains disconnected.

VERIFICATION
JavaScript syntax checks and ZIP integrity checks; Chromium DOM tests at mobile width using inlined assets/scripts and a local-storage test shim. Tested five main views, six macro cards, power card, grocery plan creation, ingredients, adding pantry stock, theme editor/live preview navigation, and separate storage key. Real Android multi-touch, offline service worker, camera/barcode networking, gallery persistence, backup import, and actual GitHub deployment are not verified in this environment. Browser navigation to a locally hosted URL is blocked in the test environment.
