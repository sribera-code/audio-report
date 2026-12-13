# audio-report

Mes **articles audio** perso : j'écris (ou je génère) un texte, le script le
transforme en MP3 avec une voix neuronale naturelle, et je l'écoute en faisant
autre chose.

## Organisation

```
audio-report/
├── generate_audio.py       # le script texte -> audio
├── texts/                  # un .txt par sujet, rangé par jour (la source à narrer)
│   └── AAAA_MM_JJ/         #   ex. texts/2026_06_20/2026_06_20__01_mon-sujet.txt
├── audio/                  # les .mp3 générés, rangés par jour (ignorés par git)
│   └── AAAA_MM_JJ/         #   ex. audio/2026_06_20/2026_06_20__01_mon-sujet.mp3
└── .vscode/tasks.json      # génération en un raccourci dans VS Code
```

## Moteurs de voix

| Moteur   | Qualité | Coût | Remarque |
|----------|---------|------|----------|
| `edge`   | très naturelle | gratuit, sans clé API | **moteur par défaut**, voix neuronales Microsoft (voix **fr-CA-SylvieNeural**) — **nécessite internet** |
| `piper`  | correcte, un peu plate | gratuit, CPU | repli **hors-ligne** (voix **fr_FR-siwis-medium**) |
| `espeak` | robotique | gratuit, CPU | secours sans configuration |

`edge` est le moteur recommandé : ce sont les voix de la fonction « Lire à voix
haute » d'Edge, nettement plus expressives que Piper. La voix par défaut est
**fr-CA-SylvieNeural** (féminine, accent québécois). Contrepartie : le texte est
envoyé aux serveurs Microsoft à chaque génération — pour rester 100 % local,
utiliser `--engine piper`.

Les fichiers générés sont regroupés par jour dans un sous-dossier daté
`AAAA_MM_JJ`, et leur **nom commence aussi par la date** suivie d'un **double
underscore** `__`. Chaque `texts/<jour>/<jour>__<NN>_mon-sujet.txt` produit
`audio/<jour>/<jour>__<NN>_mon-sujet.mp3`. Les paragraphes sont séparés par une
**ligne vide**. (`audio` est invariable, `texts` prend un s.)

Numérotation de l'ordre : après la date et le `__`, chaque fichier porte un
**numéro de génération sur deux chiffres** `<NN>_` avec zéro initial (ex.
`2026_06_20__01_mon-sujet.txt`, `2026_06_20__02_autre-sujet.txt`) pour que l'ordre
alphabétique du dossier suive l'ordre de génération. Le compteur repart **par
jour** : avant de générer, **lister les fichiers déjà présents dans
`texts/<jour>/` pour connaître le dernier numéro** et continuer à partir de là. Le
texte et son audio portent le même numéro.

## Générer un audio (dans VS Code)

1. Ouvrir le fichier `texts/<jour>/<jour>__<NN>_<sujet>.txt`.
2. `Ctrl+Shift+B` → tâche **« Générer l'audio (fichier courant, voix edge fr-CA-SylvieNeural) »**.
3. Le MP3 apparaît dans `audio/` (à la racine ; pour le ranger dans le
   sous-dossier daté, utiliser la ligne de commande ci-dessous).

Ou en ligne de commande — voix par défaut (edge, fr-CA-SylvieNeural) :

```powershell
python generate_audio.py texts/2026_06_20/2026_06_20__01_mon-sujet.txt --engine edge `
    --voice fr-CA-SylvieNeural `
    --output audio/2026_06_20/2026_06_20__01_mon-sujet
```

Repli hors-ligne avec Piper :

```powershell
python generate_audio.py texts/2026_06_20/2026_06_20__01_mon-sujet.txt --engine piper `
    --voice fr_FR-siwis-medium `
    --output audio/2026_06_20/2026_06_20__01_mon-sujet
```

Le plus court (auto-détection edge/Piper/espeak, sortie à côté du texte) :

```powershell
python generate_audio.py texts/2026_06_20/2026_06_20__01_mon-sujet.txt
```

## Pré-requis

| Outil        | Installation |
|--------------|--------------|
| ffmpeg       | `winget install Gyan.FFmpeg` (ou build statique gyan.dev ajouté au PATH) |
| edge-tts     | `pip install edge-tts` |
| truststore   | `pip install truststore` (seulement derrière un proxy TLS, voir note réseau) |
| piper-tts    | `pip install piper-tts` (repli hors-ligne) |
| voix FR Piper| `python -m piper.download_voices fr_FR-siwis-medium` |

> Astuce ffmpeg sans `winget` : télécharger le build statique
> `ffmpeg-release-essentials.zip` depuis gyan.dev, le décompresser et ajouter son
> dossier `bin` au PATH. (Le paquet `imageio-ffmpeg` embarque aussi un binaire
> ffmpeg réutilisable.)

> **Note réseau (proxy TLS d'entreprise).** Sur un poste dont le trafic HTTPS est
> intercepté, Python refuse le certificat (`CERTIFICATE_VERIFY_FAILED`) et
> `edge-tts` comme `piper.download_voices` échouent. Le script appelle
> `truststore` pour déléguer la vérification au magasin de certificats Windows,
> ce qui règle le cas d'`edge-tts` ; il suffit d'installer le paquet. Pour les
> voix Piper, récupérer les 2 fichiers à la main depuis HuggingFace
> (`rhasspy/piper-voices`, dossier `fr/fr_FR/<voix>/<qualité>/`) avec
> `curl.exe --ssl-no-revoke` et les placer dans
> `%USERPROFILE%\.local\share\piper\voices\`.

## Options du script

| Option       | Rôle | Défaut |
|--------------|------|--------|
| `--engine`   | `edge` (recommandé) / `piper` / `espeak` / `auto` | `auto` |
| `--voice`    | voix edge-tts, ou nom/chemin du modèle Piper | `fr-CA-SylvieNeural` (edge), `fr_FR-siwis-medium` (piper) |
| `--output`   | nom de base de sortie | nom du texte |
| `--rate`     | vitesse espeak (mots/min) | `155` |
| `--gap`      | silence entre paragraphes (s) | `0.6` |

## Autres voix à essayer

**edge-tts** — lister le catalogue avec `python -m edge_tts --list-voices`.
En français : `fr-FR-DeniseNeural`, `fr-FR-EloiseNeural`, `fr-FR-HenriNeural`
(masculine), `fr-FR-VivienneMultilingualNeural`, `fr-FR-RemyMultilingualNeural`
(masculine).

**Piper** (hors-ligne) — `fr_FR-tom-medium` (masculine), `fr_FR-mls-medium`
(masculine), `fr_FR-upmc-medium`, `fr_FR-gilles-low` : les télécharger avec
`python -m piper.download_voices <nom>` puis passer leur nom à `--voice` (le
script complète tout seul le chemin vers
`%USERPROFILE%\.local\share\piper\voices\`).
