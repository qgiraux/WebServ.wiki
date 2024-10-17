## Syntaxe

### Priorite
Deux niveaux de priorite : `server` et `location`.
`server` : le setting va s'appliquer a toutes les location du server.
`location` : le setting ne va s'appliquer que si la location 'matche' et va **surcharger** le setting server preexistant.


### Mots-cles
| COMMANDES      |  ARGUMENTS                   | FONCTION                                                               |  BLOC  |
| ------------- | -------------                | -------------                                                          |  -------------  |
|`server`       | aucun [{}]    | Ouvre un bloc server. Un bloc server doit contenir au moins un `listen`|  `main`|
|`listen`| `address:port`| Configure le couple addresse:port sur lequel le serveur va ecouter. Il doit y avoir 1 unique `listen` par bloc `server`. | `server` uniquement
|`location`| [URI] [{}] | Definit un ensemble de regles valables pour une URI specifique. Toutes les instructions a l'interieur d'un bloc location surchargent les instructions precedentes dans le bloc server | `server` uniquement
|`alias` | [PATH]| Pour la recherche de path, va substituer URI de la requete par le chemin de l'alias | `location` uniquement
|`root` | [PATH]| concatene a gauche de l'URI pour toruver le PATH complet | `server` uniquement
`server_name` | [DOMAIN,...]| Liste de noms de domaines (au moins un) servant a choisir entre plusieurs serveurs virtuels ecoutant sur une meme interface addresse:port | `server` uniquement
|`index`| [FILENAME,...] | specifie une liste de noms de fichiers (au moins un) que le serveur doit tester dans le cas d'une requete vers un repertoire | `server` ou `location`
|`error_page`| [ERROR_CODE] [PATH ABSOLU/custom_error.html] | specifie une page html customisee correspondant au code d'erreur specifie. | `server` ou `location`
|`client_max_body_size`|[BODY_SIZE]|Limite la taille du body des clients (en octet).| `server` ou `location`
|`autoindex` | ['on' / 'off'] | autorise ou non l'indexation des repertoires | `server` ou `location` |
|`limit`| [GET POST DELETE] | liste les method autorisees | `server` ou `location` |
|`cgi`| [LANGUAGE] [INTERPRETER_PATH]| autorise ou non l'usage d'un cgi | `server` ou `location` |
|`return`| [30x] [URL COMPLETE / URI_ABSOLUE] | envoie un header de redirection temporaire ou permanent vers l'URL complete precisee ou l'url : $host/URI_ABSOLUE avec $host tel que defini dans le header de request. Return peut loop (a->b->a->...) | `server` ou `location`
`client_body_path` | [PATH] | definit le PATH dans lequel le fichier sera uploade en cas de requete POST |  `server` ou `location` |
