# Class ServerConfig

Cette classe definit l'objet server-config contenant la configuration d'un bloc server.

# ServerConfig (WIP)
```

//Classe de Configuration Server
//Preciser request_uri pour obtenir la configuration appropriee pour l'uri

class ServerConfig
{
 	public:

 	 	// A UTILISER

 	 	//Renvoie le premier argument de la Directive
 	 	//Exemple: "autoindex yes;" -> inDirectives([uri], "autoindex") == "yes"
		std::string	getDirectiveParameter(std::string request_uri, std::string directive_name);

 	 	//Verifie si l'agrument est present
 	 	//Exemple: "index GET POST DELETE;" -> inDirectiveParameters([uri], "index", "GET") == true
		bool		inDirectiveParameters(std::string request_uri, std::string directive_name, std::string parameter);

		//Getter (address, port, server_name list)
		const std::string		&getAddress(void) const;
		const std::string		&getPort(void) const;
		const std::list<std::string>	&getServerNames(void) const;

 	 	// EN VUE DE MODIFICATIONS DANS LE CODE

 	 	//Complete les valeurs par defaut
 	 	//Renvoie un code d'erreur en cas d'erreur
		int	ServerConfig::fillAll(void);

 	 	//La directive existe-elle dans le block ? A utiliser pour eviter les erreurs.
 	 	//Exemple: "patate 12 13;" -> inDirectives([uri], "patate") == true
	 	bool		inDirectives(std::string request_uri, std::string directive_name);

};
```

### Directives
| DIRECTIVE      |  ARGUMENTS .conf                  | Y ACCEDER DANS  SERVERCONFIG                                                              |  BLOC  |
| ------------- | -------------                | -------------                                                          |  -------------  |
|`server`       | /    | |  main|
|`listen`| [ADDR:PORT] ou [PORT]| Configure le couple addresse:port sur lequel le serveur va ecouter. Il doit y avoir au moins un `listen` par bloc `server`. Si l'addresse n'est pas fournie, le serveur ecoute sur toutes les addresses disponibles | `server` uniquement
|`location`| [URI] [{}] | Definit un ensemble de regles valables pour une URI specifique. Toutes les instructions a l'interieur d'un bloc location surchargent les instructions precedentes dans le bloc server | `server` uniquement
|`alias` | [PATH]| Pour la recherche de path, va remplacer URI de la requete par le chemin de l'alias | `server` ou `location`
`server_name` | [DOMAIN,...]| Liste de noms de domaines (au moins un) servant a choisir entre plusieurs serveurs virtuels ecoutant sur une meme interface addresse:port | `server` uniquement
|`index`| [FILENAME,...] | specifie une liste de noms de fichiers (au moins un) que le serveur doit tester dans le cas d'une requete vers un repertoire | `server` ou `location`
|`error_page`| [ERROR_CODE] [PATH ABSOLU/custom_error.html] | specifie une page html customisee correspondant au code d'erreur specifie. | `server` ou `location`
|`client_max_body_size`|[BODY_SIZE]|Limite la taille du body des clients (en octet).| `server` ou `location`
|`autoindex` | ['yes' / 'no'] | autorise ou non l'indexation des repertoires | `server` ou `location` |
|`limit`| [GET POST DELETE] | liste les method autorisees | `server` ou `location` |
|`cgi`| [LANGUAGE] ['yes' / 'no']  [INTERPRETER_PATH]| autorise ou non l'usage d'un cgi | `server` ou `location` |
|`return`| [30x] [URL COMPLETE / URI_ABSOLUE] | envoie un header de redirection temporaire ou permanent vers l'URL complete precisee ou l'url : $host/URI_ABSOLUE avec $host tel que defini dans le header de request | `server` ou `location`
`client_body_path` | [PATH] | definit le PATH dans lequel le fichier sera uploade en cas de requete POST |  `server` ou `location` |


# ServerConfig [DEPRECIATED]
```
class ServerConfig
{
	private:
		std::string	address;
		std::string	port;
		std::list<std::string> server_names;
		std::map<std::string setting_name, std::string setting_value> top_settings;
		std::map<std::string request_uri, std::map settings> locations;
	public:
		std::string get_error_page(std::string request_uri, int error_code);
		bool get_autoindex_status(std::string request_uri);
		bool get_method_status(std::string request_uri, std::string method); // est-ce-que la methode est autorisee?
		bool get_cgi_path(std::string request_uri, std::string cgi);

		int get_return(std::string request_uri, std::string &new_host); // renvoie -1 pas de redirection | redirection : 301 ou 302
																	  // et set la reference new_host
		std::string get_directive( std::string request_uri, std::string directive);
			// std::string get_full_ressource_path(std::string uri);
			// std::string get_client_max_body_size(std::string uri);


}

```
## Methodes

| **Prototype**    |      **Usage**  |
| --------- | -----          |
|`std::string  get_directive( std::string request_uri, std::string directive)`| Retourne la directive demandee : full_ressource (completee avec l'alias) / max_body_size
|	`bool get_method_status(std::string request_uri, std::string method); `| est-ce-que la methode est autorisee?|
|`bool get_autoindex_status(std::string request_uri);`| retourne si l'autoindex est autorise pour cette uri/repertoire|
|`bool get_cgi_path(std::string request_uri, std::string cgi); `|retourne le path complet vers l'interpreteur CGI. Retourne une chaine vide si le cgi n'est pas autorise ou n'existe pas|
|`int get_return(std::string request_uri, std::string &new_host);`| renvoie -1 pas de redirection  redirection : 301 ou 302  et set la reference new_host|
|`std::string get_error_page(std::string request_uri, int error_code);`| retourne le path vers la page d'erreur|

## Ordre de priorite

### Recherche des location
A partir de l'URI on commence par chercher la location exact en reduisant le path recursivement ( /path/to/uri --> /path/to --> /path --> /).
La location / est une location fallback qui est presente par defaut dans tous les
blocs server.
(jerperez: il faut cpmpleter pour la directive alias)

### Recherche de directive
Quand une methode publique depend d'une directive elle va d'abord chercher si une location matche, si aucune location ne matche

## Valeur par defaut
Ces valeurs dont determinee par defaut dans la map top settings lors de la construction de l'objet. Elles peuvent etre overridees lors du parsing des directives top level du server.

* `autoindex off`
* `alias /var/www/html/`
* `index index.html`
* `limit GET POST DELETE`
* `client_body_path /var/www/default_upload_path`
* `client_max_body_size 500000`
* `location / {}` ==> Est ajoutee comme location par defaut dans la map locations (jerperez: non, pas besoin j'utilise les valeurs par defaut)


## Ressource


