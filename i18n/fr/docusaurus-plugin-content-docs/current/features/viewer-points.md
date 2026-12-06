---
sidebar_position: 8.3
---

# Points des spectateurs

Les spectateurs pointent leur présence et gagnent des points en regardant votre stream : en discutant dans le chat, en suivant la chaîne, en s'abonnant, en envoyant des Bits et en faisant des dons. Ils peuvent dépenser leurs points en récompenses que vous définissez, ou jouer à des mini-jeux avec (pari, machine à sous, dés et plinko). Tout fonctionne dans l'application : les points sont stockés sur votre ordinateur et les résultats s'affichent dans OBS.

Twitch et YouTube ont chacun leur propre liste de spectateurs et leurs propres règles de points. Les récompenses et les jeux sont communs aux deux plateformes.

:::tip
Activez l'interrupteur à côté de **Points des spectateurs** dans le menu de gauche, puis activez **Twitch** et/ou **YouTube** dans l'onglet **Réglages**. Les points ne sont attribués que lorsque vous êtes en live.
:::

:::info YouTube
L'application ne publie jamais de texte dans le chat YouTube. Sur YouTube, tous les résultats (présences, consultations de points, résultats des jeux) s'affichent uniquement sur les overlays OBS. YouTube nécessite la [connexion en un clic](../platforms/youtube).
:::

La page comporte sept onglets : **Réglages**, **Sources de points**, **Commandes**, **Liste des récompenses**, **Jeux**, **Spectateurs** et **Apparence**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URL des sources OBS
Copiez les URL depuis **URL de la source OBS** en haut de la page et ajoutez chacune dans OBS comme source de navigateur. Voir [Comment ajouter des sources dans OBS](../getting-started/obs-source).

| Source | URL | Ce qu'elle affiche |
|---|---|---|
| Présence / Consultation des points | `http://127.0.0.1:7272/points` | Une carte à tampons quand un spectateur pointe sa présence, et de petites cartes avec les résultats des commandes (les résultats YouTube ne s'affichent qu'ici) |
| Classement | `http://127.0.0.1:7272/points-board?n=10` | Les spectateurs qui ont le plus de points, Twitch et YouTube dans une seule liste. `n` définit combien sont affichés |
| Jeux | `http://127.0.0.1:7272/points-games` | Tous les jeux, l'un après l'autre, avec les avis de jeu en haut |
| Liste des récompenses | `http://127.0.0.1:7272/points-rewards` | Toutes les récompenses activées et leur prix, toujours visibles |

:::warning
La carte de présence et les jeux jouent des sons. Cochez **Contrôler l'audio via OBS** dans les propriétés de la source de navigateur, sinon le son ne sera pas entendu sur le stream.
:::

## Onglet Réglages
- **Nom des points** : le nom de vos points, par ex. « Cookies ». Il est utilisé dans les réponses du chat, dans OBS et dans le titre du classement.
- **Modes de présence** : choisissez-en un.
  - **Présence par live** : une fois par live. Les jours sans stream ne cassent pas la série. Relancer un live moins de 30 minutes après la fin du précédent compte comme le même live.
  - **Présence quotidienne** : une fois par jour, pour les streamers qui sont en live tous les jours. Un jour où vous ne streamez pas, définissez-le comme jour de pause (voir **Spectateurs**), sinon les spectateurs perdent leur série.
- **Présence auto via le chat** : le premier message d'un spectateur pendant votre live enregistre sa présence, donc personne n'a besoin de taper la commande de présence. Les commandes comptent aussi : un spectateur dont le premier message est `!points` voit d'abord sa présence enregistrée, puis son nouveau total.
- **Paliers de série** : des points bonus quand la série de présences d'un spectateur atteint ces nombres (par défaut 7, 14 et 28). Après le dernier palier, chaque tranche de N présences consécutives redonne des points. Une seule absence remet la série à zéro.
- **Comptes ignorés** : des comptes qui ne pointent jamais et ne gagnent jamais de points, par ex. d'autres bots de chat. Un par ligne.

