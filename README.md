# Ghost Admin

Jeu 2D en pixel art, en réseau local, dans l'esprit d'Among Us. Quatre joueurs travaillent dans un service informatique : trois **informaticiens** réalisent des quêtes (des mini-jeux sur des bureaux), tandis qu'un **pirate** caché les sabote et peut lancer une attaque DDoS. Les joueurs votent pour éjecter un suspect. Une partie dure environ 5 minutes : briefing de 40 s, 3 minutes de jeu, votes et résultat.

| | |
|---|---|
| **Projet** | CEJEF, Division technique, 2026 |
| **Développeurs** | Meïsson, Kabron, Brazil |
| **Personnages** | Planches « Nuclear Leak » de Dani Maccari |
| **Documentation** | [Wiki du projet](https://github.com/divtec-cejef/2026-TTI-PO-GhostAdmin/wiki) |

---

## Sommaire

1. [Technologies](#1-technologies)
2. [Démarrage rapide](#2-démarrage-rapide)
3. [Documentation](#3-documentation)
4. [Scènes, prefabs et objets à configurer](#4-scènes-prefabs-et-objets-à-configurer)
5. [Architecture réseau](#5-architecture-réseau)
6. [Déroulement d'une partie](#6-déroulement-dune-partie)
7. [Scripts](#7-scripts)
8. [Réglages principaux](#8-réglages-principaux)
9. [Ressources](#9-ressources)
10. [Étendre le jeu](#10-étendre-le-jeu)
11. [Points d'attention et limites connues](#11-points-dattention-et-limites-connues)

---

## 1. Technologies

| Élément | Utilisation |
|---|---|
| Unity 6 | Moteur de jeu (2D, uGUI) |
| C# | Ensemble des scripts |
| Mirror | Réseau : `NetworkRoomManager`, `SyncVar`, `Command`, `TargetRpc`, `ClientRpc` |
| Input System | Clavier et souris (`Keyboard.current`, `PlayerInput`, `InputSystemUIInputModule`) |
| Cinemachine 3 | Caméra de suivi du joueur (`CinemachineCamera`) |
| TextMeshPro | Affichage des textes |
| Tilemaps | Sols et murs (champ de vision, minimap) |

## 2. Démarrage rapide

1. Cloner le dépôt et ouvrir le projet dans Unity Hub avec la même version d'Unity 6. Les paquets se réinstallent automatiquement.
2. Dans **File → Build Profiles**, vérifier la présence des scènes `MainMenu`, `Salon` et `Main`, dans cet ordre.
3. Placer les ressources (voir [section 9](#9-ressources)).
4. Lancer la scène `MainMenu`, puis cliquer sur **Créer un salon**.

**Test sur un seul poste** : sur le NetworkManager, régler *Min Players* à 1 et *Durée Briefing* à 5 ; sur `MainMenuUI`, cocher *Hôte Joue Aussi*. Avec un seul joueur, aucun pirate n'est désigné (mode test). Pour tester à plusieurs sur un même poste, lancer un build à côté de l'éditeur ou utiliser ParrelSync.

**Utilisation en conditions réelles** (5 postes sur le même réseau) :

- **Poste hôte** : *Créer un salon*. L'écran affiche l'adresse IP à communiquer aux joueurs. L'hôte ne joue pas : il fait tourner la partie et l'affiche en mode spectateur.
- **4 postes joueurs** : saisir l'adresse IP de l'hôte, cliquer sur *Rejoindre*, choisir une couleur, puis *PRÊT*. La partie démarre automatiquement.

## 3. Documentation

La documentation complète se trouve dans le [wiki du projet](https://github.com/divtec-cejef/2026-TTI-PO-GhostAdmin/wiki).

| Page | Contenu |
|---|---|
| [Documentation technique](https://github.com/divtec-cejef/2026-TTI-PO-GhostAdmin/wiki/Documentation-technique) | Architecture, réseau, rôle de chaque script, réglages, extension du jeu |
| [Installation des postes](https://github.com/divtec-cejef/2026-TTI-PO-GhostAdmin/wiki/Installation-des-postes) | Build Unity, installation sur les 5 postes, réglages Windows, test |
| [Mise en place d'une partie](https://github.com/divtec-cejef/2026-TTI-PO-GhostAdmin/wiki/Mise-en-place-d-une-partie) | Lancement d'une partie le jour de l'événement, résolution des problèmes |
| [Présentation du stand](https://github.com/divtec-cejef/2026-TTI-PO-GhostAdmin/wiki/Presentation-du-stand) | Présentation du projet aux visiteurs |

Le projet compte 46 scripts (environ 11 600 lignes). Chaque fichier commence par un commentaire qui indique où placer le script et quel est son rôle.

## 4. Scènes, prefabs et objets à configurer

### Scènes

| Scène | Rôle Mirror | Contenu |
|---|---|---|
| `MainMenu` | Offline Scene | Objet **NetworkManager** (`GhostAdminNetworkManager` + transport), menu (`MainMenuUI`) |
| `Salon` | Online Scene et Room Scene | `LobbyUI` (construit l'écran du salon par code) |
| `Main` | Gameplay Scene | Carte, objet **GameState**, bureaux, bouton rouge, routeur, évents, Canvas des panneaux de mission, `BriefingUI` |

### NetworkManager (`GhostAdminNetworkManager`)

- Offline Scene = `MainMenu` · Online Scene = `Salon` · Room Scene = `Salon` · Gameplay Scene = `Main`
- Room Player Prefab = `RoomPlayer` · Player Prefab = `player1` · Show Room GUI = décoché

### Prefabs et objets réseau

| Objet | Composants |
|---|---|
| Prefab `RoomPlayer` | `NetworkIdentity`, `GhostAdminRoomPlayer` |
| Prefab `player1` | `NetworkIdentity`, `NetworkTransform`, `Rigidbody2D`, `SpriteRenderer`, `Animator`, `PlayerInput`, `Player`, `PlayerRole`, `PlayerQuests`, `PlayerIdentity`, `PlayerInteraction` (`CharacterSkin` et `VentAnimation` sont ajoutés par code) |
| Objet de scène `GameState` (dans `Main`) | `NetworkIdentity`, `MatchFlow`, `QuestProgress` |

### Objets de la carte (scène `Main`)

| Objet | Script | Paramètres |
|---|---|---|
| Bureau à quête | `Interactable` | *Quest Panel*, *Sabotage Panel*, *Quest Title* (*Quest Id* = 0 : attribution automatique) |
| Bouton rouge | `MeetingButton` | Aucun paramètre obligatoire |
| Routeur | `Routeur` | Aucun paramètre obligatoire |
| Évent | `Vent` | Aucun : les évents voisins sont détectés automatiquement |
| `MinimapBounds` (optionnel) | `BoxCollider2D` | Définit la zone de la carte (minimap, vue de l'hôte) |

### Panneaux de mission (Canvas de `Main`, désactivés au départ)

| Panneau | Script | Version sabotage |
|---|---|---|
| `PanelMissionFichier` | `MissionCorbeille` (+ `MissionBridge`) | `PanelMissionFichierSabotage` : `SabotageCorbeille` (+ `SabotageBridge`) |
| `PanelMissionRobot` | `MissionRobot` | Même script, option *Mode Sabotage* cochée |
| `PanelMissionCables` | `MissionCables` | Même script, option *Mode Sabotage* cochée |
| `PanelMissionMotDePasse` | `MissionMotDePasse` | Même script, option *Mode Sabotage* cochée |

`BoutonFermerMission` se place sur la croix de fermeture d'un panneau (ou sur le panneau lui-même si la croix fait partie de l'image).

## 5. Architecture réseau

```
                 ┌──────────────────────────────────────────┐
                 │ POSTE HÔTE  (StartHost, sans personnage) │
                 │  Serveur : autorité sur la partie        │
                 │   GhostAdminNetworkManager, MatchFlow,   │
                 │   QuestProgress                          │
                 │  Client spectateur : ServeurUI           │
                 └──────────────────┬───────────────────────┘
         Command (actions) ↑        │        ↓ SyncVar / Rpc (état, décisions)
          ┌──────────────┬──────────┴───┬──────────────┐
     Poste joueur 1  Poste joueur 2  Poste joueur 3  Poste joueur 4
```

- **Autorité serveur.** Un client ne modifie jamais directement l'état de la partie : il envoie une `[Command]`, le serveur la vérifie (rôle, phase, temps de recharge), puis met à jour une `SyncVar` ou appelle un `Rpc`.
- **Confidentialité des rôles.** Le rôle n'est jamais une `SyncVar`. Seul le serveur le connaît (`PlayerRole.ServerRole`) et il l'envoie uniquement au joueur concerné par `TargetRpc` (`MyRole`). Les quêtes d'un joueur ne sont connues que de lui ; `QuestProgress` ne publie que des totaux et la liste des bureaux déjà réalisés.
- **Synchronisation du temps.** Les heures sont exprimées en `NetworkTime.time`. `MatchFlow` publie les heures de fin (`finPartie`, `finVote`, `finDDoS`…) et chaque client calcule le temps restant.
- **Hôte spectateur.** `MainMenuUI.OnHost()` définit `autoCreatePlayer = false`, puis appelle `StartHost()` : l'hôte reçoit l'ensemble des informations (hooks de `SyncVar`, animations, `ClientRpc`) sans disposer de personnage. `maxConnections` vaut le nombre de joueurs + 1, car la connexion locale de l'hôte est comptée. L'option *Hôte Joue Aussi* de `MainMenuUI` rétablit le mode où l'hôte participe à la partie.
- **Connexion en cours de partie** : impossible, `NetworkRoomManager` refuse toute connexion en dehors du salon.

| Mécanisme | Sens | Exemples |
|---|---|---|
| `[SyncVar]` | Serveur → tous | `MatchFlow.phase`, `PlayerIdentity.nom/elimine/dansEvent`, `QuestProgress.done/total` |
| `[Command]` | Client → serveur | `PlayerQuests.CmdCompleteQuest`, `CmdSabotage`, vote, évent, couleur du salon |
| `[TargetRpc]` | Serveur → un client | Rôle, liste des quêtes, résultat d'un sabotage |
| `[ClientRpc]` | Serveur → tous | `MatchFlow.RpcReseauRetabli`, `RpcQuetesPerdues` |

## 6. Déroulement d'une partie

```
Salon ──(tous PRÊT)──▶ Briefing 40 s ──▶ Partie 3:00 ──▶ Vote final ──▶ Résultat 12 s ──▶ Salon
                                           │   ▲
                              bouton rouge ▼   │ reprise
                                    Réunion d'urgence (vote)
```

1. Lorsque tous les joueurs sont prêts, `GhostAdminNetworkManager.OnRoomServerPlayersReady()` charge la scène `Main`. `OnRoomServerSceneLoadedForPlayer()` transmet le pseudo, le numéro et la couleur à `PlayerIdentity.ServerInit()`.
2. Chaque client signale la fin du chargement (`PlayerRole.CmdLoaded` → `ServerPlayerLoaded`). Lorsque tous sont prêts, `TryAssignRoles()` désigne un pirate, envoie les rôles (`TargetRpc`, qui ouvre le briefing), puis `AssignQuests()` attribue 3 quêtes à chaque informaticien.
3. À la fin du briefing, `PlayerRole.matchStarted` passe à `true` et `MatchFlow` entre dans la phase `Partie`.
4. Pendant la partie, le serveur valide les quêtes, les sabotages (`ServerTrySabotage`), les réunions et les attaques DDoS.
5. À 0:00, ou lorsque la barre des quêtes est pleine : vote final, affichage du résultat (révélation du pirate), puis retour au salon (`ServerRetourSalon`).

**Conditions de victoire.** Informaticiens : barre des quêtes pleine ou pirate éjecté. Pirate : chrono à 0:00, deux innocents éjectés, ou un seul informaticien restant face à lui.

**Attaque DDoS** (pirate, touche F) : pendant 45 s, les quêtes et les réunions sont bloquées. Un informaticien doit redémarrer le routeur (`Routeur` / `HackReseauUI` → `PanneauRouteur` → `MatchFlow`). Sans réparation, `ServerReinitialiserQuetes()` remet toutes les quêtes à zéro.

## 7. Scripts

Légende de la colonne « Emplacement » : « Code » signifie que le composant est créé automatiquement par un autre script et n'a pas à être placé dans une scène ; « Statique » désigne une classe utilitaire.

### Réseau et salon

| Script | Emplacement | Rôle |
|---|---|---|
| `GhostAdminNetworkManager` | Scène `MainMenu` | Lance la partie, désigne le pirate, distribue et valide les quêtes et les sabotages, met à jour la barre |
| `GhostAdminRoomPlayer` | Prefab `RoomPlayer` | Pseudo, couleur et état PRÊT dans le salon |
| `MainMenuUI` | Scène `MainMenu` | *Créer un salon* (hôte spectateur) et *Rejoindre* (adresse IP) |
| `LobbyUI` | Scène `Salon` | Création de l'écran du salon (inactif sur le poste hôte) |
| `LobbyScreenUI` | Code | Écran du salon : cartes des joueurs, couleurs, PRÊT, QUITTER, fond animé |
| `LobbyPlayersUI`, `CharacterSelectUI` | Code | Ancienne interface du salon (option *Nouveau Salon* décochée) |
| `ServeurUI` | Code | Écran du poste hôte : adresse IP, joueurs, état, vue spectateur (Tab, flèches, Espace), arrêt du serveur |

### Joueur

| Script | Emplacement | Rôle |
|---|---|---|
| `Player` | Prefab `player1` | Déplacement, animation de marche synchronisée, caméra |
| `PlayerRole` | Prefab `player1` | Rôle secret (serveur et propriétaire), début de partie |
| `PlayerIdentity` | Prefab `player1` | Pseudo, couleur, état éjecté (fantôme), présence dans un évent, nom affiché, vote |
| `PlayerQuests` | Prefab `player1` | Quêtes du joueur, validation et sabotage côté serveur |
| `PlayerInteraction` | Prefab `player1` | Détection des objets à portée et touche E : mission, sabotage, bouton rouge, évents |
| `CharacterSkin` | Code | Application de la planche de couleur sur l'animation |
| `VentAnimation` | Code | Animation d'entrée et de sortie d'évent |
| `ChampDeVision` | Code | Obscurité autour du joueur et derrière les murs |
| `Skins` | Statique | Liste des 12 couleurs et des planches associées |

### Partie

| Script | Emplacement | Rôle |
|---|---|---|
| `MatchFlow` | GameState (`Main`) | Phases, chrono, votes, réunions, DDoS, victoire et réglages de durée |
| `QuestProgress` | GameState (`Main`) | Barre commune, bureaux réalisés, graine de répartition des mini-jeux |
| `MatchHUD` | Code | Chrono, écran de vote, écran de résultat |
| `BriefingUI` | Scène `Main` | Ouverture du briefing ; textes de chaque rôle réglables dans l'inspecteur |
| `BriefingEcran` | Code | Écran de briefing |

### Carte

| Script | Emplacement | Rôle |
|---|---|---|
| `Interactable` | Chaque bureau | Une quête : numéro, panneaux, contour, indicateur « E » |
| `MeetingButton` | Bouton rouge | Réunion d'urgence |
| `Routeur` | Routeur | Contour et indicateur « E » pendant une attaque DDoS |
| `Vent` | Chaque évent | Déplacement du pirate d'évent en évent |
| `ObjetDeCarte` | Statique | Zone d'approche, indicateur « E », contour |

### Quêtes et mini-jeux

| Script | Emplacement | Rôle |
|---|---|---|
| `QuestSession` | Statique | Ouverture et fermeture d'un panneau chez le joueur local, blocage des déplacements |
| `MissionBridge` | Panneau de mission | `Reussite()` valide la quête auprès du serveur |
| `SabotageBridge` | Panneau de sabotage | `Reussite()` / `Valider()` transmet le sabotage au serveur |
| `BoutonFermerMission` | Croix d'un panneau | Fermeture sans validation |
| `MissionCorbeille` | `PanelMissionFichier` | Tri de 8 fichiers dont 4 dangereux ; contient la classe `FenetreDemo` |
| `FichierGlissable`, `CorbeilleZone` | Code | Fichier déplaçable et zone de dépôt de la corbeille |
| `SabotageCorbeille` | `PanelMissionFichierSabotage` | Sabotage en un clic : 3 virus ressortent de la corbeille |
| `MissionRobot` | `PanelMissionRobot` | Programmation d'un robot (avec mode sabotage) |
| `MissionCables` | `PanelMissionCables` | Branchement de 4 câbles (avec mode sabotage) |
| `MissionMotDePasse` | `PanelMissionMotDePasse` | Création d'un mot de passe fort (avec mode sabotage) |
| `PanneauRouteur` | Code | Console du routeur : extinction, attente, redémarrage |

### Interface, aide et sons

| Script | Emplacement | Rôle |
|---|---|---|
| `QuestArrows` | Code | Contours et repères hors écran (quêtes, sabotages, routeur) |
| `QuestBar` | Code | Barre des quêtes commune |
| `Minimap` | Code | Minimap et carte agrandie (touche TAB) |
| `HackReseauUI` | Code | Bouton et touche F du pirate, bandeau « RÉSEAU SATURÉ », interaction avec le routeur |
| `GuideAide` | Code | Guide des mini-jeux (touche H). API : `GuideAide.Dire(titre, texte)`, `GuideAide.Taire()` |
| `AideQuete` | Panneau (optionnel) | Texte du guide propre à un panneau |
| `Sons` | Code | Effets sonores et musique. API : `Sons.Jouer("nom")` |

## 8. Réglages principaux

Les réglages se font dans l'inspecteur. Valeurs par défaut :

| Composant | Champ | Valeur par défaut |
|---|---|---|
| `GhostAdminNetworkManager` | Durée Briefing / Quests Per Player / Recharge Sabotage | 40 s / 3 / 0 s |
| | Éviter Répétition / Fantômes Font Leurs Quêtes | oui / oui |
| `MatchFlow` | Durée Partie / Réflexion / Vote / Résultat / Résultat Réunion | 180 / 15 / 45 / 12 / 6 s |
| | Quêtes Terminées | Vote final puis victoire des informaticiens |
| | Innocents Éjectés Pour Victoire Pirate / Informaticiens Restants | 2 / 1 |
| | Réunions Par Joueur / Cooldown | 1 / 20 s |
| | DDoS : Durée / Recharge / Premier / Réparation | 45 / 20 / 20 / 3 s |
| `MainMenuUI` | Hôte Joue Aussi / Nombre De Joueurs | non / 4 |
| `LobbyUI` | Nouveau Salon / Nombre De Places | oui / 4 |
| `MissionCorbeille` | Fichiers / Corrompus / Style Démo | 8 / 4 / oui |
| `SabotageCorbeille` | Nombre Virus | 3 |
| `Player` | Speed | 3 |
| `ChampDeVision` (constantes) | RayonVision / RayonVisionPirate | 7 / 9 |

**Touches** : `PlayerInteraction.toucheInteraction` (E), `HackReseauUI.ToucheHack` (F), `Minimap.ToucheAgrandir` (TAB), `GuideAide.ToucheMasquer` (H). Déplacement : W A S D ou flèches (Input Actions du `PlayerInput`).

## 9. Ressources

| Dossier | Contenu | En cas d'absence |
|---|---|---|
| `Assets/Resources/Personnages/` | Planches `character_20x20_<couleur>.png` (Filter Mode = Point, Compression = None) | La couleur est ignorée |
| `Assets/Resources/Sons/` | 23 fichiers `.wav` : `musique`, `pas`, `ouvrir`, `fermer`, `blip`, `erreur`, `quete_ok`, `quete_perdue`, `sabotage`, `branche`, `coffre`, `hack`, `alarme_ddos`, `reseau_ok`, `event`, `bouton_rouge`, `vote_debut`, `vote_clic`, `tic`, `ejection`, `revelation`, `victoire`, `defaite` | Le son est ignoré |

## 10. Étendre le jeu

**Ajouter un bureau à quête** : placer le sprite dans la scène `Main` et lui ajouter un composant `Interactable` (*Quest Id* = 0). Si les panneaux restent vides, ceux du premier bureau configuré sont utilisés.

**Ajouter un mini-jeu** :

1. Créer un `Panel` désactivé dans le Canvas de `Main` et construire le mini-jeu dans `OnEnable()` (modèle : `MissionCables`).
2. En cas de réussite, appeler `MissionBridge.Reussite()` ; pour abandonner, `MissionBridge.Abandon()` (la touche Échap le fait déjà).
3. Pour la version pirate (option *Mode Sabotage* ou second panneau), appeler `SabotageBridge.Reussite()`.
4. Ajouter `MissionBridge` et `SabotageBridge` sur les panneaux, ou les ajouter par code (voir `MissionCables`).
5. Relier les panneaux à des `Interactable`. Pour le texte du guide, compléter `GuideAide` ou ajouter un `AideQuete` sur le panneau.

**Ajouter une action réseau** : `[Command]` sur un composant du joueur → vérification côté serveur → mise à jour d'une `SyncVar` ou appel d'un `Rpc`.

**Ajouter une couleur de personnage** : placer la planche PNG dans `Resources/Personnages/` et ajouter une entrée dans `Skins.Liste`.

## 11. Points d'attention et limites connues

- **Valeurs sérialisées** : modifier une valeur par défaut dans le code ne modifie pas un composant déjà placé dans une scène ou un prefab. Il faut changer la valeur dans l'inspecteur, utiliser *Reset* sur le composant, ou renommer le champ.
- **Interfaces construites par code** : la plupart des écrans n'existent pas dans les scènes. Leur construction se trouve dans les méthodes `Ensure()` ou `Construire()` des scripts concernés.
- **Réseau local uniquement** : pas de reconnexion en cours de partie ; deux joueurs au minimum pour désigner un pirate.
- **Pare-feu** : au premier lancement, Windows demande d'autoriser le jeu sur le poste hôte (réseaux privés).
- **Écran de l'hôte** : il affiche l'ensemble de la partie et ne doit pas être visible des joueurs.
- **Cohérence des supports** : toute modification d'une durée ou d'une touche doit être reportée dans le briefing (`BriefingUI`), l'affiche et la vidéo de présentation.
