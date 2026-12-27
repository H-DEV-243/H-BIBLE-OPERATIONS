# Catalogue des workflows — H-BIBLE-OPERATIONS

Ce dépôt est réservé aux opérations ponctuelles et à la maintenance de l'écosystème H BIBLE.

## Séparation des responsabilités

| Dépôt | Responsabilité |
|---|---|
| [H-BIBLE-OPERATIONS](https://github.com/H-DEV-243/H-BIBLE-OPERATIONS) | Maintenance, migrations, inventaires, réparations, contrôles et opérations techniques ponctuelles |
| [H-BIBLE-BUILDER](https://github.com/H-DEV-243/H-BIBLE-BUILDER) | Builds Android/Web, synchronisation Firestore liée aux livraisons, pistes et publications Google Play |

## Règle de travail (Claude et autres IA)

- Toute **nouvelle** opération ponctuelle (patch de `H_BIBLE`, analyse, diagnostic, nettoyage, branche) s'écrit **ici**, jamais dans `H-BIBLE-BUILDER` : le Builder ne sert qu'aux builds et publications.
- Point de départ : [`docs/modele-operation.yml`](modele-operation.yml) (modèle durci : actions épinglées, jeton limité à deux étapes, logs sans détail du code privé). Copier en `.github/workflows/<nom>.yml`.
- Déclenchement : pousser le workflow et un fichier `<nom>_trigger.txt` sur la branche `maj-test` **de ce dépôt** (la créer depuis `main` si elle n'existe pas).
- Secret nécessaire (nom seulement) : `GH_PRIVATE_TOKEN`, à configurer dans les secrets Actions de ce dépôt.
- Dépôt public : les journaux d'exécution sont lisibles par tous. Afficher des statuts et des compteurs ; mettre le détail dans la branche privée `maj-results` de `H_BIBLE`.
- Chaque opération ajoute son entrée dans le journal du dépôt qu'elle modifie, suivant la convention de ce dépôt (WAT dans `H_BIBLE`, GMT dans celui-ci).

## Workflow d'export biblique

| Workflow | Rôle | Déclenchement |
|---|---|---|
| `export_bible_csv.yml` | Lit `assets/h_bible.db` dans `H-DEV-243/H_BIBLE@main`, exporte exclusivement la table `h_bible` (toutes ses colonnes et lignes) en CSV UTF-8, puis dépose `exports/bible_versets.csv` dans la branche privée `maj-results` de `H_BIBLE`. La base source est ouverte en lecture seule ; aucun contenu biblique n'est affiché dans les logs publics. | Push sur `maj-test` touchant le workflow ou `export_bible_csv_trigger.txt` |

Le secret `GH_PRIVATE_TOKEN` doit permettre la lecture de `H_BIBLE` et l'écriture sur sa branche `maj-results`. Le CSV reste dans le dépôt privé ; il n'est pas publié comme artefact du dépôt public H-BIBLE-OPERATIONS.
 
## Audit Firestore en lecture seule

| Workflow | Rôle | Déclenchement |
|---|---|---|
| `firestore_readonly_audit.yml` | Vérifie le secret `FBASE_AC_SDK`, l'accès au projet Firebase `h-bible` et à la base Firestore `config`. Lit `config/branding`, les 100 notifications les plus récentes de `global_notifications` et jusqu'à 5 000 documents de `users` pour compter les tokens FCM répétés. N'affiche aucune valeur de token, clé privée, titre, corps ou payload de notification. Aucune écriture Firestore. | Push sur `maj-test` touchant le workflow ou `firestore_readonly_audit_trigger.txt` |

Le secret `FBASE_AC_SDK` doit contenir le JSON du compte de service Firebase (ou son encodage Base64), avec une clé privée PEM valide. Le workflow vérifie que le projet ciblé est bien `h-bible`. Les logs du dépôt étant publics, seuls des statuts, versions et compteurs sont affichés. Des contenus de notification identiques sont signalés comme répétitions possibles, pas comme preuve de double envoi. **Premier contrôle exécuté : échec d'authentification**, car la clé privée contenue dans le secret est rejetée comme PEM invalide, même après normalisation des retours à la ligne. Aucune lecture de document Firestore n'a donc abouti et aucune donnée n'a été modifiée.

## Anciens workflows de `maj-test` (Builder)

Des copies de workflows qui existaient sur la branche `maj-test` de H-BIBLE-BUILDER sont présentes dans `.github/workflows/` :
`ajout_inviter`, `decoupage2_fin`, `decoupage3`, `decoupage3_fin`, `icones_h`, `icones_h2`, `icones_h3`, `icones_inventaire`, `moji_repair`, `nettoyage_analyse`, `nettoyage_final`, `nettoyage_material_ui`, `notes_actions`, `notes_pericopes`, `plan_decoupage3`, `web_bible_bin`.

- Ce sont des copies **telles quelles**, non durcies (au moins `ajout_inviter.yml`, relu : actions non épinglées, jeton laissé dans le checkout, diagnostics affichés dans les logs). Elles ont déjà rempli leur rôle sur `H_BIBLE`.
- Ne pas les exécuter avec le jeton avant examen individuel.
- Les originaux restent sur `maj-test` du Builder : rien n'est supprimé avant accord de Hans et vérification d'un équivalent.
- Création de la branche `maj-test` ici : requise pour déclencher une opération (elle n'existe pas forcément).

Pour chaque workflow à conserver, documenter : objectif et entrées, dépôts/branches lus et modifiés, secrets (noms seulement), scripts et dépendances, protections et effets de bord, et le test d'équivalence.

## État

Le dépôt est public par décision du propriétaire. Le secret `GH_PRIVATE_TOKEN` doit être configuré dans les secrets Actions avant toute opération qui en a besoin. Aucun workflow ne doit recevoir ce secret tant que son code et toutes ses actions tierces n'ont pas été examinés.
