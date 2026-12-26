![Logo MLM](captures/logo.png)

# ModeurLolManager

Un compagnon League of Legends pour Windows, à la manière de Blitz ou de Porofessor : tes stats, celles des joueurs de ta partie, et un overlay que tu règles comme tu veux.

<!-- version -->
**[Télécharger la version 0.29.1 pour Windows](ModeurLolManager-0.29.1-windows.zip?raw=true)**
<!-- /version -->

[Voir les nouveautés de chaque version](NOUVEAUTES.md)

![Accueil de l'app](captures/accueil.png)

## Ce que fait l'app

- **Accueil et profils** : rangs, forme récente, champions du moment et historique détaillé, pour toi ou pour n'importe quel joueur de ton serveur.
- **Sélection des champions** :
  - le winrate de ton champion face à ton adversaire direct probable ;
  - un build conseillé qui contient déjà la réponse à l'équipe adverse, comme un anti-soin contre Aatrox, à importer en un clic ;
  - les runes les plus jouées face à ton adversaire direct, à importer aussi ;
  - un conseil contre chaque champion adverse ;
  - ton pool actif en haut de la page dès le début, avec deux winrates par champion : contre ton vis-à-vis, et global selon les picks des deux équipes. L'app conseille le premier, tu choisis. Si l'app se trompe d'adversaire, tu la corriges en un clic ;
  - les 3 pires counters de chaque champion de ton pool, dès le prépick, pour savoir quoi bannir.
- **Mes pools** : autant de pools de 6 champions que tu veux, un seul actif à la fois, avec le winrate global de chacun.
- **Mes builds** : tes propres runes et objets pour chaque champion, à importer dans LoL en un clic. Tu les retrouves pendant la sélection.
- **ARAM, Mayhem et Arena** : objets et augments du mode, reconnus tout seuls pendant la sélection. Le build d'ARAM s'importe.
- **TFT** : les compos du moment, avec leurs champions, leurs objets, leurs synergies et leurs résultats. La page marche sans ouvrir LoL.
- **En partie** : ton build conseillé, et pour chaque joueur, son rang, ses winrates, son KDA et sa maîtrise du champion.
- **Bilan et progression** : après chaque partie, tes chiffres face à ta moyenne et à ton adversaire direct, ton or minute par minute, ta courbe de LP et des objectifs à te fixer. Solo/duo, flex, draft normale, ARAM, Mayhem, Arena et TFT ont chacun leurs chiffres.
- **Matchups** : prépare un duel avant de jouer, avec un conseil, les runes et les objets. Tes propres notes te sont rappelées en sélection et en partie.
- **Overlay** : des panneaux à placer où tu veux, par exemple les équipes, les objectifs, ton build ou ton duel de voie.
- **Un overlay par mode** : choisis Draft, ARAM, Mayhem ou Arena en haut de la page Overlays et modifie-le sans toucher aux autres. Il s'affiche tout seul dans ce mode.
- **Préréglages** : un clic prépare l'overlay pour la Faille, l'ARAM, Mayhem et l'Arena. Le bon s'active au début de la partie.
- **Timers des sorts adverses** : tu cliques sur le sort d'un adversaire quand il l'utilise, dans l'overlay ou dans le tableau des scores, et l'app compte le temps qui reste. Le sort clignote quand il est revenu. La Téléportation que la quête donne au joueur du haut a aussi son compteur.
- **Runes adverses** : tiens Tab pour voir l'arbre de runes secondaire de chaque adversaire à côté de ses sorts.
- **Apparence** : couleurs, taille, opacité et raccourcis au choix. La barre de titre prend les couleurs de l'app.
- **12 thèmes d'événements** : Nouvel An, Nouvel An lunaire, Saint-Valentin, Saint-Patrick, 1er avril, Pâques, 14 Juillet, été, Worlds, Halloween, anniversaire de LoL et Noël. Chacun arrive et s'en va tout seul à ses dates, avec ses couleurs, son logo, son poro costumé, un décor inspiré de LoL et une phrase de fête sur l'accueil. Le thème et chaque décoration se coupent dans les réglages.

![Accueil avec le thème de Noël](captures/noel.png)

![Les 12 thèmes d'événements](captures/themes.jpg)

![Pools de champions, avec le winrate global de chacun](captures/pools.png)

![Champions du pool pendant la sélection, avec le winrate estimé de chacun](captures/pool.png)

![Sélection des champions, avec le winrate et le build conseillé](captures/selection.png)

![Création d'une page de runes](captures/mes-runes.png)

![Choix des objets d'un build](captures/mes-objets.png)

![Bilan d'une partie, avec la courbe d'or](captures/bilan.png)

![Compos TFT du moment](captures/tft.png)

![Réglage des panneaux de l'overlay](captures/overlays.png)

Les joueurs sont fictifs. Leurs icônes aussi, sauf sur les pages TFT et Mes builds.

## Installer

1. Télécharge le zip, puis fais un clic droit dessus et choisis « Extraire tout ». Mets le dossier à un endroit où il restera, par exemple dans tes documents.
2. Dans LoL, choisis le mode d'affichage **Sans bordure**.
3. Ouvre le client LoL, puis lance `modeur-lol-manager.exe`.
4. Pour cliquer sur les sorts dans le tableau des scores, cale-le en trois clics : **Overlays > Adversaires > Caler le tableau**, une fois contre chaque équipe.

L'app n'est pas signée, donc Windows peut afficher un écran bleu. Clique sur « Informations complémentaires », puis sur « Exécuter quand même ».

Ensuite, l'app se met à jour toute seule, sauf si tu le désactives dans **Réglages > Mises à jour**. Après chaque mise à jour, elle te montre ce qui a changé.

## Raccourcis

| Touche | Effet |
|---|---|
| `F7` | Masque ou réaffiche tout l'overlay |
| `F8` | Lance ou annule le timer sous ta souris |
| `F9` | Affiche ou masque les panneaux de début de partie |
| `F10` | Déplace les panneaux à l'écran |

## Ce qu'elle ne fait pas

- Elle n'injecte rien dans le jeu et ne lit pas sa mémoire.
- Elle ne joue pas à ta place et ne détecte pas les sorts adverses : c'est toujours toi qui lances un timer.
- Elle n'affiche rien sur un joueur qui masque son nom.

Les données viennent du client LoL et de l'API du jeu, sur ton PC. Les winrates de matchup, les runes face à un adversaire, les statistiques d'objets, les augments de Mayhem et les compos TFT viennent d'[OP.GG](https://op.gg), seulement si tu les actives. L'app lui envoie des champions, un poste et un mode, jamais ton nom.

---

ModeurLolManager isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
