# Guide d'utilisation

## Lire

1. Sur l'accueil, choisis **Lire**.
2. Touche la couverture pour voir le livre en cours, ou **Bibliothèque** pour en choisir un autre.
3. Choisis **Avec jeux** ou **Lecture seule**, puis touche **Lire**.
4. Garde les yeux au milieu. Avec jeux, touche l'écran quand un mot est surligné pour l'attraper.

En lecture seule, le texte défile sans jeu ni question. Toucher l'écran met en pause.

### Les affichages

| Affichage | Ce qui se passe |
|---|---|
| Vague | Le mot du moment est au milieu, en grand. Ses voisins sont plus petits. |
| Page | La page reste affichée et un surligneur avance. |
| Écho | Une voix dit la phrase, puis tu la redis. Sans voix disponible, tu lis la phrase puis tu la redis. |

En pause, on peut changer l'affichage, le son et la façon de lire. Toucher un mot repart de cet endroit. Dans un livre en langue étrangère, cela montre d'abord sa traduction si le mot est dans le dictionnaire.

### Une séance avec jeux

Par défaut, une séance compte trois passages. Pour chacun :

1. le passage défile ;
2. un mot, une phrase ou les mots clés entrent en jeu ;
3. une question vérifie la mémoire.

| Jeu | But |
|---|---|
| Ombre | Lire le sens, retrouver le mot lettre par lettre, puis le caler sur son ombre avec les bulles. |
| Avion | Récolter les mots qui manquent dans la phrase, dans l'ordre. |
| Saute-lune | Sauter vers la lune qui porte le mot correspondant au sens. |

Le bilan affiche la **vitesse utile** : la vitesse multipliée par la part de réponses justes. En Vague ou en Page, sans la voix, Fluo ajuste ensuite la vitesse selon les réponses.

### Feuilleter

- Glisse la page ou utilise les flèches. Rester appuyé fait défiler de plus en plus vite.
- **Survol** tourne les pages seul : 10, 20, 40 puis 80 pages par minute.
- Touche un mot, puis **Lire à partir du mot**, pour commencer à cet endroit.

### Ajouter un livre ou un texte

- **Ouvrir un PDF** (accueil) ou **Ouvrir un livre** (bibliothèque) accepte tous les [formats de texte](FORMATS.md#fichiers-acceptés). On peut aussi déposer un fichier sur la page.
- **Coller un texte** convient à un article ou à un cours.
- **Avec une IA** écrit un programme sur un sujet, ou ajoute mots clés et questions à ton texte.

Sans IA, Fluo choisit lui-même les mots clés et fabrique les questions :

| Question | Quand elle apparaît |
|---|---|
| Quel mot va avec cette définition ? | Le passage contient une phrase comme « Un volcan est une… » (français, anglais, allemand, espagnol) |
| Quel nombre manque ? | Le passage contient une année ou un nombre |
| Quel mot manque ? | Un mot clé peut être caché dans sa phrase |
| Quelle phrase as-tu lue ? | D'autres passages fournissent des phrases pièges |
| Qu'est-ce qui vient en premier ? | Le passage compte au moins quatre phrases |

Fluo les essaie dans cet ordre. Il repère des formes et des mots, il ne comprend pas le texte.

## Apprendre des mots

1. Sur l'accueil, choisis **Apprendre**, puis la langue à apprendre et ta langue.
2. Touche **Commencer**. Les mots nouveaux défilent : touche l'écran si tu connais déjà le mot.
3. Un jeu utilise les mots de la série, sauf avec **Sans jeu**.
4. Les questions font reconnaître le mot, le retrouver, compléter une phrase, puis l'écrire. Une question d'écoute s'ajoute si une voix existe.

Un mot est appris au niveau 4. Les rappels s'éloignent ensuite : 1, 3, 7, 21, puis 60 jours. Une erreur sur un mot appris le fait redescendre au niveau 2.

**Thèmes** limite la série à un lot ou à un niveau. **Mes mots** permet de chercher un mot, de le marquer comme connu ou de le recommencer.

## Consulter le dictionnaire

Sur l'accueil, choisis **Dictionnaire** :

- écris un mot dans n'importe laquelle des huit langues, avec ou sans accents ;
- touche un résultat pour ouvrir sa fiche : traduction, exemple, autres langues, correction ;
- **Mot du jour** propose un mot différent selon la date ;
- **Ajouter un mot** en crée un, avec au moins deux langues.

### Agrandir le dictionnaire

Fluo fournit 300 sens. Pour en ajouter beaucoup, touche **Agrandir le dictionnaire** :

1. **Copier la consigne** et la coller dans une IA, qui répond « prêt » ;
2. demander `lot 1`, puis `lot 2`, et ainsi de suite ;
3. coller chaque réponse dans Fluo et toucher **Ajouter les mots**.

Fluo indique les lignes écartées et prépare la demande de correction. En touchant un lot, on peut aussi demander sa suite, ses phrases d'exemple ou une relecture. **Enregistrer le dictionnaire** en fait un fichier texte, utile comme sauvegarde.

## Réglages

| Réglage | Valeur de départ |
|---|---|
| Vitesse | 180 mots par minute (de 80 à 800) |
| Affichage | Vague |
| Son | Musique (ou Voix, Silence) |
| Jeux | À chaque passage |
| Questions | Une par passage |
| Séance | 3 passages |
| Mots nouveaux par série | 5 |
| Vitesse des mots nouveaux | 36 mots par minute |

**Mesurer ma vitesse** chronomètre un passage lu librement, puis règle la vitesse 5 % au-dessus du résultat.

## Clavier

| Où | Touche | Action |
|---|---|---|
| Lecture | Espace | Attraper un mot clé, ou reprendre après une pause |
| Lecture | Échap ou P | Pause, reprise |
| Lecture | ← | Phrase précédente |
| Lecture | ↑ ↓ | Plus vite, moins vite |
| Pages | ← → | Tourner la page (sens inversé en arabe et en hébreu) |
| Pages | Page préc., Page suiv., Espace | Tourner la page |
| Pages | Entrée | Lire d'ici |
| Questions de vocabulaire | 1 à 9 | Choisir une réponse ou une lettre |
| Jeux | Flèches, Espace | Commandes du jeu |

## En cas de problème

| Problème | Solution |
|---|---|
| Le choix de fichiers ne s'ouvre pas | Ouvrir Fluo dans Chrome, ou coller le texte. |
| « Ce PDF ne contient que des images » | Le PDF est un scan. Fluo ne reconnaît pas le texte des images. |
| « Ce PDF est protégé » | L'enregistrer sans protection. |
| Livre Kindle, ancien .doc ou RTF refusé | Le convertir en EPUB, DOCX ou TXT. |
| Pas de voix dans une langue | L'appareil n'en a pas. Essayer Chrome ou installer une voix. |
| « Ce livre n'est pas sur cet appareil » | Ouvrir Fluo dans Claude, connecté au compte qui l'a ajouté. |
