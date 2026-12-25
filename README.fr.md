# FreqSmith

**Forge your sound.**

**Site web : [freqsmith.dangeeklab.ca](https://freqsmith.dangeeklab.ca/)** · [English](README.md)

FreqSmith est un égaliseur audio pour Windows qui agit sur tout le système : dessine une courbe, et tu l'entends partout (jeux, musique, appels, vidéo). Il embarque son propre moteur audio (FreqSmithEngine) : aucun autre logiciel d'égalisation n'est requis.

![FreqSmith](assets/hero.jpg)

![L'éditeur de courbe et le Chat mix](assets/main.png)

> **Bêta publique.** FreqSmith cherche des testeurs. Télécharge-le, utilise-le et dis-nous ce qui plante ou ce qui manque.

## Téléchargement

Récupère le dernier installeur sur la [page des versions](../../releases/latest).

Chaque version indique la **somme de contrôle SHA-256** de l'installeur. Vérifie-la avant de lancer :

```powershell
Get-FileHash .\FreqSmith.Beta.<version>-x64.setup.exe -Algorithm SHA256
```

Prérequis : Windows 10 ou 11, 64 bits.

## Fonctions (Bêta)

- Éditeur de courbe : points à glisser, molette pour le Q, tableau, annuler/rétablir
- Préamp manuel et bypass
- Presets prédéfinis (Voix, Jeu, Film) et un preset perso (My Sound)
- Import de presets d'autres égaliseurs (`.peace`, `.txt`)
- Raccourcis globaux et overlay
- Icône de la zone de notification, démarrage avec Windows, instance unique
- Choix de la sortie audio
- Compteur CPU/RAM facultatif
- Interface en français et en anglais, thème sombre ou clair

Le code source est fermé. Ce dépôt ne contient que les téléchargements, la documentation et le suivi des retours.

## Confidentialité : ce que la Bêta envoie

Écran affiché au premier lancement (en anglais) :

![Écran de consentement de la Bêta](assets/consent.png)

La Bêta est gratuite en échange de statistiques d'usage anonymes. Un écran au premier lancement liste précisément ce qui est collecté ; il faut l'accepter pour utiliser la Bêta. Détail complet dans [PRIVACY.md](PRIVACY.md).

En bref :

- **Statistiques, à chaque démarrage :** identifiant aléatoire par installation, version, égaliseur activé ou non, nombre de bandes, version de Windows, pays et région (déduits côté serveur ; l'adresse IP n'est pas conservée) et journal d'erreurs sans chemins ni noms d'utilisateur.
- **Rapports de plantage :** seulement si tu cliques sur « Envoyer », après avoir vu exactement ce qui partirait.
- **Non collecté :** nom, courriel, identifiant matériel, adresse IP, contenu audio.

## Retours

- Bug ou idée : [ouvrir un ticket](../../issues/new/choose)
- Question ou discussion : [Discussions](../../discussions)

## Éditions

Bêta (gratuite, publique), Essai (14 jours, mêmes fonctions que le payant) et Payant. La Bêta se termine à une date fixe ; l'installeur et l'application l'annoncent.
