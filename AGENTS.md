# AGENTS.md — H-BIBLE-OPERATIONS

Lis ces consignes avant toute intervention. Langue de travail : français.

## Rôle du dépôt
Ce dépôt contient exclusivement les workflows et scripts d'opérations ponctuelles/maintenance de l'écosystème H BIBLE. Les builds et publications Android, Web, Firestore et Play Store restent dans [H-BIBLE-BUILDER](https://github.com/H-DEV-243/H-BIBLE-BUILDER).

## Avant toute modification
1. Lire les cinq dernières entrées de `docs/ai/AI_CHANGELOG.md`.
2. Lire `docs/WORKFLOWS.md`.
3. Examiner le workflow, le script et les dépendances directement concernés.
4. Vérifier l'état réel des branches et du dépôt cible avant d'agir.

## Sécurité
- Ce dépôt est volontairement **public**. Avant d'ajouter un workflow, évaluer les risques de visibilité du code et appliquer les garde-fous ci-dessous.
- Utiliser le secret Actions `GH_PRIVATE_TOKEN` pour accéder aux dépôts privés autorisés. Ne jamais afficher, commiter ou journaliser sa valeur. Le masquage GitHub ne bloque pas l'exfiltration par du code malveillant.
- Permissions minimales par workflow/job ; ne pas utiliser `permissions: write-all`.
- Ne transmettre `GH_PRIVATE_TOKEN` qu'aux étapes qui en ont besoin ; ne pas l'exposer à des actions tierces non vérifiées.
- Ne pas exécuter de code de PR externe, de fork ou de source non fiable dans un job qui reçoit `GH_PRIVATE_TOKEN`.
- Épingler les actions tierces à un SHA complet vérifié et examiner les mises à jour.
- Vérifier les branches cibles et les changements avant tout push.
- Ne jamais modifier les workflows de build/publication de H-BIBLE-BUILDER depuis ce dépôt.
- Ne jamais déclencher une publication Play Store en production sans autorisation explicite de Hans.
- Ne jamais affaiblir les règles de sécurité, protections de branches ou règles métier de H_BIBLE.

## Changements et tests
- Préférer les modifications ciblées.
- Conserver les comportements existants lors du transfert des anciennes opérations.
- Valider YAML, Python et les scripts concernés ; distinguer les contrôles réellement exécutés de ceux non exécutés.
- Après chaque modification, ajouter une entrée en tête de `docs/ai/AI_CHANGELOG.md` avec date/heure GMT réelles. Si l'heure n'est pas vérifiable, l'indiquer explicitement.
- Mettre à jour `docs/WORKFLOWS.md` lorsque le rôle ou le catalogue d'un workflow change.

## Règle de séparation
Un workflow d'opérations ne doit pas compiler ni publier l'application. Un workflow de build ne doit pas accueillir les tâches ponctuelles de maintenance.
