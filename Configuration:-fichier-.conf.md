## Syntaxe


``` conf
server {
  listen 127.0.0.1:80; #a remplir obligatoirement

  ######################
  # valeurs par defaut #
  ######################
  #autoindex off;
  #root /;
  #limit GET POST DELETE;
  #client_body_path /var/www/default_upload_path;
  #client_max_body_size 500000;
}
```

Le fichier de configuration est composé de `directives` `server`.
La syntaxe est largement copiée sur [Nginx](http://nginx.org/en/docs/beginners_guide.html#conf_structure).

Une `directive` est soit `simple`, soit `bloc`.
Une `directive simple` est une suite de `mots` suivis du `métacaractères` `;`. Le premier mot est le `nom` de la directive. Les mots suivants sont les `paramètres`. Une directive simple est toujours située dans un bloc.
L'ordre des directives importe. Si deux directives du même nom se répètent dans un bloc alors la dernière directive écrase la précédente. À l'exception des directives `IO` pour lesquelles ce comportement ne concerne pas les paires `Inputs/Output` qui viendraient à avoir deux `Output` différents de deux `Inputs` (deux directives) différentes.

Une `directive bloc` possède `nom` et `paramètres`, mais est suivi du `métacaractère` `{` puis d'une suite de `directives` qualifiées d'`instructions` et terminée du `métacaractère` `}`. La block directive `server` doit a minima contenir une instruction `listen` correctement formatée.

Les caractères sont séparés en `mots` par les `métacaractères` composés de `{};` et des espaces ` \t\n`.
Afin d'inclure d'éventuels métacharacters dans les mots, il existe deux méthodes de `quoting`.
Le `quoting ""` empêche l'interruption par les méta-caractères entre les deux caractères `"`.
Le `quoting \` empêche l'interruption pour le caractère suivant.

Les `espaces` sont ignorés, à l'exception de `\n` qui termine les `commentaires`.
Tout mot qui commence par `#` et qui n'est pas en `quote` est un début de `commentaire`.

Le fichier de configuration est invalide si un des points suivants est vrai :
Il ne permet pas de lancer au moins un serveur;
Au moins une `directive block` est située dans le mauvais bloc ou est mal paramétrée;
Au moins une `directive simple` est inconnue.

Tout autre cas est indéfini et est susceptible d’être changé.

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
