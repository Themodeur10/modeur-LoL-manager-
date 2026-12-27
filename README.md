![Logo MLM](captures/logo.png)

# ModeurLolManager

Un compagnon pour League of Legends et Teamfight Tactics, sur Windows. Il réunit tes stats, la préparation de tes parties et plusieurs overlays à afficher par-dessus le jeu.

<!-- version -->
**[Télécharger la version 0.50.0 pour Windows](ModeurLolManager-0.50.0-windows.zip?raw=true)**
<!-- /version -->

[Voir les nouveautés de chaque version](NOUVEAUTES.md)

![Accueil de l'app](captures/accueil.png)

## Ce que fait l'app

- **Avant la partie** : des builds, des runes et des conseils pour préparer ta sélection sur LoL, et les compos du moment pour TFT.
- **Pendant la partie** : plusieurs overlays, pour LoL et pour TFT. Tu choisis ce qu'ils affichent et tu les places où tu veux.
- **Après la partie** : ton historique, un bilan et ta progression.

L'app a aussi un tableau de coaching, un enregistreur de parties et des thèmes de saison.

![Compos TFT du moment](captures/tft.png)

![Overlay TFT](captures/overlay-favoris.png)

![Bilan d'une partie de LoL](captures/bilan.png)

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
