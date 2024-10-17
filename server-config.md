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

Note: Le parser affiche une erreur uniquement si la fichier de configuration ne permet pas de lancer de serveur(s). Il ne produit pas d'erreur si les directives sont ambigues. Selon cette logique les nouvelles directives ecrasent les precedantes. A l'exception de `cgi` et `error_page` ou seule les paires peuvent etre changees.

Ex: `listen 127.0.0.1:80; listen 127.0.0.1:8080;` -> `listen 127.0.0.1:8080;`

Ex: `error_page 404 402 error.html; error_page 404 error404.html;` -> `error_page 402 error.html; error_page 404 error404.html;`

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




