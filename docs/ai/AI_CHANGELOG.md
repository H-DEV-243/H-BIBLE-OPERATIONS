# Journal des agents IA — H-BIBLE-OPERATIONS

Une entrée par tâche, la plus récente en haut. Utiliser exclusivement GMT (UTC+0), au format `YYYY-MM-DD HH:mm GMT`. Ne jamais inventer une heure.

<!-- NOUVELLES ENTRÉES CI-DESSOUS -->

### 2026-12-13 17:40 GMT — Claude (claude.ai · Sonnet 5.5) — chore
- **Demande de Hans** : retirer de la liste Actions de H-BIBLE-BUILDER les anciens workflows d'opérations (ceux de la branche `maj-test`), qui l'empêchaient de retrouver ses six workflows de build.
- **Fait** : opération unique `menage_actions.yml`, lancée depuis une branche temporaire `menage-actions` **du Builder** (le jeton de ce dépôt ne couvre que H_BIBLE : seul le `GITHUB_TOKEN` du Builder peut supprimer ses propres exécutions). Elle supprime les exécutions des workflows dont le fichier n'existe pas sur `main` ; les workflows de build (liste lue sur `main`, arrêt si vide) sont protégés. La branche temporaire s'est supprimée à la fin.
- **Pourquoi** : un workflow reste listé tant qu'il a des exécutions, même si son fichier n'est que sur une branche.
- **Fichiers** : aucun dans ce dépôt ; dans le Builder : branche temporaire `menage-actions` (supprimée), `docs/ai/AI_CHANGELOG.md`.
- **Vérifié** : la liste des workflows du Builder (API publique) ne montre plus que les 6 workflows de build et `menage_actions` ; la branche `menage-actions` n'existe plus. Heure lue sur l'horloge du conteneur (l'outil d'heure de l'appareil n'a pas répondu).
- **À savoir / suite** : l'entrée « Ménage » garde sa propre exécution : à supprimer à la main (menu ⋮ de l'exécution). Les fichiers des anciens workflows restent sur `maj-test` du Builder ; leur suppression est à décider par Hans.

### 2026-12-13 17:26 GMT — Claude (claude.ai · Sonnet 5.5) — feat
- **Demande de Hans** : Défis : image de partage dans le thème de l'app, fond personnalisable (galerie ou fonds du partage de versets), couleurs et titres uniformes.
- **Fait** : première opération réellement exécutée depuis ce dépôt (branche `maj-test`, `.github/workflows/defis_partage_theme.yml`, dérivée du modèle durci). Elle a patché `H_BIBLE`, comparé `flutter analyze` à `main` (0 → 0), compilé le Web, puis poussé le commit `528c6d4` sur `main`. Le détail des modifications est dans le journal de `H_BIBLE`.
- **Pourquoi** : voir ci-dessus ; la consigne est de faire les opérations ici et non dans le Builder.
- **Fichiers** : dans ce dépôt, uniquement le workflow et son fichier de déclenchement sur la branche `maj-test` ; `docs/ai/AI_CHANGELOG.md`.
- **Vérifié** : résultat lu dans `maj-results` de `H_BIBLE` (`bon=1`, `push_main=ok`) et commit confirmé sur `main`. Deux premiers essais échoués : secret `GH_PRIVATE_TOKEN` absent de ce dépôt, puis écran « Mes réponses » oublié (erreur `ScreenshotController` arrêtée par le contrôle avant tout envoi). Le jeton est maintenant configuré (jeton distinct, limité à `H_BIBLE`).
- **À savoir / suite** : le modèle durci est validé par cette première exécution réussie. Les actions `actions/checkout` et `subosito/flutter-action` ont fonctionné avec leurs SHA épinglés.

### 2026-12-11 12:41 GMT — Claude (claude.ai · Sonnet 5.5) — docs
- **Demande de Hans** : faire désormais les workflows d'opérations ponctuelles dans H-BIBLE-OPERATIONS et plus dans H-BIBLE-BUILDER, pour ne pas encombrer les dépôts de build.
- **Fait** : ajout de `docs/modele-operation.yml` (modèle durci : actions `actions/checkout` et `subosito/flutter-action` épinglées à un SHA, `persist-credentials: false`, jeton limité aux étapes de checkout et de push, analyse et compilation sans jeton, logs publics limités à des statuts et compteurs, détail dans la branche privée `maj-results` de `H_BIBLE`) ; mise à jour de `docs/WORKFLOWS.md` : règle de travail, état des 16 workflows déjà présents (copies non durcies).
- **Pourquoi** : dépôt public et consignes de `AGENTS.md` ; les copies existantes passent le jeton à des actions non épinglées et affichent des diagnostics dans des logs publics.
- **Fichiers** : `docs/modele-operation.yml`, `docs/WORKFLOWS.md`, `docs/ai/AI_CHANGELOG.md`.
- **Vérifié** : SHA obtenus en résolvant les tags via GitHub : `actions/checkout` v4 → `11d5960a326750d5838078e36cf38b85af677262`, `subosito/flutter-action` v2 → `1a449444c387b1966244ae4d4f8c696479add0b2` (le code de ces actions n'a pas été relu). Le modèle n'a **pas** été exécuté ; il sera validé à sa première utilisation.
- **À savoir / suite** : Hans doit confirmer que le secret `GH_PRIVATE_TOKEN` existe dans ce dépôt (je ne peux ni le voir ni le créer) et que la branche `maj-test` y est créée. La dernière opération lancée depuis le Builder est `uniformite_titres` (2026-12-10) ; les anciens workflows de `maj-test` du Builder sont intacts.

### 2026-12-10 — GPT-6 — docs et sécurité (heure GMT non vérifiée)
- **Demande de Hans** : documenter correctement H-BIBLE-OPERATIONS et conserver le dépôt public.
- **Fait** : correction des consignes contradictoires qui exigeaient auparavant un dépôt privé ; ajout de garde-fous sur l'usage de `GH_PRIVATE_TOKEN`, les runners publics, l'exposition aux actions tierces et le code non fiable.
- **Fichiers** : `README.md`, `AGENTS.md`, `docs/WORKFLOWS.md`, `docs/ai/AI_CHANGELOG.md`.
- **Vérifié** : dépôt et fichiers existants relus ; aucun workflow opérationnel ni secret ajouté.
- **À savoir / suite** : le masquage du secret dans les logs ne bloque pas son exfiltration par du code autorisé à le lire. Chaque workflow doit limiter l'exposition du token.


### 2026-12-10 ⚠ heure non vérifiée GMT — GPT-6 — docs
- **Demande de Hans** : séparer les workflows d'opérations des workflows de compilation et de publication.
- **Fait** : initialisation de la documentation du dépôt H-BIBLE-OPERATIONS ; aucun workflow opérationnel transféré.
- **Pourquoi** : conserver H-BIBLE-BUILDER exclusivement dédié aux builds et publications.
- **Fichiers** : `README.md`, `AGENTS.md`, `docs/WORKFLOWS.md`, `docs/ai/AI_CHANGELOG.md`.
- **Vérifié** : dépôt créé et README initial remplacé ; visibilité GitHub constatée comme publique.
- **À savoir / suite** : passer le dépôt en privé avant d'y ajouter des workflows/scripts opérationnels et configurer le secret `GH_PRIVATE_TOKEN` dans Actions. Aucun secret n'a été ajouté.
