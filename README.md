# Fluo

Fluo fait lire plus vite et apprendre du vocabulaire. Le mot du moment s'affiche au milieu de l'écran, en grand, au rythme d'une musique réglée sur la vitesse de lecture. Des jeux courts et des questions de mémoire vérifient ensuite ce qui a été compris.

L'application et les traductions existent en huit langues : français, anglais, allemand, espagnol, russe, arabe, chinois et japonais.

| Accueil | Lecture | Vocabulaire | Bibliothèque | Dictionnaire |
|---|---|---|---|
|---|---|---|---|---|

## Lancer Fluo

Toute l'application tient dans `index.html` : pas d'installation, pas de compilation, aucune dépendance. Ouvre ce fichier dans un navigateur récent.

Pour l'ouvrir depuis une adresse locale :

```sh
python3 -m http.server 8000
# puis http://localhost:8000
```

## Ce que fait Fluo

**Lire**
- Trois affichages : Vague (un mot à la fois), Page (un surligneur avance) et Écho (écouter puis redire).
- Livres et textes importés : PDF, EPUB, FB2, DOCX, ODT, HTML, Markdown, TXT et JSON.
- Pages à feuilleter, sommaire, reprise à l'endroit où l'on s'est arrêté.
- Lecture seule, ou avec les jeux Ombre, Avion et Saute-lune.
- Mesure de la vitesse utile : la vitesse multipliée par la part de réponses justes.

**Apprendre**
- 300 sens fournis dans les huit langues, avec phrases d'exemple.
- Dictionnaire sur l'accueil : recherche dans les huit langues, fiche de chaque mot, mot du jour.
- Objectif du jour et calendrier des jours d'activité.
- Rappels espacés, de 1 à 60 jours.
- Dictionnaires à compléter avec une IA ou un fichier. Le plan prévoit 10 000 sens.

**Personnaliser**
- Héros en 3D à habiller, mode nuit, vitesse, taille du texte, son et aides visuelles.

## Dans Claude ou dans un navigateur

| | Navigateur seul | Page ouverte dans Claude |
|---|---|---|
| Lecture, jeux, import, vocabulaire | oui | oui |
| Sauvegarde | sur l'appareil | sur l'appareil et dans le compte Claude |
| Voix | celle de l'appareil, si elle existe | celle de Claude si elle est disponible, sinon celle de l'appareil |
| Préparer un texte avec une IA | consigne à copier dans une IA | aussi directement avec Claude |

Hors de Claude, effacer les données du navigateur efface les livres et les progrès.

## Documentation

- [Guide d'utilisation](docs/GUIDE.md) : lire, apprendre, régler, raccourcis clavier
- [Formats](docs/FORMATS.md) : fichiers acceptés, format des textes, format des dictionnaires
- [Architecture](docs/ARCHITECTURE.md) : modules, données enregistrées, comment modifier le code
