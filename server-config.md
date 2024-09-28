# Fichier de configuration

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

Le fichier de configuration est compose de `directives` `server`.
La syntax est largement copiee sur nginx.

Une `directive` est soit `simple` ou `block`.
Une `directive simple` est une suite de `mots` suivit du `metacharacter` `;`. Le premier mot est le `nom` de la directive. Les mot suivents sont les `parametres`. Une directive simple est toujours situee dans un block.
L'ordre des directives importe. Si deux directive du meme nom se repete dans un block alors la derniere directive ecrase la precedente. A l'exception des directives `IO` pour lesquels ce comportement ne concerne les paires `Inputs/Output` qui viendrait a avoir deux `Output` differents de deux `Inputs` (deux directives) differentes.

Une `directive block` possede `nom` et `parametres` mais est suivi du `metacharacter` `{` puis d'une suite de `directives` qualifiees d'`instructions` et terminee du metacharacter `}`. La block directive `server` doit a minima contenir une instruction `listen`.

Les characteres sont separes en `mots` par les `metacharacters` composes de `{};` et des espaces ` \t\n`.
Afin d'inclure d'eventuels metacharacters dans les mots, il existe deux methodes de `quoting`.
Le `quoting ""` empeche l'interruption par les metacharacters entre les deux characteres `"`.
Le `quoting \` empeche l'interruption pour le charactere suivent.

Les `espaces` sont ignores et a l'exeption de `\n` qui termine les `commentaires`.
Tout mot qui commence par `#` et qui n'est pas en `quote` est un debut de `commentaire`.


### Directives
| DIRECTIVE      |  SYNTAX .conf                  | Y ACCEDER DANS  SERVERCONFIG                                                              |  BLOC  |
| ------------- | -------------                | -------------                                                          |  -------------  |
|`server`       | /  [{}] | ServerConfig|  `main`|
|`listen`| [ADDR:PORT] ou [PORT]| `getAddress()`; `getPort()` | `server`
|`location`| [URI] [{}] | `get_location(std::string uri)` | `server`
|`alias` | [PATH]| `getDirectiveParameter(-, "alias")` | `server` ou `location`
`server_name` | [DOMAIN,...]| `getServerNames()` | `server`
|`index`| [FILENAME,...] | `getDirectiveParameters(-, "index")` | `server` ou `location`
|`error_page`| [ERROR_CODE,...] [PATH ABSOLU/custom_error.html] | `getDirectiveOutput(-, "error_page", "404")` | `server` ou `location`
|`client_max_body_size`|[BODY_SIZE]|`getDirectiveParameter(-, "client_max_body_size")`| `server` ou `location`
|`autoindex` | ['on' / 'off'] | `getDirectiveParameter(-, "autoindex")` `inDirectiveParameters(-, "autoindex", 'off')`| `server` ou `location` |
|`limit`| [GET POST DELETE] | `inDirectiveParameters(-, "limit", "GET");` | `server` ou `location` |
|`cgi`| [LANGUAGE] [INTERPRETER_PATH] | `getDirectiveOutput(-, "cgi", ".py");` | `server` ou `location` |
|`return`| [30x] [URL COMPLETE / URI_ABSOLUE] | `inDirectives(-, "return")` `getDirectiveParameters(-, "return").front()` `getDirectiveParameters(-, "return").back()` | `server` ou `location`
`client_body_path` | [PATH] | `getDirectiveParameter(-, "client_body_path")` |  `server` ou `location` |

# Class ServerConfig

Cette classe definit l'objet server-config contenant la configuration d'un bloc server.

# ServerConfig (WIP)
``` c++

//Classe de Configuration Server
//Preciser request_uri pour obtenir la configuration appropriee pour l'uri

class ServerConfig
{
 	public:

 	 	// A UTILISER

 	 	//Note: *les fonctions ont un comportement indetermine si directive_name est ""

 	 	//donne le path complet de la resssource, apres alias ou root
 	 	//A VOIR: revoyer ou non une erreur si root depasse / fichier inexistant
		std::string	getFullPath(std::string uri, int location);

                //donne l'identifiant de la location, qui est a fournir dans tous les autres appels
                int getLocation(std::string uri);

                //[DEPRECIATED]Si une error page custom est fournie, renvoie sont PATH, sinon renvoie une empty string
                 //std::string getCustomErrorPage(int loc, int errorCode);

 	 	//Renvoie le premier argument de la Directive
 	 	//Exemple: "autoindex yes;" -> getDirectiveParameter([uri], "autoindex") == "yes"
		std::string	getDirectiveParameter(int location, std::string directive_name);

 	 	//Renvoie les arguments de la Directive
		//Exemple: "error_page 404 /youdieded.html;" -> getDirectiveParameters([uri], "error_page") == {"404", "/youdieded.html"}
 	 	std::list<std::string>	getDirectiveParameters(int location, std::string directive_name);

 	 	//Verifie si l'agrument est present
 	 	//Exemple: "index GET POST DELETE;" -> inDirectiveParameters([uri], "index", "GET") == true
		bool		inDirectiveParameters(int location, std::string directive_name, std::string parameter);

		//Donne l'output pour les directives necessitant un input
		std::string     getDirectiveOutput(int location, std::string directive_name, std::string input);

		//Getter (address, port, server_name list)
		const std::string		&getAddress(void) const;
		const std::string		&getPort(void) const;
		const std::list<std::string>	&getServerNames(void) const;

		// Compare les infos requete avec le serveur
		bool		serverCmp(std::string address, std::string port, std::string server_name);

 	 	//[DEPRECIATED]La directive existe-elle dans le block ? A utiliser pour eviter les erreurs.
 	 	//Exemple: "patate 12 13;" -> inDirectives([uri], "patate") == true
	 	//bool		inDirectives(int location, std::string directive_name);

 	 	//DEBUG: A editer dans ServerConfig.cpp directement, met a jour ServerConfig independement du parsing
 	 	//Utile pour faire des tests
 	 	int	ServerConfig::_debugPlaceholder(int debug_input=0)
};

```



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


