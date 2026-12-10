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

## Dépôt public et protection du token

Ce dépôt est volontairement **public** afin d'utiliser les runners GitHub Actions publics selon les conditions de GitHub. Le secret `GH_PRIVATE_TOKEN` doit être enregistré dans **Settings → Secrets and variables → Actions**. Sa valeur ne doit jamais être committée, affichée ni journalisée.

Le fait qu'un secret soit masqué dans les logs ne protège pas contre un workflow malveillant qui l'utilise ou l'exfiltre. Chaque workflow doit donc être relu, limité aux opérations nécessaires et ne transmettre le token qu'aux étapes qui en ont besoin. Ne jamais exécuter du code externe/non fiable avec ce secret.

## Documentation

- [Consignes pour les agents IA](AGENTS.md)
- [Catalogue des opérations et workflows](docs/WORKFLOWS.md)
- [Journal des modifications](docs/ai/AI_CHANGELOG.md)

---
© 2026 H. Tous droits réservés.
