``` c++

struct header_infos
{
    int toDo;
    int bodySize;
    std::string ressourcePath; 
    std::string interpreterPath; 
    int returnCode;
    bool keepAlive;
    bool chunked;
    std::string queryParams;

    #define ERROR 1
    #define GET_CHUNK 2
    #define GET_NOTCHUNK 3
    #define POST_CHUNK 4
    #define POST_NOTCHUNK 5
    #define DELETE 6
    #define GET_CGI 7
    #define POST_CGI 8

};
```