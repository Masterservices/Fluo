# Formats

## Fichiers acceptés

La taille maximale d'un livre est de 60 Mo. Les fichiers sont lus dans le navigateur.

| Usage | Extensions |
|---|---|
| Livres et textes | `.pdf` `.epub` `.fb2` `.fb2.zip` `.docx` `.odt` `.html` `.htm` `.xhtml` `.md` `.txt` `.json` |
| Dictionnaires | `.txt` `.csv` `.tsv` `.md` `.xml` `.json` `.xlsx` `.docx` `.pdf`, ou `.zip` contenant des fichiers texte |

Refusés : PDF protégés, PDF sans texte, livres Kindle, anciens `.doc`, RTF.

## Texte préparé

Un texte ordinaire suffit. Ce format permet de fournir soi-même les mots clés et les questions :

```text
TITRE : Mon jardin
LANGUE : fr
SENS : fr

# Les arbres
Le jardin est calme ce matin. Un vieux pommier donne encore des fruits, et son ombre protège les fleurs.
CLÉ : pommier = arbre qui donne des pommes
CLÉ : ombre = zone sans soleil
PHRASE : Un vieux pommier donne encore des fruits, et son ombre protège les fleurs.
QUESTION : Que protège l’ombre ?
+ Les fleurs
- Le mur
- Le chemin
```

| Ligne | Rôle |
|---|---|
| `TITRE` | Titre de l'ensemble |
| `LANGUE` | Langue du texte, en code à deux lettres |
| `SENS` | Langue des définitions et des questions |
| `# …` | Début d'un passage et son titre |
| `CLÉ : mot = sens` | Mot clé, présent tel quel dans le passage. Cinq au maximum. |
| `PHRASE` | Phrase importante, utilisée de préférence dans le jeu Avion |
| `QUESTION` | Suivie de `+` pour la bonne réponse et de `-` pour les fausses (trois au maximum) |

Ce qui est incomplet est écarté : un mot clé absent du passage, une question sans bonne ou sans fausse réponse, un passage de moins de cinq mots.

Le même contenu en JSON :

```json
{
  "titre": "Mon jardin",
  "langue": "fr",
  "sens": "fr",
  "passages": [{
    "titre": "Les arbres",
    "texte": "Le jardin est calme ce matin. Un vieux pommier donne encore des fruits.",
    "cles": [{ "mot": "pommier", "sens": "arbre qui donne des pommes" }],
    "phrase": "Un vieux pommier donne encore des fruits.",
    "questions": [{ "q": "Que donne le pommier ?", "bon": "Des fruits", "faux": ["Du bois", "Du miel"] }]
  }]
}
```

## Dictionnaire en huit langues

Une ligne est un **sens**, pas un mot français. Elle a 11 colonnes séparées par `|` :

```text
#LOT 008 | A1 | Les vêtements
001|nom|habit du haut, à boutons|la chemise|shirt|das Hemd (Hemden)|la camisa|руба́шка|قَمِيص (قُمْصَان) [qamīṣ]|衬衫 [chènshān]|シャツ
```

Ordre : numéro, nature, sens, français, anglais, allemand, espagnol, russe, arabe, chinois, japonais.

- `( )` contient une forme utile, par exemple un pluriel.
- `[ ]` contient la prononciation : pinyin, hiragana ou transcription de l'arabe.
- `/` sépare deux variantes.
- La ligne `000|titre||…` traduit le titre du lot.

Les phrases d'exemple ont 10 colonnes : numéro, mot français, puis les huit langues.

```text
#PHRASES 008
001|la chemise|Il porte une chemise blanche.|He is wearing a white shirt.|Er trägt ein weißes Hemd.|Lleva una camisa blanca.|На нём белая рубашка.|يرتدي قميصا أبيض.|他穿着一件白衬衫。|彼は白いシャツを着ている。
```

Le plan compte 100 lots de 100 sens. Le bouton **Copier la consigne** donne les règles complètes à une IA.

### Liste à deux langues

Fluo reconnaît les langues et le séparateur :

```text
la maison ; дом
le livre ; книга
la porte ; дверь
```

Ces mots sont rangés dans **Mes listes**, sauf si un lot est sélectionné.
