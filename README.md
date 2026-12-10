# H-BIBLE-OPERATIONS

Dépôt dédié aux opérations ponctuelles et aux workflows de maintenance de l'écosystème H BIBLE.

Le dépôt de compilation et de publication reste séparé : [H-BIBLE-BUILDER](https://github.com/H-DEV-243/H-BIBLE-BUILDER).

## Périmètre

Ce dépôt accueillera les opérations qui ne relèvent pas de la compilation ou de la publication :
- maintenance et nettoyage du dépôt H_BIBLE ;
- découpage et réorganisation ciblée du code ;
- inventaires et gestion des icônes ;
- réparations et vérifications de données ;
- contrôles des renvois bibliques ;
- migrations et synchronisations ponctuelles ;
- autres opérations techniques validées.

Les workflows permanents de build Android, Web, Firestore et Play Store restent dans **H-BIBLE-BUILDER**.

## Accès aux dépôts

Les workflows utiliseront le secret GitHub Actions `GH_PRIVATE_TOKEN` pour accéder aux dépôts privés autorisés, notamment [H_BIBLE](https://github.com/H-DEV-243/H_BIBLE). Le secret doit être créé dans **Settings → Secrets and variables → Actions** ; sa valeur ne doit jamais être commitée, affichée ou journalisée.

Les permissions seront minimales et définies au niveau de chaque workflow/job. Les opérations qui modifient des branches devront vérifier explicitement le dépôt, la branche cible et les changements avant tout push.

## État de sécurité — avant installation des workflows

> **Action requise : rendre ce dépôt privé avant d'y transférer des workflows ou scripts opérationnels.** À la vérification initiale, GitHub indiquait que le dépôt était public. Comme ce dépôt est destiné à contenir des automatisations utilisant un jeton d'accès à des dépôts privés, ne pas y ajouter de code opérationnel tant que sa visibilité n'est pas passée à **Private**.

Aucun secret n'est présent dans ce dépôt.

## Documentation

- [Consignes pour les agents IA](AGENTS.md)
- [Catalogue des opérations et workflows](docs/WORKFLOWS.md)
- [Journal des modifications](docs/ai/AI_CHANGELOG.md)

---
© 2026 H. Tous droits réservés.
