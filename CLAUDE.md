# audio-report — consignes de travail

## Workflow par défaut : c'est Claude qui rédige les textes

Quand l'utilisateur demande un sujet (« génère-moi un rapport audio sur X »),
**je rédige moi-même** le fichier texte source dans
`texts/<AAAA_MM_JJ>/<sujet>.txt`. Ne pas demander à l'utilisateur de fournir le
texte.

Le texte doit être :
- **en français** ;
- **complet et exhaustif** sur le sujet (un vrai rapport de fond, pas un résumé) ;
- **adapté à l'écoute audio** : prose en paragraphes, phrases complètes et fluides,
  transitions parlées (« premièrement », « pour comprendre cela », etc.).

Contraintes de format imposées par `generate_audio.py` :
- **paragraphes séparés par une ligne vide** (c'est le séparateur de découpe) ;
- **pas de Markdown** (`#`, `*`, listes, tableaux) ni de symboles : ils seraient lus
  littéralement par la synthèse vocale. Écrire les sigles de façon prononçable et
  les expliciter à la première occurrence.

Rangement par jour : les fichiers générés sont regroupés dans un sous-dossier
daté `AAAA_MM_JJ` (la date du jour). Le nom de fichier **commence aussi par la
date**, suivie d'un **double underscore** `__` qui la sépare du numéro de
génération : `<AAAA_MM_JJ>__<NN>_<sujet>`. Un texte donne donc
`texts/<AAAA_MM_JJ>/<AAAA_MM_JJ>__<NN>_<sujet>.txt` et l'audio correspondant
`audio/<AAAA_MM_JJ>/<AAAA_MM_JJ>__<NN>_<sujet>.mp3` (voir README). Le nom de sujet
reste en kebab-case. (`audio` reste au singulier : nom indénombrable ; `texts` au
pluriel.)

Numérotation pour conserver l'ordre : après la date et le double underscore,
chaque fichier généré porte un **numéro de génération sur deux chiffres** (zéro
initial pour les numéros inférieurs à 10) suivi d'un underscore, donc
`<AAAA_MM_JJ>__<NN>_<sujet>` (par exemple `2026_06_28__08_grit-tenacite`,
`2026_06_28__12_castor-affaire`). **Toujours zéro-remplir sur deux chiffres** pour
que l'ordre alphabétique des fichiers corresponde à l'ordre de génération. Le
compteur est **par jour** : il faut donc **toujours d'abord lister les fichiers
déjà présents dans `texts/<AAAA_MM_JJ>/` (et `audio/<AAAA_MM_JJ>/`) pour repérer le
dernier numéro utilisé**, puis continuer à partir de ce numéro plus un. Le même
numéro relie le texte et son audio. Si plusieurs rapports sont générés d'un coup,
ils prennent des numéros consécutifs dans l'ordre de création.

Après avoir écrit le texte, **lancer directement la génération audio** (l'utilisateur
veut le MP3, pas seulement le texte). Créer le sous-dossier audio daté au besoin
(le script le fait via `--output`). Commande type par défaut — moteur **edge**
(voix neuronales Microsoft, gratuites, sans clé API), voix **fr-CA-SylvieNeural**
— en remplaçant `<AAAA_MM_JJ>` par la date du jour :

```powershell
python generate_audio.py texts/<AAAA_MM_JJ>/<AAAA_MM_JJ>__<NN>_<sujet>.txt --engine edge `
    --voice fr-CA-SylvieNeural `
    --output audio/<AAAA_MM_JJ>/<AAAA_MM_JJ>__<NN>_<sujet>
```

Le moteur edge **nécessite une connexion internet** (le texte part chez Microsoft).
En cas de coupure réseau, replier sur Piper, 100 % local :
`--engine piper --voice fr_FR-siwis-medium`.

Les deux moteurs lisent le texte par paragraphes (séparés par une ligne vide) ;
aucun n'a la limite de longueur de phrase de XTTS. ffmpeg est requis
(assemblage/encodage MP3) ; il est installé dans le PATH. Voir README pour les
prérequis et les autres voix françaises disponibles.

Versionnage : `texts/` et `audio/` sont **entièrement ignorés par git** (seuls les
`.gitkeep` suivent les dossiers racines). Les textes sont régénérables via un prompt
et l'audio via le script — rien à versionner ni à ajouter à `.gitignore` à la
création (les sous-dossiers datés sont couverts par `texts/*` et `audio/*`).
