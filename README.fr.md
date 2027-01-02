> [!WARNING]
> **Ne joue pas à LoL en plein écran avec l'app, c'est vraiment déconseillé.** Les overlays ne s'affichent pas dans ce mode. Dans LoL, choisis le mode d'affichage **Sans bordure** : le jeu remplit quand même tout l'écran. Dans TFT, le plein écran convient.

![Logo MLM](captures/logo.png)

[English](README.md) · **Français** · [Español](README.es.md) · [Deutsch](README.de.md) · [简体中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

# ModeurLolManager

Un compagnon pour League of Legends et Teamfight Tactics, sur Windows. Il réunit tes stats, la préparation de tes parties et plusieurs overlays à afficher par-dessus le jeu.

<!-- version -->
**[Télécharger la version 0.62.0 pour Windows](ModeurLolManager-0.62.0-windows.zip?raw=true)**
<!-- /version -->

L'app est disponible en français, anglais, espagnol, allemand, chinois simplifié, coréen et japonais. La langue se choisit avec le globe en haut de la fenêtre, ou dans **Réglages > Apparence**.

[Voir les nouveautés de chaque version](NOUVEAUTES.md)

![Accueil de l'app](captures/fr/accueil.png)

## Ce que fait l'app

- **Avant la partie** : des builds, des runes et des conseils pour préparer ta sélection sur LoL, et les compos du moment pour TFT.
- **Pendant la partie** : plusieurs overlays, pour LoL et pour TFT. Tu choisis ce qu'ils affichent et tu les places où tu veux.
- **Après la partie** : ton historique, un bilan et ta progression.

L'app a aussi un tableau de coaching, un enregistreur de parties et des thèmes de saison.

## Les pages de l'app

Une explication par case du menu, à gauche de la fenêtre, puis le coaching.

| Page | À quoi elle sert |
|---|---|
| **Accueil** | Ton résumé, pour LoL ou pour TFT : tes rangs, ta forme récente, tes champions du moment et tes dernières parties. |
| **Profil** | Ton historique, tes stats par champion et ta maîtrise. Clique sur une partie pour voir son détail. La recherche en haut ouvre le profil d'un autre joueur de ton serveur. |
| **Progression** | Le bilan de chaque partie, comparé à tes moyennes, et l'évolution de ton jeu : LP, winrates par champion et par rôle. Tu peux aussi te fixer des objectifs. |
| **Champions** | La fiche de chaque champion : tes stats avec lui, ses runes et son build. Choisis entre la Faille, l'ARAM, l'ARAM du chaos (Mayhem) et l'Arena. |
| **Mes pools** | Les champions que tu aimes jouer à un poste, 6 au plus par pool. Pendant la sélection, l'app compare ceux du pool actif et t'en conseille un. |
| **Mes builds** | Tes propres pages de runes et tes propres objets pour un champion. Tu les importes dans LoL en un clic. |
| **Matchups** | Ton duel face à un champion : un conseil, le winrate de ce duel, les runes et les objets joués contre lui. Tu peux y écrire tes notes, que tu retrouves pendant la sélection et en partie. |
| **Counter pick** | Les meilleurs choix contre un champion, les moments où il est le plus fort, et des conseils pour chaque champion de ton pool. Pendant la sélection, clique sur un adversaire pour ouvrir sa fiche. |
| **Sélection** | S'ouvre pendant la sélection des champions. Elle montre les choix et les bannissements, ton pool, le winrate de ton duel, et le build et les runes à importer. |
| **En partie** | S'ouvre au début de la partie. Elle montre ton build conseillé, tes notes, et une carte par joueur avec son rang, ses winrates et son KDA. |
| **TFT** | Les compos du moment, avec leurs objets et leurs synergies, et la fiche de chaque personnage. Tu peux créer tes propres compos et mettre tes préférées en favori. |
| **Vidéos** | L'enregistreur d'écran, à activer ici pour LoL, TFT ou les deux. Il filme tes parties tout seul et garde des clips de tes éliminations sur LoL, ou des 30 dernières secondes avec `F6`. Tu choisis la qualité, le son, le dossier et la place à ne pas dépasser. |
| **Overlays** | Les panneaux affichés par-dessus le jeu, avec un affichage différent pour chaque mode. Tu choisis leur contenu, leur place, leur taille et leurs raccourcis, puis tu enregistres le tout en preset. |
| **Réglages** | L'apparence et la langue de l'app, les mises à jour et tes presets de paramètres LoL : touches, carte, interface, son et graphismes. Tu en crées autant que tu veux et tu les appliques d'un clic, même sur un autre compte. |
| **Coaching** | Un onglet de la page Overlays. Il ouvre un tableau sur l'écran pour dessiner, écrire, ou placer des champions sur la carte de la Faille. `F11` l'ouvre et le ferme. |

![Compos TFT du moment](captures/fr/tft.png)

![Overlay TFT](captures/fr/overlay-tft.png)

![Bilan d'une partie de LoL](captures/fr/bilan.png)

Les joueurs montrés sont fictifs.

## Installer

1. Télécharge le zip, puis fais un clic droit dessus et choisis « Extraire tout ». Mets le dossier à un endroit où il restera, par exemple dans tes documents.
2. Dans LoL, choisis le mode d'affichage **Sans bordure**. Dans TFT, le plein écran convient.
3. Ouvre le client LoL, puis lance `modeur-lol-manager.exe`.

Garde le client LoL ouvert, même pour TFT : c'est là que l'app lit tes stats.

L'app n'est pas signée, donc Windows peut afficher un écran bleu. Clique sur « Informations complémentaires », puis sur « Exécuter quand même ».

Ensuite, l'app se met à jour toute seule, sauf si tu le désactives dans **Réglages > Mises à jour**. Après chaque mise à jour, elle te montre ce qui a changé.

## Raccourcis

| Touche | Effet |
|---|---|
| `F6` | Garde les 30 dernières secondes en vidéo, si l'enregistreur est allumé |
| `F7` | Masque ou réaffiche tout l'overlay |
| `F9` | Affiche ou masque certains panneaux de LoL, ou réduit celui de TFT |
| `F10` | Déplace les panneaux à l'écran |
| `F11` | Ouvre ou ferme le tableau de coaching. `Échap` le ferme aussi |

Les touches se changent dans **Overlays > Général > Raccourcis**.

## Calendrier des thèmes de saison

| Thème | Dates |
|---|---|
| Nouvel An | 31 décembre et 1er janvier |
| Nouvel An lunaire | Selon l'année, voir plus bas |
| Saint-Valentin | Du 10 au 15 février |
| Saint-Patrick | 17 mars |
| Pâques | Selon l'année, voir plus bas |
| Poisson d'avril | 1er avril |
| Aïd al-Adha | Selon l'année, voir plus bas |
| 14 Juillet | Du 13 au 15 juillet |
| Été | Du 16 juillet au 31 août |
| Halloween | Du 15 octobre au 2 novembre, sauf le 27 octobre |
| Anniversaire de LoL | 27 octobre |
| Worlds | Du 3 au 15 novembre |
| Noël | Du 1er décembre au 6 janvier, sauf pendant le Nouvel An |

Les thèmes reviennent chaque année, sans mise à jour. Ces trois-là changent de dates :

| Année | Nouvel An lunaire | Pâques | Aïd al-Adha |
|---|---|---|---|
| 2027 | 5 au 9 février | 20 au 29 mars | 15 au 19 mai |
| 2028 | 25 au 31 janvier | 8 au 17 avril | 4 au 8 mai |
| 2029 | 12, 13 et 16 au 18 février | 24 au 31 mars et 2 avril | 23 au 27 avril |
| 2030 | 2 au 8 février | 17 au 22 avril | 12 au 16 avril |
| 2031 | 22 au 28 janvier | 6 au 14 avril | 2 au 5 avril |
| 2032 | 10, 11 et 16 février | 20 mars et 26 au 29 mars | 21 au 25 mars |
| 2033 | 30 janvier au 5 février | 9 au 18 avril | 10 au 14 mars |
| 2034 | 18 au 24 février | 2 au 10 avril | 28 février au 4 mars |
| 2035 | 7 au 9 février | 18 au 26 mars | 17 au 21 février |
| 2036 | 27 janvier au 2 février | 5 au 14 avril | 6 au 10 février |
| 2037 | 15 au 20 février | 28 au 31 mars et 2 au 6 avril | 25 au 29 janvier |

Quand le Nouvel An lunaire tombe pendant la Saint-Valentin, il garde sa veille et son premier jour, et la Saint-Valentin garde le 14 février. Le 1er avril reste au Poisson d'avril, même pendant Pâques.

L'Aïd al-Adha s'affiche de la veille à trois jours après, d'après le calendrier officiel saoudien. La fête peut bouger d'un jour selon le pays et l'observation de la lune : le thème couvre cet écart. S'il tombe pendant Pâques, il passe devant.

## Bon à savoir

L'app n'injecte rien dans le jeu, ne lit pas sa mémoire et ne joue pas à ta place.

Tes stats viennent du client LoL et de l'API du jeu, sur ton PC. Les statistiques générales viennent d'[OP.GG](https://op.gg), seulement si tu les actives, et ton nom ne lui est jamais envoyé.

---

ModeurLolManager isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
