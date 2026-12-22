# Données et confidentialité

*[Read in English](PRIVACY.md)* — Mise à jour : 22 décembre 2026

**StarTrace travaille sur votre PC.** Il n'a ni compte, ni publicité, ni
mesure d'audience, ni serveur à lui. Vos journaux, votre télémétrie et vos
statistiques ne nous sont jamais envoyés.

## Ce que fait StarTrace

StarTrace aide à comprendre un incident dans Star Citizen, affiche votre
partie en direct et prépare un dossier d'assistance que vous choisissez ou
non de partager. Il ne modifie pas les fichiers du jeu et ne lui envoie
aucune commande.

Ses limites : ses constats sont prudents et peuvent se tromper, et certaines
fonctions dépendent de ce que le jeu veut bien écrire ou transmettre.

## Ce qu'il lit

| Donnée | Quand | Ce qui est gardé |
| --- | --- | --- |
| Journaux du jeu et de son launcher, dernier rapport de crash | Quand vous lancez un diagnostic ; le journal du launcher et le rapport de crash sont aussi lus à l'ouverture | Le résultat du diagnostic, pas les journaux |
| Configuration du PC (DxDiag) | Quand vous la demandez | Le relevé complet, qui contient le nom de votre PC |
| Télémétrie locale du jeu : vaisseau, personnage, mission, connexion, et données personnelles comme le pseudo, le solde, le lieu ou le CrimeStat | Si vous l'activez dans le jeu et connectez le Compagnon, qui peut ensuite se reconnecter seul si vous retenez la phrase secrète | Rien, sauf si vous activez les statistiques |
| Statistiques de jeu : temps, vaisseaux, trajets, lieux, solde, contrats, morts, CrimeStat, qualité du serveur | Seulement si vous activez leur enregistrement | L'historique, sans votre pseudo |
| Phrase secrète de la télémétrie | Quand vous la saisissez | Dans le Gestionnaire d'identification de Windows, si la case « Se souvenir » est cochée |

Dans le Compagnon, les données personnelles sont masquées par défaut.

## Où c'est gardé, et combien de temps

Tout est dans `%APPDATA%\StarTrace`, sur votre PC, sauf la phrase secrète,
confiée à Windows. Les données restent jusqu'à ce que vous les effaciez ou
qu'un nouveau relevé les remplace. Elles ne sont pas chiffrées par
StarTrace : une personne qui a accès à votre session Windows peut les lire.

## Ce qui passe par Internet

- **Mises à jour** : StarTrace lit un fichier sur GitHub pour connaître la
  dernière version, à l'ouverture ou quand vous le demandez. Cela se coupe
  dans les Paramètres. L'installeur n'est téléchargé que si vous cliquez.
- **État des services** : StarTrace lit la page publique de Roberts Space
  Industries, à l'ouverture ou quand vous l'actualisez.
- **Actualités** (depuis la version 1.16.0) : StarTrace lit le flux public de
  la chaîne YouTube officielle de Star Citizen, seulement quand vous ouvrez
  l'écran « Statut RSI » ou l'actualisez.

Comme pour tout site, GitHub, Roberts Space Industries et YouTube (Google)
voient alors votre adresse IP. StarTrace ne leur transmet rien d'autre sur vous ou votre partie.

## Ce que vous partagez

Un dossier d'assistance n'est créé qu'à votre demande, sur votre PC. Il est
anonymisé par défaut, mais aucune anonymisation n'est parfaite :
**relisez-le avant de l'envoyer.** L'export complet, non anonymisé, vous
avertit avant d'être créé. Ni la télémétrie ni les statistiques n'y sont
jamais jointes.

## Tout effacer

**Paramètres → Mes données → Tout effacer** retire l'historique, les
statistiques, le relevé du PC et la phrase secrète (depuis la version
1.14.0). Vos réglages et les dossiers déjà exportés dans
`Documents\StarTrace` restent : supprimez-les vous-même si besoin.

Faites-le **avant de désinstaller** : la désinstallation peut laisser ces
données sur votre PC.

## Nous contacter

Pour une question, un problème ou une demande sur vos données :
**contact@33011digital.com**

Votre message et votre adresse servent uniquement à vous répondre, et sont
supprimés si vous le demandez. Ne joignez pas de journal non anonymisé.
Responsable : Rooot3301, auteur de StarTrace. Comme StarTrace ne nous envoie
rien, nous ne pouvons ni consulter ni effacer à distance les données de
votre PC.

---

StarTrace est un outil de fan indépendant, ni approuvé par Cloud Imperium
Games ou Roberts Space Industries, ni affilié à eux.