## Sources de points
Définissez combien de points rapporte chaque action. Twitch et YouTube ont des réglages séparés, et chaque source peut être désactivée.

| Source | Remarques |
|---|---|
| Présence par live / quotidienne | Points pour chaque présence |
| Messages du chat | Points par message, avec un délai et un plafond par live pour que le spam ne rapporte rien |
| Follow (Twitch) | Une seule fois par personne |
| Abonnement, abonnements offerts (Twitch) | Les abonnements offerts donnent des points à celui qui offre, pas à ceux qui les reçoivent |
| Bits (Twitch) | Points par tranche de 100 Bits |
| Abonnement (YouTube) | Ne fonctionne que pour les personnes dont les abonnements sont publics |
| Nouveau membre, renouvellement d'adhésion, adhésions offertes (YouTube) | Les adhésions offertes donnent des points à celui qui offre |
| Super Chat, Super Sticker (YouTube) | |
| Dons (services de paiement) | Les dons ECPay, O'Pay, PayPal et Stripe n'ont qu'un pseudo, donc la plupart ne peuvent pas être associés à un spectateur du chat. Désactivé par défaut |

**Bonus par statut** multiplie les points de présence et de chat pour les abonnés, les membres, les VIP et les modérateurs. Les bonus se cumulent par multiplication (100 × 120 % × 150 % = 180).

## Commandes
Toutes les commandes partagent un même préfixe (par défaut `!`). Vous pouvez changer le mot de chaque commande. Les commandes déjà utilisées par une autre fonctionnalité (Bot de chat, Demandes musicales, Tirages au sort) s'affichent en rouge.

| Commande | Qui | Ce qu'elle fait |
|---|---|---|
| `!checkin` | Tout le monde | Pointer sa présence (inutile si la présence auto est activée) |
| `!points` | Tout le monde | Ses propres points. `!points @nom` affiche ceux de quelqu'un d'autre |
| `!redeem nom de la récompense` | Tout le monde | Échanger une récompense |
| `!shop` | Tout le monde, **Twitch uniquement** | Liste les récompenses dans le chat Twitch. Les spectateurs YouTube consultent plutôt l'overlay **Liste des récompenses** |
| `!addpoints @nom 100` | Streamer et MOD | Ajouter des points (utilisez un nombre négatif pour en retirer) |
| `!setpoints @nom 500` | Streamer et MOD | Définir les points d'un spectateur |

Les mots de commande par défaut suivent la langue de l'application (chinois pour le chinois traditionnel / simplifié, anglais pour les autres). Les mots que vous avez modifiés vous-même sont conservés.

**Réponses texte sur Twitch** : chaque commande peut répondre dans le chat Twitch ; désactivez-le commande par commande. **Afficher aussi les résultats Twitch dans OBS** affiche aussi les résultats Twitch sur `/points`.

### Commandes des jeux
Une liste en lecture seule des commandes des jeux. Le point est vert quand le jeu est activé et gris quand il est désactivé. Cliquez sur **Modifier** pour ouvrir ce jeu dans l'onglet **Jeux**.

### Message épinglé
Génère une ligne listant les commandes que vos spectateurs peuvent utiliser, prête à coller dans le chat et à épingler. Cliquez sur **Copier** à côté de **Twitch** ou **YouTube**, envoyez-la dans le chat, puis épinglez ce message.

- Seules les commandes activées utilisables par les spectateurs sont listées. Les commandes réservées à l'équipe sont exclues, la commande de présence est exclue quand la présence auto est activée, et `!shop` n'apparaît que dans la ligne Twitch.
- Une note rouge apparaît quand la ligne dépasse la limite du chat (Twitch 500, YouTube 200 caractères).

## Onglet Liste des récompenses
### Récompenses
Cliquez sur **+ Ajouter** et renseignez :

