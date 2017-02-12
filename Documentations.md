The communication between this system and artificial intelligence services is done in HTTP with JSON. <br/>
This document explains structures and the purpose of this projet. 

![Structure](https://github.com/M2GIL/iataaa-server.github.io/blob/master/resources/structure.png)

## Iataaa-server Web Service Specification
This system allows to create game via this API : https://m2gil.github.io/iataaa-server.github.io. <br/>
It sends messages by web socket to [IAtaaa-client](https://github.com/M2GIL/IAtaaa-client) to communicate game boards.


## AI Web Service Specification
AI web services must respect this specification : https://m2gil.github.io/iataaa-ai.github.io <br/>
Iataaa-server communicate with AI on this endpoints.