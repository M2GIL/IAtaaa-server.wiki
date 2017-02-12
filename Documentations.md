# Communication
The communication between this system and artificial intelligence services is done in HTTP with JSON. <br/>
This document explains structures and the purpose of this projet.


## Iataaa-server Web Service Specification
This system allows to create game via this REST API : https://m2gil.github.io/iataaa-server.github.io. <br/>
It sends messages by web socket to [IAtaaa-client](https://github.com/M2GIL/IAtaaa-client) to communicate game boards.


## AI Web Service Specification

Les différentes possibilités de données sont indiqués ainsi :

```
enum Player {
  "J1", // joueur 1, blanc
  "J2", // joueur 2, noir
  "DRAW" // aucun des joueurs
}
enum Cases {
  EMPTY,         // '0'
  BLACK_PAWN,    // '1'
  BLACK_DRAUGHT, // '2'
  WHITE_PAWN,    // '3'
  WHITE_DRAUGHT; // '4'
}
enum Difficulty {
  "EASY",
  "MEDIUM",
  "HARD";
}
enum CodeEndGame {
  "TIMEOUT",
  "SURRENDER",
  "CLASSICAL"
}
enum Status {
  "BUSY",
  "AVAILABLE"
}
```

### Interface IA : Plateforme -> IA
1. Requête de status : **GET /ai/status**
  * Paramètre : token: String
  * Retour : {“token”: String, “status”:  Status }
  * Erreur :
    * 401 -> error = “invalid token”
    * 400 -> error = “invalid argument”
  * Objectif : Demande de l'état d'une IA  


2. Début de partie : **GET /ai/games/start**
  * Paramètres : token: String, difficulty: Difficulty, player : Player
  * Retour : token: String, status:  Status, game_id: String (Token de partie) 
  * Erreur :
    * 401 -> error = “token invalide”
    * 400 -> error = “invalid argument”
  * Objectif : Prévenir les IA qu’une partie va commencer les concernant.


3. Demande de coup : **GET /ai/games/play/{game_id}**
  * Paramètres : token: String, difficulty: Difficulty, player : Player, board: Board
  * Retour : {“token”:String, “difficulty”: Difficulty, player : Player, “board”: String (avec le coup joué)}
  * Erreur :
    * 401 -> error = “token invalide”
    * 400 -> error = “invalid argument”
  * Objectif : Demande de jouer un coup sur un plateau donnée sur une partie.


4. Fin de partie gagnante : **GET /ai/games/end/{game_id}**
  * Paramètres : token: String, winner : Player, code : CodeEndGame
  * Retour : {“token” : String,  “status”:  Status }
  * Erreur :
    * 401 -> error = “token invalide”
    * 400 -> error = “invalid argument”
  * Objectif: Annoncer la fin de partie avec code explicatif pour gérer les parties avortées et les parties standards.

