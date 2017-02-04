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


## Communication avec la couche présentation
La communication entre le back et le front se fera par l'intermédiaire de Web Socket et de requête HTTP.

### Classes
```
Board {
  char[50]
}

enum PlayerType {
	IA, HUMAN;
}

enum StatusResponse {
	 OK, 
         ERROR, 
         INVALIDE_ARGUMENT, 
         PLAYERS_NO_FOUND, 
         NAME_PLAYER_NOT_AVAILABLE, 
         NAME_GAME_NOT_AVAILABLE,
         BUSY_IA;
}

class Response<T> {
        content : T
        status : StatusResponse
}

class Player {
	type : PlayerType;
        name : String
        token : String
	url : String;
	difficulty : Difficulty;
}

class Game {
	gameID : String
	String[] : players
}

```

### Interface plateforme : Frontend -> Plateforme
1 . Inscrire un joueur : **POST api/players**
  * Entrée : {“player” : Player}
  * Retour : Response<String> : Renvoit le token du joueur.
  * Erreur:
    * 400 -> Si StatusResponse n'est pas OK.
```
Exemple d'entrée possible: 
{
	"type":"IA",
	"name":"ia2",
	"url":"http://localhost:9999",
	"difficulty":"MEDIUM"
}

Exemple de retour possible: 
{
  "content": "TUNMJPTTODCTJKRCBEJZ",
  "status": "OK"
}
```
2 . Retourne la liste des joueurs : **GET api/players**
  * Entrée : Aucune
  * Retour : Response<List<Player>>
  * Erreur:
    * 400 -> Si StatusResponse n'est pas OK.
```
Exemple de retour possible: 
{
  "content": [
    {
	"type":"IA",
	"name":"ia2",
        "token":"TUNMJPTTODCTJKRCBEJZ",
	"url":"http://localhost:9999",
	"difficulty":"MEDIUM"
    }
  ],
  "status": "OK"
}
```

3 . Inscrire un joueur : **POST api/players/{name}**
  * Entrée : name : Le nom du joueur recherché.
  * Retour : Response<Player> : Renvoit le token du joueur.
  * Erreur:
    * 400 -> Si StatusResponse n'est pas OK.
```
Exemple de retour possible: 
{
  "content": 
    {
	"type":"IA",
	"name":"ia2",
        "token":"TUNMJPTTODCTJKRCBEJZ",
	"url":"http://localhost:9999",
	"difficulty":"MEDIUM"
    },
  "status": "OK"
}
```

4 . Créer une partie : **POST api/game**
  * Entrée : {“game” : Game}
  * Retour : Response<Game>
  * Erreur:
    * 400 -> Si StatusResponse n'est pas OK.
```
Exemple d'entrée possible: 
{
	"gameID":"gameOne",
	"players":
	[
	  "ia1",
	  "ia2"
	]
}

Exemple de retour possible: 
{
  "content": {
    "gameID": "gameOne",
    "players": [
      "ia1",
      "ia2"
    ]
  },
  "status": "BUSY_IA"
}
```
5 . Retourne le nom de toutes les parties : **GET api/games**
  * Entrée : Aucune
  * Retour : Response<Set<String>> 
  * Erreur:
    * 400 -> Si StatusResponse n'est pas OK.

6 . Retourne le plateau d'une partie : **GET api/game/{name}**
  * Entrée : name : String
  * Retour : Response<Board>
  * Erreur:
    * 400 -> Si StatusResponse n'est pas OK.

7 . Supprime une partie : **DELETE api/game/{name}**
  * Entrée : name : String
  * Retour : 204
  * Erreur:
    * 400 -> Si StatusResponse n'est pas OK.