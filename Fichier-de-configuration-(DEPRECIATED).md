## Syntaxe
`directive [OPTIONS...];`
Les directives doivent finir par `;`

Deux directives peuvent ouvrir des blocs : `server` et `location`.

### Exemple

```
monsite.fr  /meteo/paris/today
			/meteo/paris/
			/meteo/
			/
server {
      listen 127.0.0.1:80;
	  root /html;
      server_name www.monsite.fr monsite.fr;
      location /meteo {
            alias /var/www/html/site_meteo/;
      }
/meteo et /meteo/
	        location /test {
      } ==> /html/test
     location / {
            autoindex on;
      }

}


```
### Priorite
Deux niveaux de priorite : `server` et `location`.
`server` : le setting va s'appliquer a toutes les location du server.
`location` : le setting ne va s'appliquer que si la location 'matche' et va **surcharger** le setting server preexistant.


### Listen

`listen address[:port]`
`If only address is given, the port 80 is used.` 

| Directive | NGINX | webserv | Commentaire |
| ------------- | -------------| -------------|-------------  |
| listen 127.0.0.1:8000; | OUI | OUI ||
| listen 127.0.0.1; | OUI | NON |`listen 127.0.0.1:80;` |
| listen 8000; | OUI | NON ||
| listen *:8000; | OUI | NON |`If the directive is not present then either *:80 is used if nginx runs with the superuser privileges, or *:8000 otherwise.`|
| listen localhost:8000; | OUI | NON ||
| listen [::]:8000; | OUI | NON | IPv6 |
| listen unix:/var/run/nginx.sock; | OUI | NON |`sets the path for a UNIX-domain socket on which the server will accept requests.`|

### Mots-cles
| COMMANDES      |  ARGUMENTS                   | FONCTION                                                               |  BLOC  |
| ------------- | -------------                | -------------                                                          |  -------------  |
|`server`       | aucun [{}]    | Ouvre un bloc server. Un bloc server doit contenir au moins un `listen`|  aucun (top level uniquement)|
|`listen`| `address[:port]`| Configure le couple addresse:port sur lequel le serveur va ecouter. Il doit y avoir 1 unique `listen` par bloc `server`. | `server` uniquement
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


###Location
`The matching is performed against a normalized URI, after decoding the text encoded in the “%XX” form, resolving references to relative path components “.” and “..”, and possible [compression](https://nginx.org/en/docs/http/ngx_http_core_module.html#merge_slashes) of two or more adjacent slashes into a single slash.`

### Alias
[Doc nginx alias](https://nginx.org/en/docs/http/ngx_http_core_module.html#alias)

[Doc nginx root](https://nginx.org/en/docs/http/ngx_http_core_module.html#root)
