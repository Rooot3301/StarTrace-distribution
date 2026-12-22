# StarTrace — distribution

Ce dépôt ne contient **aucun code source**. Il sert uniquement à distribuer
les versions de StarTrace et à publier le numéro de la plus récente.

StarTrace est un utilitaire Windows de diagnostic pour Star Citizen :
il examine les traces laissées par le jeu, en explique prudemment le contenu,
et prépare un dossier d'assistance anonymisé. Il ne modifie jamais
l'installation du jeu.

Dans les préversions EVOCATI, il affiche aussi votre partie en direct, à
partir de la télémétrie que le jeu ouvre sur votre propre PC, en lecture
seule et seulement si vous l'activez.

## Données et confidentialité

StarTrace travaille sur votre PC : pas de compte, pas de mesure d'audience,
aucun journal ni aucune télémétrie envoyés. Avant d'installer, lisez la
**[note de confidentialité](CONFIDENTIALITE.md)**
([English](PRIVACY.md)).

Aide et confidentialité : **contact@33011digital.com**

## Télécharger

Les installeurs se trouvent dans [Releases](../../releases).

Prenez `.msi` ou `.exe`, puis lancez-le. Windows peut avertir que l'éditeur
est inconnu : ces installeurs ne sont pas signés.

## Vérifier un téléchargement

Chaque release contient un fichier `SHA256SUMS.txt`. Comparez l'empreinte du
fichier téléchargé avec celle qui y figure :

```powershell
Get-FileHash .\StarTrace_1.0.0_x64-setup.exe -Algorithm SHA256
```

## `latest.json`

Le fichier [`latest.json`](latest.json) annonce la dernière version publiée.
StarTrace le lit pour vous signaler qu'une version plus récente existe.

Il ne contient que deux champs, et aucune donnée sur qui le consulte :

```json
{ "version": "1.0.0", "releaseUrl": "https://..." }
```

StarTrace le consulte à l'ouverture, sauf si vous coupez ce réglage, ou quand
vous le demandez. Il ne télécharge et n'installe une mise à jour que si vous
cliquez, et refuse un installeur dont la signature n'est pas celle du projet.

## Mentions

This site is not endorsed by or affiliated with the Cloud Imperium or Roberts
Space Industries group of companies. All game content and materials are
copyright Cloud Imperium Rights LLC and Cloud Imperium Rights Ltd.. Star
Citizen®, Squadron 42®, Roberts Space Industries®, and Cloud Imperium® are
registered trademarks of Cloud Imperium Rights LLC. All rights reserved.
