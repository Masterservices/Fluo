# Architecture

Fluo est une page unique, `index.html`, en JavaScript, HTML et CSS, sans bibliothèque externe ni étape de compilation. Les noms et les commentaires du code sont en français.

## Plan du fichier

Chaque module commence par un commentaire `/* ===== NOM =====`. Chercher ce texte est le moyen le plus rapide de s'y rendre.

| Module | Rôle |
|---|---|
| CSS et HTML | Apparence de cahier, écrans (`<section>`) et feuilles (`<dialog>`) |
| `NOYAU` (`Sinus`) | Fonctions mathématiques, images, registre de modules, Web Workers |
| `PERSEO` | Héros en 3D : forme, vêtements, animation et rendu WebGL |
| `CARNET` | État sauvegardé, avec annulation et synchronisation |
| `KIT` | Icônes, copie, enregistrement de fichiers |
| `SON` | Effets sonores |
| Données | `DONNEES` (dessins des jeux), `TEXTES`, `DICO`, `TRADUCTIONS` |
| `TEXTE` | Découpage, mots clés, questions, pages, rythme, format des textes |
| `ENTRÉE` | Lecture des fichiers, dont les archives ZIP et les PDF |
| `FORMES` | Formes conjuguées, accordées ou déclinées |
| `DICO` | Dictionnaire à huit langues, import et consignes pour une IA |
| `RÉVISE` | Répétition espacée et choix des questions |
| `LANGUES` | Traduction de l'interface et pluriels |
| `JEUX` | Avion, Ombre et Saute-lune, dessinés sur un canvas |
| `MUSIQUE` | Musique calée sur les mots |
| `LECTURE` | Défilement : vague, guide, écho et libre |
| `APPLICATION, 1` à `6` | Réglages et voix ; bibliothèque ; accueil et séance ; vocabulaire ; fiche et recherche du dictionnaire ; ajout, progrès et démarrage |

`Perseo`, `Carnet`, `Kit` et `Son` sont enregistrés par `Sinus.module`. Les modules suivants sont des constantes dans un même bloc : leur ordre dans le fichier compte.

## Une séance de lecture

```text
Entree.lis ou Texte.lis → Etagere.garde → commence → passage → lire → (jeu) → question → bilan
```

1. `Entree.lis` transforme un fichier en texte découpé en passages.
2. `Etagere` range le livre.
3. `passage` complète les mots clés et les questions avec `Texte.prepare`.
4. `Lecture.ouvre` fait défiler les mots. `Texte.rythme` donne leur durée et `Musique` suit la même horloge.
5. `evenement` choisit un jeu, `question` vérifie la mémoire, `bilan` enregistre la mesure.

L'objet `Q` contient la séance en cours. `montre(nom)` change d'écran.

## Données enregistrées

### Sur l'appareil

| Où | Clé | Contenu |
|---|---|---|
| `localStorage` | `carnet:fluo` | Réglages, héros, progression, mesures, liste des livres |
| IndexedDB `fluo`, réserve `o` | `texte:<id>` | Un livre |
| | `dico` | Mots ajoutés, par lot |
| | `mots-<langue>` | Mémoire des mots d'une langue |

Si IndexedDB échoue, Fluo écrit dans `localStorage` avec le préfixe `fluo-`.

### Dans le compte Claude

Les fiches sont sous `data/users/<identifiant>/` : `carnet-fluo`, `fluo-<id>-<n>` (livre en morceaux de 60 000 caractères), `fluo-dico`, `fluo-dico-<lot>` et `fluo-mots-<langue>`.

Règles de synchronisation :
- carnet et lots du dictionnaire : la version la plus récente l'emporte en entier ;
- mémoire des mots : fusion mot par mot, la dernière séance l'emporte.

## Fonctions de Claude

Fluo les demande avec `claude.use(nom)` et continue sans elles si elles manquent.

| Capacité | Usage |
|---|---|
| `db`, `user` | Synchronisation avec le compte |
| `sample` | Écrire ou préparer des textes |
| `tts` | Voix |
| `downloads` | Enregistrer un fichier |

L'artifact déclare aussi `ui`. Pour publier `index.html` dans un nouvel artifact, il faut déclarer ces capacités.

## Confidentialité

Le code ne contient aucune adresse de serveur externe, et les fichiers sont analysés dans le navigateur. Du contenu quitte l'appareil dans ces cas :
- dans Claude, les données sont synchronisées avec le compte ;
- l'aide de Claude envoie la demande ou les passages à préparer ;
- la voix reçoit le texte à lire. Selon l'appareil, la voix du navigateur peut utiliser un service en ligne.

## Modifier le code

- **Un texte de l'interface** : le texte français sert de clé. Le modifier dans l'interface et dans la première colonne de `TRADUCTIONS`, puis corriger les sept autres. Sans traduction, le français s'affiche.
- **Un texte fourni** : l'ajouter à la fin de `TEXTES`. L'identifiant (`f1`, `f2`…) vient de la position, donc changer l'ordre mélangerait la progression.
- **Le dictionnaire fourni** : ajouter les lots dans `DICO`, au [format des lots](FORMATS.md#dictionnaire-en-huit-langues).
- **Un réglage** : ajouter sa valeur à `REGLAGES`, puis son contrôle dans `reglages()`.
- **Un jeu** : l'écrire dans `JEUX`, puis préparer ses données dans `prepareJeu` et `jeuMots`.

### Vérifier

Il n'y a pas de tests automatiques dans le dépôt. Après une modification, ouvrir la page avec la console du navigateur et essayer au moins : une séance avec jeux, l'import d'un fichier, une série de mots, le mode nuit, l'arabe (de droite à gauche) et un rechargement de la page.
