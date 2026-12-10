# Journal des agents IA — H-BIBLE-OPERATIONS

Une entrée par tâche, la plus récente en haut. Utiliser exclusivement GMT (UTC+0), au format `YYYY-MM-DD HH:mm GMT`. Ne jamais inventer une heure.

<!-- NOUVELLES ENTRÉES CI-DESSOUS -->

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
