# Communication

## Communication avec les IA
### Interface IA : Plateforme -> IA
1. Requête de status : POST /ai/status
  * Entrée : {“token”: token}
  * Retour : {“token”: token, “status”:  “busy” | “available” }
  * Erreur : 
    * 401 -> error = “invalid token”
    * 400 -> error = “invalid argument”
  * Objectif : Demande de l'état d'une IA	


2. Début de partie : POST /ai/games/start/
  * Entrée : {“token”:token, “difficulty”: “easy” | “medium” | “hard”, player : “J1” | “J2”}
  * Retour : token + game_id + status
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
    * 406 -> error = “invalid argument”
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
    * 418 Suis-je un dauphin? Non une théière!

Les différentes possibilités de données sont indiqués ainsi :

enum JOUEUR {
	"J1", // joueur 1, blanc
	"J2", // joueur 2, noir
        "DRAW" // aucun des joueurs
}
```
enum Cases d'un tableau {
	EMPTY, // '\0'
	BLACK_PAWN, // '\1'
	BLACK_DRAUGHT, // '\2'
	WHITE_PAWN, // '\3'
	WHITE_DRAUGHT; // '\4'
}
```
enum DIFFICULTE {
	"easy",
	"medium",
	"hard"; 
}
```
enum CODE ENDGAME {
        "timeout",
        "surrender",
        "classical"
}

enum STATUS {
        "busy",
        "available"
}

BOARD {
        char[50]
        (http://www.ffjd.fr/images/notation/vueblancs.gif) avec pour code l'enum cases de tableau.
}
Il faudra positionner les pions du damier comme sur l'image ci-dessous, de haut en bas et de gauche vers la droite. Prenons l'exemple de la configuration d'origine du damier pour être cohérent avec la chaine de caractères contenue dans le JSON :

![Exemple de damier avec les positions initiales](http://www.ffjd.fr/images/notation/vueblancs.gif)

- la difficulté sera représentée par un entier :
```

## Communication avec la couche présentation

La communication avec la couche présentation se fera à l'aide de Web Socket. 

