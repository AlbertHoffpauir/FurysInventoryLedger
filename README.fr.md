![Fury's Inventory Toolset](docs/images/banner.png)

# Fury's Inventory Toolset

Anciennement Fury's Inventory Ledger. Son dossier dans AddOns s'appelle toujours `FurysInventoryLedger`.

[English](README.md) | [Deutsch](README.de.md) | **Français** | [Español](README.es.md) | [Русский](README.ru.md) | [日本語](README.jp.md) | [简体中文](README.zh.md)

**Site web :** guides, vidéos et nouveautés. [toolset.furyous.me](https://toolset.furyous.me/addons/inventory.html) (en anglais)

*Traduction automatique du README anglais. En cas de différence, l'original anglais fait foi. L'addon affiche ses textes dans la langue de votre client de jeu.*

**Mention sur l'IA :** Le code de cet addon a été écrit avec l'aide de l'IA, à partir de mes conceptions et de mes directives. Je teste chaque version en jeu sur mes propres personnages avant sa sortie, et j'en assure la maintenance.

<!-- md-only -->
**Chaque objet que vous possédez, dans une seule liste.**
<!-- /md-only -->

Vous vous êtes déjà demandé où est passé un objet, ou combien vous en avez vraiment ? L'addon garde une liste de chaque objet que vous possédez : sur chaque personnage, en banque, dans le sac d'artisanat, dans le stockage de vos maisons, dans le Garde-meubles, et les meubles placés dans vos maisons. Il garde aussi votre or et toutes les autres sortes de monnaie. Consultez tout sur une seule page de résumé, retrouvez n'importe quel objet en quelques secondes, ou emportez la liste dans Excel.

**Vidéo tutoriel :** voyez comment tout fonctionne dans ma vidéo. [La regarder sur YouTube](https://youtube.com/live/t_zxZSmJ8zw) (en anglais).

## Ce qu'il vous faut

Il vous faut trois petites bibliothèques. Elles sont gratuites, et l'addon ne se charge pas sans elles. Cherchez chacune dans Minion et installez-la.

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html) (version 43 ou plus récente). Elle crée la page de paramètres.
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html) (2026.12.29.08 ou plus récente). Elle contient l'apparence, les fenêtres contextuelles et les fenêtres de réglages que partagent tous les addons Fury.
- [LibAsync](https://www.esoui.com/downloads/info2125-LibAsync.html) (3.1.6 ou plus récente), par votan, Sharlikran et Dack. Elle étale le travail de l'addon pour que votre jeu reste fluide.

**Seulement pour la Valeur de marché (facultatif) :** un addon de prix. Tamriel Trade Centre fonctionne seul. Ou utilisez LibPrice avec Tamriel Trade Centre, Master Merchant ou Arkadius' Trade Tools.

L'addon est fait pour le clavier et la souris. Il n'est ni conçu ni testé pour le mode manette.

## Vos cinq premières minutes

1. Installez l'addon et les trois bibliothèques, puis lancez le jeu.
2. Connectez-vous sur l'un de vos personnages.
3. Tapez `/fledger` dans le chat et appuyez sur Entrée. Le résumé s'ouvre.
4. La première fois, le guide **Commencer ici** s'ouvre aussi. Suivez-le. Il prend environ deux minutes.
5. Connectez-vous une fois sur chacun de vos autres personnages. Ouvrez une fois chaque coffre de stockage et le Garde-meubles. Entrez une fois dans chaque maison que vous possédez.

C'est tout. Désormais, la liste se tient à jour d'elle-même pendant que vous jouez.

## Le guide Commencer ici

Commencer ici est un petit guide avec les vrais interrupteurs de l'addon. Ce que vous réglez dans le guide est vraiment réglé. Il a 6 étapes et prend environ 2 minutes.

- Il s'ouvre de lui-même la première fois que vous ouvrez le résumé.
- **Retour**, **Suivant** et **Passer** sont en bas. **Passer** ferme le guide pour de bon, le X seulement pour l'instant. Cliquez sur un point pour aller à une étape.
- Rien ne s'active de soi-même. La ligne dans l'infobulle d'objet porte la mention **(conseillé)** comme bon premier essai, mais elle reste désactivée tant que vous ne cliquez pas dessus.
- La dernière étape montre ce qui est activé et ce qui ne l'est pas.
- La première et la dernière étape ont un bouton pour la vidéo d'introduction.
- Le revoir ? Cliquez sur **Commencer ici** dans la barre de titre du résumé, ou tapez `/fledger start`.

Les 6 étapes :

1. **Bienvenue dans Fury's Inventory Toolset** : Une seule liste de tout ce que vous possédez : chaque personnage, la banque, le sac d'artisanat et vos maisons.
2. **Ouvrez-le et remplissez-le** : Le résumé est la fenêtre principale. Une liste appelée Reste à lire vous dit ce qui manque.
3. **Retrouver tout ce que vous possédez** : Vous cherchez un objet ? L'addon sait où il est.
4. **La fenêtre d'inventaire** : Une deuxième fenêtre liste chaque objet de chaque compte. Elle peut se placer à côté de votre sac ou de la banque.
5. **Extras : valeur et copie** : Voyez ce que tout cela vaut. Copiez votre liste dans un tableur.
6. **C'est prêt** : Bravo. Voici ce que vous avez activé.

## Comment ouvrir les fenêtres

- **Résumé :** tapez `/fledger` et appuyez sur Entrée.
- **Fenêtre d'inventaire :** tapez `/fledger window`, ou activez-la à côté du sac ou de la banque (voir plus bas).
- **Touches :** appuyez sur Échap, cliquez sur **Commandes**, puis sur **Fury's Addons**. Sous **Fury's Inventory Toolset**, vous pouvez définir une touche pour ouvrir ou fermer le résumé, la fenêtre de copie et la fenêtre d'inventaire. Aucune n'a de touche au départ.

## Ce qu'il liste

- **Chaque personnage :** ses sacs, l'équipement qu'il porte, l'équipement de son compagnon, et sa monnaie (or, points d'Alliance, Tel Var, bons d'ordre).
- **Tout votre compte :** la banque, le sac d'artisanat, la monnaie en banque, et la monnaie partagée par le compte, comme les cristaux de transmutation et les clés des Indomptables.
- **Stockage de maison :** chaque coffre, par son nom ou son surnom, et le **Garde-meubles**.
- **Meubles placés :** comptés par maison, pour les maisons que vous possédez.

Un même objet au même endroit est additionné. Les exemplaires volés ont leur propre ligne.

## Quand il lit

- Quand vous vous connectez, et un instant après chaque changement dans vos sacs, votre banque ou votre sac d'artisanat.
- Stockage de maison et Garde-meubles : quand vous les ouvrez et les fermez.
- Meubles placés : quand vous entrez dans une maison que vous possédez, et après avoir placé ou ramassé des meubles dans celle-ci.
- Vos autres personnages ne se mettent à jour que quand vous vous connectez sur eux.
- Quelque chose vous a échappé ? La liste **Reste à lire** du résumé vous dit ce qui manque et comment l'ajouter. Elle disparaît quand il ne reste rien.

## Le résumé

Tapez `/fledger`. C'est une seule longue page. Faites défiler vers le bas pour tout voir.

- **Compte (en haut à gauche) :** apparaît quand plus d'un compte a été lu sur ce PC. Choisissez **Tous les comptes** pour tout additionner, ou un compte par son nom. La page retient votre choix. Elle commence par le compte auquel vous êtes connecté. Un autre compte montre ce qu'il avait la dernière fois que vous y avez joué. En mode furtif, les comptes que vous cachez sont absents de la liste et des totaux.
- **Recherche (en haut à droite) :** tapez une partie d'un nom d'objet ou d'ensemble. La page montre chaque résultat, combien vous en possédez, et où, sur chaque personnage et chaque compte. Videz la case pour revenir. Dans le chat, `/fledger find dreugh wax` fait de même.
- **Tuiles :** total des objets, objets différents, piles, or, ce que le tout rapporte chez un marchand (valeur marchand) et personnages lus. Les petits nombres montrent l'évolution depuis hier.
- **Monnaies :** chaque sorte de monnaie sur vos personnages et en banque, avec le total et de combien elle a changé aujourd'hui et sur les 7 derniers jours. La monnaie partagée par tout le compte compte comme banque.
- **Or au fil du temps :** une barre pour chaque jour enregistré, jusqu'à 120 jours.
- **Où ça se trouve :** objets, piles et valeur pour chaque lieu : personnages, compagnons, banque, sac d'artisanat, stockage de maison, Garde-meubles et meubles placés.
- **Place restante :** emplacements utilisés et libres dans la banque, chaque coffre et le Garde-meubles. Presque plein s'affiche en ambre, plein en rose. Les emplacements de sac libres de chaque personnage se trouvent dans la liste Personnages.
- **Par type d'objet** et **Par qualité :** combien vous possédez de chaque sorte.
- **Les plus possédés :** vos 25 objets principaux, et où vous les gardez.
- **Piles réparties :** le même objet gardé à plusieurs endroits, et combien à chacun. Pratique pour faire du rangement.
- **Équipement par ensemble :** vos ensembles par nombre de pièces, et qui les détient.
- **Personnages :** ce que chacun transporte et porte, son or, et quand il a été lu pour la dernière fois. Les personnages pas encore lus sont listés aussi.

Les nombres verts ont augmenté. Les nombres roses ont baissé. L'or s'affiche en doré avec l'icône de pièce.

**À propos des colonnes d'évolution :** l'addon enregistre vos totaux une fois par jour (quand vous vous déconnectez, rechargez, changez de zone ou ouvrez le résumé). Les nombres d'évolution commencent donc à votre deuxième jour. S'il n'y a pas de total enregistré d'exactement hier ou d'il y a 7 jours, l'en-tête montre la date à laquelle il compare. Les totaux enregistrés sont gardés 120 jours.

## Infobulles d'objet

Activez **Afficher ce que je possède dans les infobulles d'objet** (réglages d'Inventory Toolset > Infobulles d'inventaire, ou dans le guide Commencer ici). Puis posez la souris sur n'importe quel objet. Vous verrez une ligne comme « Vous en possédez 412 : Banque 200, Sac d'artisanat 212 ». Elle compte chaque personnage et chaque compte que l'addon a lus.

Activez aussi **Une ligne par lieu**, et chaque lieu a sa propre ligne avec une petite icône (sac, porté, banque, sac d'artisanat, maison) et son compte. Jusqu'à 10 lieux.

## La fenêtre d'inventaire

Une liste de chaque objet que vous possédez sur chaque compte, avec des filtres. Elle peut se placer à côté du sac, de la banque, de la banque de guilde et du stockage de maison. Chacun est désactivé au départ : activez-les dans les réglages d'Inventory Toolset > Fenêtre d'inventaire. Ou ouvrez-la seule avec `/fledger window` ou une touche.

Mode d'emploi :

1. Choisissez un **Compte** et un **Lieu** en haut (sac, porté, compagnon, banque, sac d'artisanat, stockage, Garde-meubles, placé).
2. Cliquez sur un **bouton de type**, comme les onglets du sac du jeu. Un clic choisit un type. Ctrl+clic en ajoute ou en retire un.
3. Affinez avec **Emplacement**, **Poids**, **Qualité** et **Trait**. Chaque liste accepte plusieurs choix. Les choix dans une liste signifient « l'un de ceux-ci ». Les listes ensemble signifient « tous ceux-ci ». Ainsi Tête + Épaules, Lourde, Légendaire ne montre que les casques et épaulières lourds dorés.
4. Tapez dans **Recherche** pour chercher par nom, ou par nom d'ensemble seulement.
5. La ligne **Affichage :** dit ce qui est filtré. **Effacer** remet tout à zéro.

En plus :

- Posez la souris sur une ligne pour voir l'objet. Double-cliquez dessus pour le lier dans le chat. Clic droit pour le lier, n'afficher que cet objet, ou afficher tout son ensemble.
- Posez la souris sur la pièce, ou cliquez dessus, pour voir chaque sorte de monnaie sur tous les comptes et l'or par compte. Cochez des comptes dans le filtre des comptes pour ne compter que ceux-là. Posez-la sur le sac pour la place dans le sac et la banque.
- Faites glisser le titre pour déplacer la fenêtre. Faites glisser un bord ou un coin pour la redimensionner. À côté du sac et seule, elle retient chaque fois sa propre position. **Réinitialiser position et taille** dans les réglages la remet en place.

**Banques de guilde (facultatif) :** activez réglages d'Inventory Toolset > Fenêtre d'inventaire > **Lire les banques de guilde**. Puis ouvrez une fois la banque de chaque guilde. Les banques de guilde apparaissent dans la liste Lieu. Elles sont tenues à part de ce que vous possédez : les infobulles d'objet listent chaque banque de guilde sur sa propre ligne, et le résumé, la Recherche et le fichier Excel les laissent de côté.

## Valeur de marché (facultatif)

Ce que vos objets rapporteraient en les vendant à d'autres joueurs. Activez-la dans les réglages d'Inventory Toolset > Valeur de marché, et choisissez d'où viennent les prix sous **Source des prix**. Seuls les addons de prix que vous avez activés sont listés.

- **Résumé :** une tuile Valeur de marché à côté de Valeur marchand, et une colonne Valeur de marché dans Où ça se trouve, Par type d'objet et Par qualité. La ligne du sac d'artisanat vous dit combien valent vos matériaux d'artisanat.
- **Fenêtre d'inventaire :** une colonne Valeur que vous pouvez trier, et la valeur totale de ce que les filtres montrent. Un second interrupteur dans le même cadre masque la colonne.
- **Quel prix :** la moyenne des ventes de Tamriel Trade Centre, ou son prix suggéré pour les objets sans vente récente. Master Merchant et Arkadius' Trade Tools donnent leur prix de vente moyen.
- **Ce qui compte :** seulement les objets qui ne sont ni liés ni volés. Les objets des banques de guilde ne comptent jamais.
- **Pas de prix :** les objets sans prix affichent « pas de prix » et ne sont pas comptés dans les totaux. Le résumé et la fenêtre disent combien il y en a.
- **Prix anciens :** quand les prix de Tamriel Trade Centre ont plus de 2 jours, le résumé et la fenêtre vous le disent. Lancez le TTC Client pour les mettre à jour.
- **Léger pour votre jeu :** les prix ne sont cherchés que pendant que le résumé ou la fenêtre est ouvert, quelques-uns à la fois, jamais en combat, à un atelier d'artisanat ou juste après un déplacement d'objets.

## L'envoyer dans Excel

**La façon rapide (en jeu) :**

1. Cliquez sur **Exporter / Copier** dans le résumé, ou tapez `/fledger copy`. La fenêtre de copie s'ouvre.
2. Utilisez **Liste** pour la limiter à ce compte, à un personnage ou à une sorte de lieu, et **Type** pour un seul type d'objet, si vous le souhaitez.
3. Cliquez sur **Tout sélectionner**, appuyez sur Ctrl+C, puis collez dans Excel.

Les grandes listes sont découpées en pages. Collez chaque page sous la précédente. La fenêtre de copie laisse de côté la colonne Item Link pour garder des pages petites. Les colonnes sont séparées par des tabulations (affichées à l'écran comme des marques |). Vous pouvez choisir des virgules à la place dans les réglages.

**Le fichier complet (Windows) :**

1. En jeu, cliquez sur **Préparer le fichier Excel** dans le résumé ou dans les réglages, ou tapez `/fledger export`. Il construit la liste et demande avant de recharger l'interface, car le jeu n'enregistre que lors d'un rechargement ou d'une déconnexion.
2. Téléchargez une fois [Fury's Tools](https://toolset.furyous.me/windows-tools/), un seul programme Windows gratuit pour tous les addons de Fury : cliquez sur **Obtenir Fury's Tools** dans les réglages, ou tapez `/fledger tools`. Le jeu demande avant d'ouvrir votre navigateur. Lancez-le et activez **Inventory Toolset**. C'est un téléchargement à part, car les zip d'addons ESOUI ne peuvent contenir que des fichiers d'addon.
3. Cliquez sur **Export to Excel** sous Inventory Toolset. Il écrit `ESO Inventory <date time>.csv` sur votre Bureau et l'ouvre.

Refaites l'étape 1 chaque fois que vous voulez un fichier à jour. La liste ne reste dans le fichier enregistré qu'un jour, pour que le fichier reste petit.

Pour ce fichier, Fury's Tools lit seulement le fichier enregistré de l'addon et écrit un seul fichier CSV sur votre Bureau. Il ne touche pas aux fichiers du jeu. [Son code source](https://github.com/AlbertHoffpauir/FurysAddonTestBench/tree/main/FurysTools) est sur GitHub.

**Colonnes :** Account, Character, Location, Container, Item, Qty, Quality, Item Type, Sub Type, Equip Slot, Armor/Weapon, Trait, Set, Style, Level, CP, Bound, Stolen, Crafted, Vendor Value (each), Vendor Value (total), Item ID, Scanned, Item Link.

## Réglages

Ouvrez-les avec l'engrenage du résumé ou de la fenêtre de copie, ou Réglages > Extensions > Fury's Inventory Toolset, ou `/fledger settings`. Chaque fonction a son propre cadre. Cliquez sur un cadre pour l'ouvrir.

- **Fenêtre de copie :** tabulation ou virgule entre les colonnes, et un bouton pour l'ouvrir.
- **Infobulles d'inventaire :** la ligne « Vous en possédez », et une ligne par lieu.
- **Fenêtre d'inventaire :** à côté du sac, de la banque, de la banque de guilde et du stockage de maison, lire les banques de guilde, l'ouvrir, et réinitialiser sa position et sa taille.
- **Valeur de marché :** l'activer, choisir d'où viennent les prix, et la colonne Valeur.
- **Lecture :** relire maintenant ce personnage et votre stockage.
- **Outils Windows :** préparer le fichier Excel et obtenir les outils.
- **Messages du chat :** combien de lignes de chat les addons de Fury affichent : Tout, Important seulement, ou Aucun.
- **Thème :** le thème de Fury (bleu marine et violet) ou le thème ESO (l'apparence du jeu). Il vaut pour tous les addons de Fury à la fois et s'affiche après un rechargement.
- **Tuiles du Command Center :** seulement si Fury's Command Center est installé. À partir de combien d'emplacements libres la place est dite faible, et quels matériaux garder en stock.

## Commandes

Les anciens noms (`/ledger`, `/ledgersettings`) fonctionnent toujours.

- `/fledger`, `/finv` ouvrir le résumé
- `/fledger start` le guide Commencer ici
- `/fledger guide` comment fonctionne l'addon, sur une seule page
- `/fledger window` la fenêtre d'inventaire (aussi `/fledger inv`)
- `/fledger find <words>` où se trouve un objet ou un ensemble, sur chaque personnage et chaque compte
- `/fledger copy` la fenêtre de copie
- `/fledger export` préparer le fichier Excel complet (demande avant de recharger)
- `/fledger scan` relire tout ce qui est lisible à cet instant
- `/fledger chars` les personnages lus jusqu'ici, et ceux qui manquent encore
- `/fledger forget <name>` retirer un personnage supprimé
- `/fledger sep tab` ou `comma` ce qui sépare les colonnes dans la fenêtre de copie
- `/fledger settings` la page des réglages
- `/fledger tools` la page de téléchargement de Fury's Tools

## Questions

**Il manque un objet.** Regardez **Reste à lire** dans le résumé. L'addon ne peut lister que les lieux qu'il a vus. Connectez-vous sur ce personnage, ou ouvrez une fois ce coffre.

**J'ai supprimé un personnage, mais il est toujours listé.** Tapez `/fledger forget` suivi de son nom.

**Mes autres comptes apparaissent-ils ?** Oui. Chaque compte qui joue sur ce PC enregistre dans le même fichier. Chacun apparaît après s'être connecté une fois avec l'addon activé. NA et EU sont tenus à part.

**Vous jouez avec deux fenêtres de jeu à la fois ?** Chaque fenêtre écrit sa propre copie du fichier enregistré quand elle se déconnecte ou recharge, donc celle qui enregistre en dernier l'emporte. Laissez une fenêtre se déconnecter avant que l'autre se connecte.

**Est-ce que ça fonctionne dans ma langue ?** Oui. Les noms d'objets, les qualités et les types viennent du jeu dans votre langue. Les en-têtes de colonnes sont en anglais.

## Facultatif : Fury's Command Center

Avec [Fury's Command Center](https://www.esoui.com/downloads/info5131.html) installé, cet addon ajoute des tuiles à la bande du Command Center et une carte à sa fenêtre : peu de place dans le sac ou la banque, matériaux en baisse, or sur tous les personnages, et mises en vente en boutique de guilde bientôt finies. Réglez-les dans les réglages d'Inventory Toolset > Tuiles du Command Center : à partir de combien d'emplacements libres la place est jugée faible, et quels matériaux garder en stock.

## Données enregistrées

`SavedVariables\FurysInventoryLedger.lua`. Un seul fichier pour tout votre PC, tenu à part par compte et par mégaserveur. Rien ne quitte votre PC.

## Plus de Fury

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html) : alignez vos autres comptes de ce PC sur votre compte principal : réglages, touches, réglages d'addons et builds.
- [Fury's Addon Test Bench](https://www.esoui.com/downloads/info5329-FurysAddonTestBench.html) (alpha) : pour les auteurs d'addons et les curieux : quel addon provoque des erreurs, et lequel coûte du temps.
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html) : plus de builds que l'arsenal n'a d'emplacements : des variations illimitées de compétences, barres, attributs, équipement et points de champion, chargées avec une liste de contrôle pas à pas.
- [Fury's Character Toolset](https://www.esoui.com/downloads/info5078.html) : chaque personnage sur un seul tableau : lignes de compétences, artisanat, recherche, commandes quotidiennes, bourse et équipement.
- [Fury's Command Center](https://www.esoui.com/downloads/info5131.html) : une petite bande de compteurs en direct venant de tous vos addons Fury (candidatures, alertes de banque, commandes, place dans le sac et plus), et une fenêtre avec une carte pour chacun.
- [Fury's DPS Toolset](https://www.esoui.com/downloads/info5271-FurysDPSToolset.html) (bêta) : pour les DPS : une barre de rotation qui montre votre prochaine compétence, une relecture de votre rotation après chaque combat, et deux feuilles qui disent quoi corriger en premier.
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html) : la boîte à outils d'un officier : alertes de banque, rapports sur les membres et l'inactivité, totaux hebdomadaires du marchand, tombolas, inscriptions aux événements et recrutement.
- [Fury's Healer Toolset](https://www.esoui.com/downloads/info5265.html) (bêta) : pour les soigneurs : les bonus de groupe d'un coup d'œil, des alertes pour ce dont le groupe a besoin, et une analyse de chaque combat et de chaque mort.
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html) : un addon plein de petites aides : des corvées faites pour vous, des alertes à temps, moins de fenêtres de confirmation, vos propres barres et fenêtres, et un chat qui a de la mémoire.
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html) : pour les tanks : un avertissement quand votre cible n'est pas provoquée, une liste de provocations avec minuteurs, une jauge, votre atténuation face aux plafonds, et un bilan complet de chaque combat enregistré.

Tous gratuits sur ESOUI et dans Minion.

<!-- md-only -->
## Téléchargements

- L'addon : [ESOUI](https://www.esoui.com/downloads/info5099.html) ou Minion.
- L'export Excel : [Fury's Tools](https://toolset.furyous.me/windows-tools/), un programme Windows gratuit pour tous les addons Fury.

## Licence

Licence : libre d'utilisation et de partage à des fins non commerciales sous la [PolyForm Noncommercial License 1.0.0](LICENSE). La vente, ou toute autre utilisation commerciale, nécessite une licence séparée de ma part : ouvrez une issue ici sur GitHub ou envoyez-moi un message privé sur ESOUI.

## Disclaimer

This Add-on is not created by, affiliated with or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.
