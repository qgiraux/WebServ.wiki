# Class ServerConfig

Cette classe definit l'objet server-config contenant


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
		bool get_cgi_status(std::string request_uri, std::string cgi); // est-ce-que le cgi est autorisee?
		int get_return(std::string request_uri, std::string &new_host); // renvoie -1 pas de redirection | redirection : 301 ou 302
																	  // et set la reference new_host
		std::string get_directive( std::string request_uri, std::string directive);
			// std::string get_full_ressource_path(std::string uri);
			// std::string get_client_max_body_size(std::string uri);


}

```
