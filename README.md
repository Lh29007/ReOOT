# ReOOT — lanceur Android pour Ship of Harkinian

Lanceur en paysage placé avant `SDLActivity` / `MainActivity` :

- **Jouer** : actif seulement si `oot.o2r` (ou `oot.otr`) est présent dans le dossier SOH.
- **Importer une ROM** : accepte `.z64`, `.n64`, `.v64`. Le format est détecté par l'en-tête, la ROM est convertie en z64 et copiée en `OOT.z64`, puis le jeu l'extrait.
- **Paramètres graphiques** : FPS, résolution verticale, 16:9, API graphique, écrits dans `shipofharkinian.json`.
- **Contrôles tactiles** : activation et opacité, lues par `MainActivity`.

## Intégration

1. Copier `app/src/main/java/com/dishii/soh/LauncherActivity.java` dans le projet.
2. Dans `AndroidManifest.xml`, retirer le filtre `MAIN`/`LAUNCHER` de `MainActivity` et ajouter le bloc de `AndroidManifest-snippet.xml`.
3. Dans `MainActivity`, lire `LauncherActivity.EXTRA_ROM_PATH` au démarrage et appeler `nativeHandleSelectedFile(path)` une fois le setup terminé (voir la branche `feature/android-launcher-armv7` de Shipwright-Ports).
4. Dans `applyTouchControlsVisibility()`, appliquer `overlayView.setAlpha(prefs.getInt("touchControlsOpacity", 100) / 100f)`.

## À valider

- Identifiants `Window.Backend.Id` (OpenGL / Vulkan) : à vérifier dans libultraship.
- Format JSON de `shipofharkinian.json` : clés `CVars` et `Window.Backend.Id` imbriquées.
- Le lanceur ne doit écrire la configuration que lorsque le jeu ne tourne pas.
