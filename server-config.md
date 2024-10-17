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
Au moins une `directive block` est située dans le mauvais bloc;
Au moins une `directive simple` est inconnue.

Tout autre cas est indéfini et est susceptible d’être changé.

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




