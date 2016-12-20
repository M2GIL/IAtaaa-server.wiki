# Communication
La communication entre la plateforme et les IAs se fait en REST avec du JSON.
Ce document a pour objectif ce qui est attendu comme requêtes et contenu pour ces communications.

## Communication avec les IA

Les différentes possibilités de données sont indiqués ainsi :

```
enum Player {
  "J1", // joueur 1, blanc
  "J2", // joueur 2, noir
  "DRAW" // aucun des joueurs
}
enum Cases {
  EMPTY,         // '\0'
  BLACK_PAWN,    // '\1'
  BLACK_DRAUGHT, // '\2'
  WHITE_PAWN,    // '\3'
  WHITE_DRAUGHT; // '\4'
}
enum Difficulty {
  "EASY",
  "MEDIUM",
  "HARD";
}
enum CODE ENDGAME {
  "TIMEOUT",
  "SURRENDER",
  "CLASSICAL"
}
enum STATUS {
  "BUSY",
  "AVAILABLE"
}
BOARD {
  char[50]
  (http://www.ffjd.fr/images/notation/vueblancs.gif) avec pour code l'enum cases de tableau.
}
```

### Interface IA : Plateforme -> IA
1. Requête de status : POST /ai/status
  * Entrée : {“token”: token}
  * Retour : {“token”: token, “status”:  STATUS }
  * Erreur :
    * 401 -> error = “invalid token”
    * 400 -> error = “invalid argument”
  * Objectif : Demande de l'état d'une IA  


2. Début de partie : POST /ai/games/start/
  * Entrée : {“token”:token, “difficulty”: DIFFICULTY, player : JOUEUR}
  * Retour : {“token”: token, “status”:  STATUS, "game_id": token de partie  }
  * Erreur :
    * 401 -> error = “token invalide”
    * 400 -> error = “invalid argument”
  * Objectif : Prévenir les IA qu’une partie va commencer les concernant.


3. Demande de coup : POST /ai/games/play/:game_id
  * Entrée : {“token”:token, “difficulty”: DIFFICULTE, player : JOUEUR, ‘board”: BOARD}
  * Retour : {“token”:token, “difficulty”: DIFFICULTE, player : JOUEUR, ‘board”: BOARD (avec le coup joué)}
  * Erreur :
    * 401 -> error = “token invalide”
    * 400 -> error = “invalid argument”
  * Objectif : Demande de jouer un coup sur un plateau donnée sur une partie.


4. Fin de partie gagnante : POST /ai/games/end/:game_id
  * Entrée : {“token”:token, “winner” : JOUEUR, “code” : CODE ENDGAME}
  * Retour : {“token” : token,  “status”:  STATUS }
  * Erreur :
    * 401 -> error = “token invalide”
    * 400 -> error = “invalid argument”
  * Objectif: Annoncer la fin de partie avec code explicatif pour gérer les parties avortées et les parties standards.


### Interface plateforme : IA -> Plateforme
1. Requête de connexion : POST /ai/subscribes/:ai_name
  * Entrée : {“account_token” : token}
  * Retour : {“token”: token}
  * Erreur:
    * 401 -> error = “account_token invalide”

2. Requête de status : POST /status
  * Entrée :
  * Retour : {“status”:  STATUS }
  * Erreur :


## Communication avec la couche présentation
La communication avec la couche présentation se fera à l'aide de Web Socket et REST.

### Classes
```
enum PlayerType {
	IA, HUMAN;
}

enum StatusResponse {
	OK, ERROR; // A compléter
}

class Player {
	type : PlayerType;
	name : String;
	ip : String;
	port : Integer;
	difficulty : Difficulty;
}

Voici un exemple de fichier JSON représentant un joueur : 
{
	"type":"IA",
	"name":"ia1",
	"ip":"156.123.456.789",
	"port":8080,
	"difficulty":"MEDIUM"
}

class Game {
	gameID : String
	String[] : players
}

Voici un exemple de fichier JSON représentant une partie à créer : 
{
	"gameID":"gameOne",
	"players":[{"ia1","ia2"}]
}
```

### Interface plateforme : Frontend -> Plateforme
1. Inscrire un joueur : POST api/player
  * Entrée : {“player” : Player}
  * Retour : {“statusResponse”: StatusResponse}

2. Retourne la liste des noms des joueurs : GET api/players
  * Entrée : 
  * Retour : players : List<String>

3. Créer une partie : POST api/game
  * Entrée : {“game” : Game}
  * Retour : {“statusResponse”: StatusResponse}

4. Retourne le nom de toutes les parties : GET api/games
  * Entrée : 
  * Retour : Set<String>

5. Retourne le plateau d'une partie : GET api/game/{gameID}
  * Entrée : gameID : String
  * Retour : board : Board