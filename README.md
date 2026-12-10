# Numéville

- Version PC du jeu de plateau Numéville
- Moteur : Unity 6.3 LTS
- Groupe : Enzo, Victor, Julien, Ethan

## Arborescence

Notre contenu va dans `Assets/_Numeville/` :

```
Assets/_Numeville/
├── Scenes/    Home, Jeu, MiniJeu
├── Scripts/   De, Carte, Joueur, Plateau, Boss, UI
├── Prefabs/   De, Carte, Joueur, Plateau, Boss
├── Art/       Models, Textures, Materials
└── Audio/     Musiques, SFX
```

## Règles du dépôt

- `main` est protégée : on passe toujours par une pull request approuvée par un autre membre.
- Une branche par tâche, partie de `main` à jour.
- Une personne à la fois par scène : prévenez sur Discord avant d'en modifier une.

## Noms de branches

| Préfixe | Quand | Exemple |
| --- | --- | --- |
| `feature/` | ajouter quelque chose au jeu | `feature/de` |
| `fix/` | corriger un bug | `fix/deplacement-pion` |
| `setup/` | organiser ou configurer le projet | `setup/arborescence` |

## Au quotidien

```
git checkout main
git pull
git checkout -b feature/ma-tache
```

Travaillez dans Unity, puis enregistrez (Ctrl+S, et File → Save Project si vous avez changé un réglage).

```
git status
git add -A
git commit -m "Ajouter ..."
git push -u origin feature/ma-tache
```

Vérifiez la sortie de `git status` avant `git add`. Ensuite, ouvrez la pull request sur GitHub et demandez une relecture. Après le merge, revenez sur `main` avec `git checkout main` puis `git pull`.

## Kanban et pull requests

Les tâches sont dans le projet GitHub « Numéville – Alpha » (onglet Projects du dépôt).

- Quand vous commencez une tâche, passez sa carte en **En cours**.
- Quand la pull request est ouverte, passez la carte en **À tester**.
- Dans la description de la pull request, écrivez `Closes #<numéro>` (le numéro est en haut de la carte, par exemple `Closes #4`). Au merge, l'issue se ferme et la carte passe en **Fait** toute seule.

## Sur les PC de l'école

- Unity y est en 6000.3.23f1, le projet en 6000.3.24f1 : si Unity propose de changer de version, acceptez.
- Ne commitez pas `ProjectSettings/ProjectVersion.txt` : avant `git add`, annulez sa modification avec `git restore ProjectSettings/ProjectVersion.txt`.

## Installation

1. Installer Git et Git LFS, puis `git lfs install` (une fois par machine).
2. `git clone https://github.com/LesGargantuesquesEtCabossesBerlingos/numeville.git` dans un dossier sans accents ni espaces.
3. Unity Hub → Add → Add project from disk → `numeville`.

## Réglages à ne pas changer

- Asset Serialization en **Force Text** (Project Settings → Editor) : les scènes et prefabs restent comparables ligne par ligne.
- Git LFS gère les fichiers lourds (images, sons, modèles 3D, `.blend`, polices, vidéos) via le `.gitattributes`. Un type de fichier lourd manquant ? Prévenez Julien.
