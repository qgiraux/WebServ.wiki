### Directives
| DIRECTIVE      |  SYNTAX .conf                  | Y ACCEDER DANS  SERVERCONFIG                                                              |  BLOC  |
| ------------- | -------------                | -------------                                                          |  -------------  |
|`server`       | /  [{}] | ServerConfig|  `main`|
|`listen`| [ADDR:PORT] | `getAddress()`; `getPort()` | `server`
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

# ServerConfig
``` c++

//Classe de Configuration Server
//Preciser request_uri pour obtenir la configuration appropriee pour l'uri

class ServerConfig
{
 	public:

 	 	// A UTILISER

 	 	//donne le path complet de la resssource, apres alias ou root
		std::string	getFullPath(const std::string &decoded_uri, int location) const;

                //donne l'identifiant de la location, qui est a fournir dans tous les autres appels
                int		getLocation(const std::string &decoded_uri) const;

 	 	//Renvoie le premier argument de la Directive
 	 	//Exemple: "autoindex yes;" -> getDirectiveParameter([uri], "autoindex") == "yes"
		const std::string 	&getDirectiveParameter(int location, std::string directive_name) const;

 	 	//Renvoie les arguments de la Directive
		//Exemple: "error_page 404 /youdieded.html;" -> getDirectiveParameters([uri], "error_page") == {"404", "/youdieded.html"}
 	 	const parameters_t	&getDirectiveParameters(int location, std::string directive_name) const;

 	 	//Verifie si l'agrument est present
 	 	//Exemple: "index GET POST DELETE;" -> inDirectiveParameters([uri], "index", "GET") == true
		bool	inDirectiveParameters(\
			int location, \
			std::string directive_name, \
			std::string parameter) const;

		//Donne l'output pour les directives necessitant un input
		const std::string	&getDirectiveOutput(int location, std::string directive_name, std::string input) const;

		//Getter (address, port, server_name list)
		const std::string		&getAddress(void) const;
		const std::string		&getPort(void) const;
		const std::list<std::string>	&getServerNames(void) const;

		// Compare les infos requete avec le serveur
		bool	serverCmp(const std::string &address, const std::string &port) const;
		bool	serverCmp(const std::string &address, const std::string &port, const std::string &server_name) const;

 	 	//DEBUG: A editer dans ServerConfig.cpp directement, met a jour ServerConfig independement du parsing
 	 	//Utile pour faire des tests
 	 	int	_debugPlaceholder(int debug_input=0);
 	 	void	_debug_print(void); //
};




