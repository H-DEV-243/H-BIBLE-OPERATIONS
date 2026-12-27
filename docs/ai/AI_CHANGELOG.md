# Journal des agents IA — H-BIBLE-OPERATIONS

Une entrée par tâche, la plus récente en haut. Utiliser exclusivement GMT (UTC+0), au format `YYYY-MM-DD HH:mm GMT`. Ne jamais inventer une heure.

<!-- NOUVELLES ENTRÉES CI-DESSOUS -->

### 2026-12-27 22:48 GMT — GPT-6 — diagnostic Firebase
- **Demande de Hans** : créer dans H-BIBLE-OPERATIONS un workflow utilisant le secret `FBASE_AC_SDK` pour vérifier Firestore, sans modifier les données.
- **Fait** : ajout de `.github/workflows/firestore_readonly_audit.yml` et de `firestore_readonly_audit_trigger.txt` sur `maj-test`. Le contrôle cible le projet Firebase `h-bible`, la base Firestore `config`, le document `config/branding`, les 100 dernières notifications et jusqu'à 5 000 documents utilisateurs pour compter les tokens FCM répétés. Il ne journalise ni clé, ni token, ni contenu des notifications.
- **Vérifié** : le secret est transmis à GitHub Actions et son JSON est lisible ; le `project_id` correspond à `h-bible`. Deux exécutions ont échoué à l'initialisation Firebase avec une clé privée PEM invalide. La normalisation des retours à la ligne échappés n'a pas corrigé le problème. L'authentification n'ayant pas abouti, aucune lecture de document Firestore n'a été effectuée. Aucune écriture n'a été exécutée.
- **Fichiers** : `.github/workflows/firestore_readonly_audit.yml`, `firestore_readonly_audit_trigger.txt`, `docs/WORKFLOWS.md`, `docs/ai/AI_CHANGELOG.md`.
- **Suite nécessaire** : remplacer la valeur de `FBASE_AC_SDK` par un nouveau fichier JSON de compte de service Firebase valide, téléchargé depuis Google Cloud pour le projet `h-bible`. Ne pas coller la clé dans une conversation ni dans le dépôt. Puis relancer le workflow depuis la branche `maj-test`.

### 2026-12-22 13:53 GMT — ChatGPT (GPT-6) — build
- **Demande de Hans** : créer un workflow qui convertit en CSV la table des versets de la base biblique, sans exporter les autres tables.
- **Fait** : ajout de `.github/workflows/export_bible_csv.yml` et de son déclencheur. Le workflow récupère uniquement `assets/h_bible.db` depuis `H-DEV-243/H_BIBLE@main`, ouvre SQLite en lecture seule, vérifie la présence de la table `h_bible`, puis exporte toutes ses colonnes et lignes en `bible_versets.csv` UTF-8 avec BOM. Le CSV est poussé dans `H_BIBLE`, branche privée `maj-results`, chemin `exports/bible_versets.csv`. Le catalogue des workflows est mis à jour.
- **Pourquoi** : fournir le texte biblique brut pour une classification ultérieure par une autre IA, sans modifier la base source ni le code de l'application et sans exposer le contenu dans les logs du dépôt public.
- **Fichiers** : `.github/workflows/export_bible_csv.yml`, `export_bible_csv_trigger.txt`, `docs/WORKFLOWS.md`, `docs/ai/AI_CHANGELOG.md`.
- **Vérifié** : deux exécutions GitHub Actions : la première a validé l'export mais échoué à l'enregistrement ; après correction, la seconde est entièrement réussie. Résultat confirmé dans les logs : 31 170 lignes, 7 colonnes, 5 157 603 octets. Le fichier existe dans la branche privée `H_BIBLE/maj-results/exports/bible_versets.csv` (blob SHA `78b1fda93dfd876b5addbe9323f7622c6c6d8f85`). Aucun build ni publication exécuté.
- **À savoir / suite** : le secret `GH_PRIVATE_TOKEN` doit être présent dans les secrets Actions de H-BIBLE-OPERATIONS, avec lecture de `H_BIBLE` et écriture sur `maj-results`. Le CSV sera disponible dans `H-DEV-243/H_BIBLE/maj-results/exports/bible_versets.csv` après un run réussi. Aucun build ni publication Play Store n'est déclenché.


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
