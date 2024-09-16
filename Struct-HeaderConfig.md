``` c++
#define ERROR 1
#define GET 2
#define POST 3
#define DELETE 4
#define GET_CGI 5
#define POST_CGI 6


typedef struct s_header_infos
{
	int toDo;
	int returnCode;
	bool chunked;
	long bodySize;
	int timestamp;
	bool keepAlive;
	std::string contentType;
	int cgi_pid;
	std::string ressourcePath;
	std::string interpreterPath;
	std::string queryParams;
	int locationIndex;
	int fd_ressource;
	class ServerConfig *configServer;

} header_infos;

```