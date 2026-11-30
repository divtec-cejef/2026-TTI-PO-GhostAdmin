# Ghost Admin

Jeu 2D en pixel art, en réseau local, dans l'esprit d'Among Us. Quatre joueurs travaillent dans un service
informatique : trois **informaticiens** font des quêtes (des mini-jeux sur des bureaux), un **pirate** caché les
sabote et peut lancer une attaque DDoS. Les joueurs votent pour éjecter un suspect.
Une partie dure environ 5 minutes : briefing 40 s, 3 minutes de jeu, votes, résultat.

- **Projet** : CEJEF, Division technique, 2026
- **Développeurs** : Meïsson, Kabron, Brazil
- **Personnages** : planches « Nuclear Leak » de Dani Maccari
- **Documentation complète** : « Ghost Admin – Documentation technique » (doc partagé), à lire en complément de ce fichier

---

## Sommaire

1. [Technologies](#1-technologies)
2. [Démarrage rapide](#2-démarrage-rapide)
3. [Contenu de ce dossier](#3-contenu-de-ce-dossier)
4. [Scènes, prefabs et objets à configurer](#4-scènes-prefabs-et-objets-à-configurer)
5. [Architecture réseau](#5-architecture-réseau)
6. [Déroulement d'une partie dans le code](#6-déroulement-dune-partie-dans-le-code)
7. [Les scripts](#7-les-scripts)
8. [Réglages principaux](#8-réglages-principaux)
9. [Ressources](#9-ressources)
10. [Étendre le jeu](#10-étendre-le-jeu)
11. [Pièges et limites connues](#11-pièges-et-limites-connues)

---

## 1. Technologies

| Élément | Utilisation |
|---|---|
| Unity 6 | Moteur (2D, uGUI) |
| C# | Tous les scripts |
| Mirror | Réseau : `NetworkRoomManager`, `SyncVar`, `Command`, `TargetRpc`, `ClientRpc` |
| Input System | Clavier et souris (`Keyboard.current`, `PlayerInput`, `InputSystemUIInputModule`) |
| Cinemachine 3 | Caméra qui suit le joueur (`CinemachineCamera`) |
| TextMeshPro | Tous les textes |
| Tilemaps | Sols et murs (champ de vision, minimap) |

## 2. Démarrage rapide

1. Ouvre le projet dans Unity Hub avec la même version d'Unity 6 que le projet. Les paquets se réinstallent seuls.
2. Les scripts sont déjà dans le projet. Le dossier `Scripts/` livré avec ce README est une **copie de référence**
   rangée par modules, pour lire le code : ne la copie pas dans `Assets/` (classes en double, scripts « Missing »).
3. **File → Build Profiles** : les scènes `MainMenu`, `Salon`, `Main`, dans cet ordre.
4. Place les ressources (section 9).
5. Lance la scène `MainMenu`, clique sur **Créer un salon**.

**Tester seul** : sur le NetworkManager, *Min Players* = 1 et *Durée Briefing* = 5. Avec un seul joueur il n'y a pas
de pirate (mode test). Pour plusieurs joueurs sur un seul PC : un build lancé à côté de l'éditeur, ou ParrelSync.

**Jouer pour de vrai** (5 PC sur le même réseau) :

- PC hôte : *Créer un salon*. Son écran affiche l'adresse IP. Il ne joue pas : il fait tourner la partie et la regarde.
- 4 PC joueurs : taper l'IP de l'hôte, *Rejoindre*, choisir une couleur, *PRÊT*. La partie démarre seule.

## 3. Contenu de ce dossier

```
GhostAdmin_Code_Final/
├── README.md
└── Scripts/
    ├── 1_Reseau_Salon/       menu, salon, NetworkManager, écran de l'hôte
    ├── 2_Joueur/             tout ce qui est sur le prefab player1
    ├── 3_Partie/             phases, chrono, votes, briefing
    ├── 4_Carte/              bureaux, bouton rouge, routeur, évents
    ├── 5_Quetes_MiniJeux/    ouverture des panneaux et les 4 mini-jeux
    └── 6_HUD_Aide_Sons/      flèches, barre, minimap, DDoS, guide, sons
```

46 scripts, environ 11 600 lignes. Les sous-dossiers servent seulement à s'y retrouver : Unity ne s'en sert pas.
**Chaque fichier commence par un commentaire** qui dit où poser le script et ce qu'il fait : lis-le avant de modifier.

Scripts obsolètes à supprimer s'ils traînent dans le projet : `DraggableFile`, `TrashDropZone` (remplacés par
`FichierGlissable` et `CorbeilleZone`), `QuestFinish` (remplacé par `MissionBridge`).

## 4. Scènes, prefabs et objets à configurer

### Scènes

| Scène | Rôle Mirror | Contenu |
|---|---|---|
| `MainMenu` | Offline Scene | Objet **NetworkManager** (`GhostAdminNetworkManager` + transport), menu (`MainMenuUI`) |
| `Salon` | Online Scene + Room Scene | `LobbyUI` (construit l'écran du salon en code) |
| `Main` | Gameplay Scene | Carte, objet **GameState**, bureaux, bouton rouge, routeur, évents, Canvas avec les panneaux de mission, `BriefingUI` |

### NetworkManager (`GhostAdminNetworkManager`)

- Offline Scene = `MainMenu` · Online Scene = `Salon` · Room Scene = `Salon` · Gameplay Scene = `Main`
- Room Player Prefab = `RoomPlayer` · Player Prefab = `player1` · Show Room GUI = décoché

### Prefabs et objets réseau

| Objet | Composants |
|---|---|
| Prefab `RoomPlayer` | `NetworkIdentity`, `GhostAdminRoomPlayer` |
| Prefab `player1` | `NetworkIdentity`, `NetworkTransform`, `Rigidbody2D`, `SpriteRenderer`, `Animator`, `PlayerInput`, `Player`, `PlayerRole`, `PlayerQuests`, `PlayerIdentity`, `PlayerInteraction` (`CharacterSkin` et `VentAnimation` sont ajoutés en code) |
| Objet de scène `GameState` (dans `Main`) | `NetworkIdentity`, `MatchFlow`, `QuestProgress` |

### Objets de la carte (scène `Main`)

| Objet | Script | À régler |
|---|---|---|
| Chaque bureau à quête | `Interactable` | *Quest Panel*, *Sabotage Panel*, *Quest Title* (*Quest Id* = 0 : automatique) |
| Bouton rouge | `MeetingButton` | rien d'obligatoire |
| Routeur | `Routeur` | rien d'obligatoire |
| Chaque évent | `Vent` | rien : les voisins sont trouvés seuls |
| Optionnel : `MinimapBounds` | `BoxCollider2D` | fixe la zone de la carte (minimap, vue de l'hôte) |

### Panneaux de mission (Canvas de `Main`, **désactivés au départ**)

| Panneau | Script | Mode sabotage |
|---|---|---|
| `PanelMissionFichier` | `MissionCorbeille` (+ `MissionBridge`) | `PanelMissionFichierSabotage` : `SabotageCorbeille` (+ `SabotageBridge`) |
| `PanelMissionRobot` | `MissionRobot` | même script, case *Mode Sabotage* cochée |
| `PanelMissionCables` | `MissionCables` | même script, case *Mode Sabotage* cochée |
| `PanelMissionMotDePasse` | `MissionMotDePasse` | même script, case *Mode Sabotage* cochée |

`BoutonFermerMission` se pose sur la croix d'un panneau (ou sur le panneau si la croix fait partie de l'image).

## 5. Architecture réseau

```
                 ┌──────────────────────────────────────────┐
                 │ PC HÔTE  (StartHost, sans personnage)    │
                 │  Serveur : décide de tout                │
                 │   GhostAdminNetworkManager, MatchFlow,   │
                 │   QuestProgress                          │
                 │  Client spectateur : ServeurUI           │
                 └──────────────────┬───────────────────────┘
         Command (actions) ↑        │        ↓ SyncVar / Rpc (état, décisions)
          ┌──────────────┬──────────┴───┬──────────────┐
      PC joueur 1    PC joueur 2    PC joueur 3    PC joueur 4
```

- **Le serveur décide, les clients affichent.** Un client ne change jamais l'état de la partie : il envoie une
  `[Command]`, le serveur vérifie (rôle, phase, recharge) puis met à jour une `SyncVar` ou appelle un `Rpc`.
- **Le rôle n'est jamais une `SyncVar`.** Le serveur le connaît (`PlayerRole.ServerRole`) et l'envoie au seul
  propriétaire par `TargetRpc` (`MyRole`). Les quêtes d'un joueur ne sont connues que de lui ; `QuestProgress`
  ne publie que des totaux et la liste des bureaux déjà faits.
- **Les heures sont en `NetworkTime.time`.** `MatchFlow` publie les heures de fin (`finPartie`, `finVote`,
  `finDDoS`…), chaque client calcule le temps restant.
- **Hôte spectateur.** `MainMenuUI.OnHost()` met `autoCreatePlayer = false` puis `StartHost()` : l'hôte reçoit tout
  (hooks de `SyncVar`, animations, `ClientRpc`) sans avoir de personnage. `maxConnections` = joueurs + 1 (la
  connexion locale de l'hôte compte). Option *Hôte Joue Aussi* sur `MainMenuUI` pour revenir à l'ancien mode.
- **Rejoindre en cours de partie** : impossible (`NetworkRoomManager` refuse hors du salon).

| Outil | Sens | Exemples |
|---|---|---|
| `[SyncVar]` | serveur → tous | `MatchFlow.phase`, `PlayerIdentity.nom/elimine/dansEvent`, `QuestProgress.done/total` |
| `[Command]` | client → serveur | `PlayerQuests.CmdCompleteQuest`, `CmdSabotage`, vote, évent, couleur du salon |
| `[TargetRpc]` | serveur → un client | rôle, liste de quêtes, résultat d'un sabotage |
| `[ClientRpc]` | serveur → tous | `MatchFlow.RpcReseauRetabli`, `RpcQuetesPerdues` |

## 6. Déroulement d'une partie dans le code

```
Salon ──(tous PRÊT)──▶ Briefing 40 s ──▶ Partie 3:00 ──▶ Vote final ──▶ Résultat 12 s ──▶ Salon
                                           │   ▲
                              bouton rouge ▼   │ reprise
                                    Réunion d'urgence (vote)
```

1. Tous PRÊT → `GhostAdminNetworkManager.OnRoomServerPlayersReady()` charge `Main`.
   `OnRoomServerSceneLoadedForPlayer()` copie pseudo, numéro et couleur vers `PlayerIdentity.ServerInit()`.
2. Chaque client signale qu'il a chargé (`PlayerRole.CmdLoaded` → `ServerPlayerLoaded`). Quand tous sont là,
   `TryAssignRoles()` tire 1 pirate, envoie les rôles (`TargetRpc` → briefing), `AssignQuests()` donne
   3 quêtes à chaque informaticien.
3. Après le briefing, `PlayerRole.matchStarted = true` et `MatchFlow` passe en phase `Partie`.
4. Pendant la partie, le serveur valide quêtes, sabotages (`ServerTrySabotage`), réunions et DDoS.
5. À 0:00 ou quand la barre est pleine : vote final, résultat (pirate révélé), `ServerRetourSalon`.

**Victoire** — informaticiens : barre pleine ou pirate éjecté. Pirate : chrono à 0:00, 2 innocents éjectés, ou un
seul informaticien restant face à lui.

**DDoS** (pirate, touche F) : 45 s sans quêtes ni réunion. Un informaticien redémarre le routeur (`Routeur` /
`HackReseauUI` → `PanneauRouteur` → `MatchFlow`). Pas réparé : `ServerReinitialiserQuetes()` remet tout à zéro.

## 7. Les scripts

« Code » = créé automatiquement par un autre script : rien à poser dans la scène.

### 1_Reseau_Salon

| Script | Où | Rôle |
|---|---|---|
| `GhostAdminNetworkManager` | Scène `MainMenu` | Lance la partie, tire le pirate, distribue et valide les quêtes, sabotages, recompte la barre |
| `GhostAdminRoomPlayer` | Prefab `RoomPlayer` | Pseudo, couleur, PRÊT dans le salon |
| `MainMenuUI` | Scène `MainMenu` | *Créer un salon* (hôte spectateur) / *Rejoindre* (IP) |
| `LobbyUI` | Scène `Salon` | Crée l'écran du salon (rien sur le PC hôte) |
| `LobbyScreenUI` | Code | Écran du salon : cartes, couleurs, PRÊT, QUITTER, fond animé |
| `LobbyPlayersUI`, `CharacterSelectUI` | Code | Ancienne interface du salon (*Nouveau Salon* décoché) |
| `ServeurUI` | Code | Écran de l'hôte : IP, joueurs, état, vue spectateur (Tab, flèches, Espace), arrêt du serveur |

### 2_Joueur

| Script | Où | Rôle |
|---|---|---|
| `Player` | Prefab `player1` | Déplacement, animation de marche synchronisée, caméra |
| `PlayerRole` | Prefab | Rôle secret (serveur + propriétaire), début de partie |
| `PlayerIdentity` | Prefab | Pseudo, couleur, éjecté (fantôme), dans un évent, nom au-dessus de la tête, vote |
| `PlayerQuests` | Prefab | Quêtes du joueur, validation et sabotage côté serveur |
| `PlayerInteraction` | Prefab | Objet à portée + touche E : mission, sabotage, bouton rouge, évents |
| `CharacterSkin` | Code | Applique la planche de couleur sur l'animation |
| `VentAnimation` | Code | Animation d'entrée / sortie d'évent |
| `ChampDeVision` | Code | Obscurité autour du joueur et derrière les murs |
| `Skins` | Statique | Liste des 12 couleurs et des planches |

### 3_Partie

| Script | Où | Rôle |
|---|---|---|
| `MatchFlow` | GameState (`Main`) | Phases, chrono, votes, réunions, DDoS, victoire, tous les réglages de durée |
| `QuestProgress` | GameState (`Main`) | Barre commune, bureaux faits, graine de mélange des mini-jeux |
| `MatchHUD` | Code | Chrono, écran de vote, écran de résultat |
| `BriefingUI` | Scène `Main` | Ouvre le briefing ; textes par rôle dans l'inspecteur |
| `BriefingEcran` | Code | L'écran de briefing |

### 4_Carte

| Script | Où | Rôle |
|---|---|---|
| `Interactable` | Chaque bureau | Une quête : numéro, panneaux, contour, « E » |
| `MeetingButton` | Bouton rouge | Réunion d'urgence |
| `Routeur` | Routeur | Contour et « E » pendant un DDoS, hitbox |
| `Vent` | Chaque évent | Déplacement du pirate d'évent en évent |
| `ObjetDeCarte` | Statique | Zone d'approche, « E » en pixels, contour |

### 5_Quetes_MiniJeux

| Script | Où | Rôle |
|---|---|---|
| `QuestSession` | Statique | Ouvre / ferme un panneau chez le joueur local, le fige |
| `MissionBridge` | Panneau de mission | `Reussite()` valide la quête auprès du serveur |
| `SabotageBridge` | Panneau de sabotage | `Reussite()` / `Valider()` envoie le sabotage |
| `BoutonFermerMission` | Croix d'un panneau | Referme sans valider |
| `MissionCorbeille` | `PanelMissionFichier` | 8 fichiers dont 4 dangereux ; contient la classe `FenetreDemo` |
| `FichierGlissable`, `CorbeilleZone` | Code | Fichier glissable, corbeille qui reçoit |
| `SabotageCorbeille` | `PanelMissionFichierSabotage` | Un clic : 3 virus ressortent |
| `MissionRobot` | `PanelMissionRobot` | Programmer le robot (+ mode sabotage) |
| `MissionCables` | `PanelMissionCables` | Brancher 4 câbles (+ mode sabotage) |
| `MissionMotDePasse` | `PanelMissionMotDePasse` | Mot de passe fort (+ mode sabotage) |
| `PanneauRouteur` | Code | Console du routeur : éteindre, attendre, rallumer |

### 6_HUD_Aide_Sons

| Script | Où | Rôle |
|---|---|---|
| `QuestArrows` | Code | Contours et repères hors écran (quêtes, sabotages, routeur) |
| `QuestBar` | Code | Barre des quêtes commune |
| `Minimap` | Code | Minimap, grande carte avec TAB |
| `HackReseauUI` | Code | Bouton / touche F du pirate, bandeau « RÉSEAU SATURÉ », E au routeur |
| `GuideAide` | Code | Guide des mini-jeux (touche H). API : `GuideAide.Dire(titre, texte)`, `GuideAide.Taire()` |
| `AideQuete` | Panneau (optionnel) | Texte du guide propre à ce panneau |
| `Sons` | Code | Bruitages et musique. API : `Sons.Jouer("nom")` |

## 8. Réglages principaux

Tout se règle dans l'inspecteur. Valeurs par défaut :

| Où | Champ | Défaut |
|---|---|---|
| `GhostAdminNetworkManager` | Durée Briefing / Quests Per Player / Recharge Sabotage | 40 s / 3 / 0 s |
| | Éviter Répétition / Fantômes Font Leurs Quêtes | oui / oui |
| `MatchFlow` | Durée Partie / Réflexion / Vote / Résultat / Résultat Réunion | 180 / 15 / 45 / 12 / 6 s |
| | Quêtes Terminées | Vote final puis informaticiens |
| | Innocents Éjectés Pour Victoire Pirate / Informaticiens Restants | 2 / 1 |
| | Réunions Par Joueur / Cooldown | 1 / 20 s |
| | DDoS : Durée / Recharge / Premier / Réparation | 45 / 20 / 20 / 3 s |
| `MainMenuUI` | Hôte Joue Aussi / Nombre De Joueurs | non / 4 |
| `LobbyUI` | Nouveau Salon / Nombre De Places | oui / 4 |
| `MissionCorbeille` | Fichiers / Corrompus / Style Démo | 8 / 4 / oui |
| `SabotageCorbeille` | Nombre Virus | 3 |
| `Player` | Speed | 3 |
| `ChampDeVision` (constantes) | RayonVision / RayonVisionPirate | 7 / 9 |

Les touches : `PlayerInteraction.toucheInteraction` (E), `HackReseauUI.ToucheHack` (F), `Minimap.ToucheAgrandir` (TAB),
`GuideAide.ToucheMasquer` (H). Déplacement : W A S D ou flèches (Input Actions du `PlayerInput`).

## 9. Ressources

| Dossier | Contenu | Si absent |
|---|---|---|
| `Assets/Resources/Personnages/` | `character_20x20_<couleur>.png` (Filter Mode = Point, Compression = None) | la couleur est ignorée |
| `Assets/Resources/Sons/` | les 23 `.wav` du pack `GhostAdmin_Sons.zip` (`musique`, `pas`, `ouvrir`, `fermer`, `blip`, `erreur`, `quete_ok`, `quete_perdue`, `sabotage`, `branche`, `coffre`, `hack`, `alarme_ddos`, `reseau_ok`, `event`, `bouton_rouge`, `vote_debut`, `vote_clic`, `tic`, `ejection`, `revelation`, `victoire`, `defaite`) | le son est ignoré |

## 10. Étendre le jeu

**Un bureau de plus** : sprite dans `Main` + `Interactable` (Quest Id = 0). Panneaux vides = ceux du premier bureau.

**Un nouveau mini-jeu** :

1. Un `Panel` désactivé dans le Canvas de `Main` ; construis le jeu dans `OnEnable()` (modèle : `MissionCables`).
2. Réussite : `MissionBridge.Reussite()`. Abandon : `MissionBridge.Abandon()` (Échap le fait déjà).
3. Version pirate (case *Mode Sabotage* ou second panneau) : `SabotageBridge.Reussite()`.
4. `MissionBridge` / `SabotageBridge` sur les panneaux (ou ajoutés par ton script, voir `MissionCables`).
5. Branche les panneaux sur des `Interactable`. Texte du guide : `GuideAide` ou un `AideQuete` sur le panneau.

**Une action réseau** : `[Command]` sur un composant du joueur → vérification serveur → `SyncVar` ou `Rpc`.

**Une couleur** : PNG dans `Resources/Personnages/` + une entrée dans `Skins.Liste`.

## 11. Pièges et limites connues

- **Valeurs sérialisées** : changer une valeur par défaut dans le code ne change pas un composant déjà posé dans
  une scène ou un prefab. Change-la dans l'inspecteur, fais *Reset*, ou renomme le champ.
- **Interfaces construites en code** : la plupart des écrans n'existent pas dans les scènes. Cherche la méthode
  `Ensure()` ou `Construire()` du script.
- **Réseau local uniquement**, pas de reconnexion en cours de partie, au moins 2 joueurs pour avoir un pirate.
- **Pare-feu** : au premier lancement, Windows demande d'autoriser le jeu sur l'hôte. Il faut cliquer *Autoriser*.
- **L'écran de l'hôte montre toute la partie** : à cacher des joueurs.
- Si tu changes une durée ou une touche, mets aussi à jour le briefing (`BriefingUI`), l'affiche et la vidéo.
