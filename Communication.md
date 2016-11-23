# Communication

## Communication avec les IA
1. Interface IA : Plateforme -> IA
    1. Requête de status : POST /ai/status
      Entrée : {“token”: token}

      Retour : {“token”: token, “status”:  “busy” | “available” }

      Erreur : 401 -> error = “invalid token”
	        406 -> error = “invalid argument”

      Objectif : Demande de l'état d'une IA	


    2. Début de partie : POST /ai/games/start/:game_id

      Entrée : {“token”:token, “difficulty”: “easy” | “medium” | “hard”, player : “J1” | “J2”}

      Retour : token + game_id + status

      Erreur : 401 -> error = “token invalide”

	       406 -> error = “invalid argument”

      Objectif : Prévenir les IA qu’une partie va commencer les concernant.


    3. Demande de coup : POST /ai/games/play/:game_id

      Entrée : {“token”:token, “difficulty”: “easy” | “medium” | “hard”, player : “J1” | “J2”, ‘board”: BOARD}


      Retour : {“token”:token, “difficulty”: “easy” | “medium” | “hard”, player : “J1” | “J2”, ‘board”: BOARD (avec le coup joué)}

      Erreur : 401 -> error = “token invalide”

	       406 -> error = “invalid argument”

      Objectif : Demande de jouer un coup sur un plateau donnée sur une partie.

      BOARD: char[50] avec ‘\0’ empty square, ‘\1’ white pawn, ‘\2’ white queen, ‘\3’ black pawn, ‘\4’ black queen, Les cases sont numérotées BOARD[i - 1] = case i, avec les cases numérotés ainsi : https://images-ext-1.discordapp.net/eyJ1cmwiOiJodHRwczovL3B1dS5zaC9zc2lZSC81NTRmYmExNGI2LnBuZyJ9.3Ap4_aXtURs9bJD2Is-0FkylUdI


    4. Fin de partie gagnante : POST /ai/games/win/:game_id

      Entrée : {“token”:token, “winner” : “J1” | “J2”, “code” : “timeout” | “surrender” | “classical”}
 
      Retour : {“token” : token,  “status”:  “busy” | “available” }

      Erreur : 401 -> error = “token invalide”

	       406 -> error = “invalid argument”

      Objectif: Annoncer la fin de partie avec code explicatif pour gérer les parties avortées et les parties standards.


    5. Fin de partie perdant : POST /ai/games/lose/:game_id

      Entrée : {“token”:token, “winner” : “J1” | “J2”, “code” : “timeout” | “surrender” | “classical”} 

      Retour : {“token” : token,  “status”:  “busy” | “available” }

      Erreur : 401 -> error = “token invalide”

	       406 -> error = “invalid argument”

      Objectif: Annoncer la fin de partie avec code explicatif pour gérer les parties avortées et les parties standards.


2. Interface plateforme : IA -> Plateforme


	   1. Requête de connexion : POST /ai/subscribes/:ai_name

	      Entrée : {“account_token” : token}

	      Retour : {“token”: token}

	      Erreur: 401 -> error = “account_token invalide”


	   2. Requête de status : POST /status

	      Entrée : 

	      Retour : {“status”:  “busy” | “available” }


 	   3.14(15926535897932384626..) Requête de status : POST /status/dolphin

	     Erreur : 418 Suis-je un dauphin? Non une théière!


## Communication avec la couche présentation

La communication avec la couche présentation se fera à l'aide de Web Socket. 