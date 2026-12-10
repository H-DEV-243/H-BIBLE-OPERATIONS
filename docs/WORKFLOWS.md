# Catalogue des workflows — H-BIBLE-OPERATIONS

Ce dépôt est réservé aux opérations ponctuelles et à la maintenance de l'écosystème H BIBLE.

## Séparation des responsabilités

| Dépôt | Responsabilité |
|---|---|
| [H-BIBLE-OPERATIONS](https://github.com/H-DEV-243/H-BIBLE-OPERATIONS) | Maintenance, migrations, inventaires, réparations, contrôles et opérations techniques ponctuelles |
| [H-BIBLE-BUILDER](https://github.com/H-DEV-243/H-BIBLE-BUILDER) | Builds Android/Web, synchronisation Firestore liée aux livraisons, pistes et publications Google Play |

## Opérations à migrer

Les anciens workflows identifiés sur la branche `maj-test` de H-BIBLE-BUILDER doivent être examinés individuellement avant leur transfert. Pour chacun, documenter :
- son objectif et ses entrées ;
- les dépôts/branches qu'il lit et modifie ;
- les secrets nécessaires (noms seulement) ;
- les scripts et dépendances utilisés ;
- ses protections, validations et effets de bord ;
- les tests permettant de vérifier l'équivalence.

Aucun workflow ancien ne doit être supprimé avant que son équivalent ait été transféré, vérifié et accepté.

## État initial

Aucun workflow opérationnel n'a encore été migré dans ce dépôt. Le dépôt est public par décision du propriétaire. Le secret `GH_PRIVATE_TOKEN` doit être configuré dans les secrets Actions avant les opérations qui en ont besoin. Aucun workflow ne doit recevoir ce secret tant que son code et toutes ses actions tierces n'ont pas été examinés.