- **Nom de la récompense** et **Prix**
- **Après l'échange** :
  - **Notification OBS (vous le faites vous-même)** : une carte apparaît sur `/points` et vous réalisez la récompense vous-même
  - **Demande musicale (jouée juste après)** : les spectateurs tapent `!redeem nom de la récompense titre ou lien` ; le morceau passe en suivant dans [Demandes musicales](./song-request)
  - **Faire tourner une roue** : fait tourner une de vos [roues](./turntable)
  - **Ajouter du temps au minuteur** : ajoute (ou retire) des secondes sur un de vos [comptes à rebours](./timer)
- **Par spectateur et par live** et **Délai** (0 = aucune limite)
- **Nécessite votre validation** : l'échange attend dans **En attente de validation** jusqu'à ce que vous cliquiez sur **Valider**. **Refuser** rembourse les points
- **Uniquement en live**

Chaque récompense a un bouton **Tester** qui affiche sa carte dans OBS (rien n'est exécuté et personne ne paie). Faites glisser la poignée ⠿ pour réorganiser les récompenses ; l'overlay de la liste des récompenses suit le même ordre.

Sous les récompenses se trouvent **En attente de validation** et **Historique des échanges**, séparément pour Twitch et YouTube.

### Overlay de la liste des récompenses
`/points-rewards` affiche chaque récompense activée avec son prix, et comment l'échanger à côté du titre. Les récompenses de demande musicale affichent la commande complète en dessous, par ex. `!redeem Musique suivante titre ou lien`. Son apparence se règle dans l'onglet **Apparence**.

## Onglet Jeux
Quatre jeux : **Pari**, **Machine à sous**, **Dés** et **Plinko**. Les réglages sont communs à Twitch et YouTube.

- Les jeux ne fonctionnent que pendant que vous êtes en live.
- L'application décide de chaque résultat ; OBS ne fait que jouer l'animation.
- Les points sont prélevés (et gagnés) dès qu'une partie entre dans la file d'attente. Tous les jeux partagent une file de 20 parties maximum ; quand elle est pleine, le spectateur est invité à réessayer plus tard et rien n'est prélevé.
- Chaque jeu a une **Mise minimale**, une **Mise maximale** (0 = aucune limite) et un **Délai** par spectateur. Les spectateurs peuvent miser `all`.
- La page des réglages affiche le **taux de retour à long terme** de chaque jeu. Au-dessus de 100 %, les spectateurs finissent avec plus de points à mesure qu'ils jouent.
- Chaque jeu a un bouton **Tester** qui joue un exemple dans OBS.

En haut de l'onglet :

- **Texte des avis de jeu** : police, couleur et taille des avis affichés au-dessus du jeu sur `/points-games`, par ex. « Bob : La file des jeux est pleine ». Les avis indiquent toujours à qui appartenait la commande. Cliquez sur **Tester l’avis** pour faire défiler les exemples.
- **Délai du résultat dans le chat** : les résultats du pari, de la machine à sous et des dés arrivent dans le chat Twitch ce nombre de secondes après leur affichage dans OBS, pour que les spectateurs ne lisent pas le résultat avant de le voir sur le stream. Réglez-le sur le délai de votre stream (généralement 2 à 10 secondes sur Twitch).

Chaque jeu a des onglets **Réglages** et **Apparence**.

### Pari
`!gamble 500`. Définissez la **chance** de gagner et ce que rapporte une victoire (mise × gain). Une pièce est lancée dans OBS. Apparence : images de victoire/défaite, couleurs et textes de la pièce.

### Machine à sous
`!slots 500`. Trois rouleaux ; trois symboles identiques rapportent la mise × le multiplicateur **Triple** de ce symbole, et deux identiques rapportent le multiplicateur commun **Paire** (0 = rien).

- De 3 à 8 symboles. Chacun a un **Poids** (plus il est élevé, plus il sort souvent) ; la chance de chacun est affichée à côté. Changez l'image d'un symbole directement, ou faites glisser ⠿ pour les réorganiser.
- Utilisez les symboles intégrés ou importez vos propres images.
- **Image de la machine** : la machine intégrée (vous pouvez changer ses trois couleurs) ou votre propre PNG de 1024 × 1024 avec des fenêtres de rouleaux transparentes. Cliquez sur **Télécharger le modèle** pour voir où placer les fenêtres et le texte.
- Le son de rotation, les clics d'arrêt et le jingle de victoire peuvent être activés ou désactivés. Le multiplicateur peut être affiché sous chaque symbole.

### Dés
Une manche s'ouvre automatiquement toutes les N minutes pendant votre live (30 par défaut), ou cliquez sur **Ouvrir une manche maintenant**. Les spectateurs misent pendant le temps de mise (60 secondes par défaut) :

| Mise | Commande | Gagne sur |
|---|---|---|
| Impair / Pair | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Grand / Petit | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Un numéro | `!1` à `!6`, par ex. `!6 500` | Ce numéro |

- Les spectateurs peuvent placer plusieurs mises dans une manche, jusqu'au **Max. par spectateur et par manche**. Définissez le gain de chaque mise.
- Pendant une manche, les autres jeux sont en pause et les spectateurs sont invités à réessayer un peu plus tard.
- Terminer le live, cliquer sur **Annuler la manche (rembourser les mises)** ou fermer l'application rembourse toutes les mises.
- Les mises ne reçoivent pas de réponse dans le chat. Sur Twitch, l'ouverture de la manche et le résultat sont annoncés une fois chacun dans le chat.
- Musique d'attente (8 pistes intégrées ou aucune, avec réglage du volume) et un son de lancer.

### Plinko
`!plinko 500`. La bille tombe à travers 8 à 12 rangées de picots et rapporte la mise × le multiplicateur de la case où elle atterrit. Les bords sont rares et les cases du milieu fréquentes ; vous définissez le multiplicateur de chaque case. Un spectateur peut lâcher jusqu'à 5 billes à la fois, et le joueur suivant dans la file n'attend pas que le plateau se ferme et se rouvre. Plinko ne répond jamais dans le chat.

## Onglet Spectateurs
Recherchez des spectateurs, modifiez leurs points à la main et consultez la série de présences de chacun.

- **Jours de pause** (présence quotidienne) : marquez un jour où personne n'a pu pointer (pas de stream, un ban, une coupure de courant). Les spectateurs qui l'ont manqué gardent leur série. Jusqu'à 14 jours en arrière.
- **Lives qui ne comptent pas pour les séries** (présence par live) : cochez les lives réservés aux membres ou aux abonnés. Les spectateurs qui les ont manqués gardent leur série.

Les données des spectateurs sont enregistrées dans leur propre fichier et sauvegardées à chaque lancement de live (les 7 dernières sauvegardes sont conservées). Si le fichier ne peut pas être lu, la sauvegarde la plus récente est chargée et l'application vous prévient.

## Onglet Apparence
Choisissez **Présence / Consultation des points**, **Classement** ou **Liste des récompenses** en haut. Chacun a un aperçu, une police, une couleur et une taille pour chaque type de texte, des couleurs de fond et du CSS personnalisé. **Réinitialiser** rétablit l'apparence d'origine.

Les trois peuvent être partagés comme [thèmes](./themes) et appliqués depuis le Workshop. Les jeux ont leurs propres onglets **Apparence** dans l'onglet **Jeux** et ne font pas partie des thèmes.

:::info Limites de la version d'essai
- Un seul jeu peut être activé à la fois
- La machine à sous ne peut pas utiliser vos propres images (symboles ou image de la machine)
- Une seule récompense
- Musique d'attente des dés : pistes intégrées uniquement
- Le nom des points ne peut pas être modifié (nom par défaut uniquement)
- Pas de CSS personnalisé, et les thèmes ne peuvent pas être appliqués
- Les overlays affichent un filigrane : sur les overlays de présence et de jeux pendant qu'un élément est affiché, et toutes les quelques minutes sur le classement et la liste des récompenses

Voir [Comparaison version d'essai / version complète](../getting-started/trial-comparison).
:::
