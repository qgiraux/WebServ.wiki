# Ressources

Requete http custom avec netcat :
```bash
echo -e "GET /uri HTTP/1.1\nHost: server_name\n\n" | nc localhost 80
```
Requete POST upload d'un fichier
```
echo -e "POST /myconf.conf HTTP/1.1\r\nHost: localhost:8080\r\nAccept: */*\r\nContent-Type: text/plain\r\nContent-Length: $(cat conf.conf| wc -c)\r\n\r\n$(cat conf.conf)" | nc localhost 8080
```

## Liens

### Encoding URL
Comment traduire les %XX dans les uri
https://www.w3schools.com/tags/ref_urlenc%6Fde.ASP
http://www.geekhideout.com/urlcode.shtml

### References


* RFC 9110 - HTTP Semantics

	Regroupe les aspects sémantiques de HTTP (notamment de HTTP/1.1) et les spécifications relatives aux méthodes, aux codes de statut, et aux en-têtes HTTP.
	[Lien](https://www.rfc-editor.org/rfc/rfc9110.html)

* RFC 9112 - HTTP/1.1

	Spécifie HTTP/1.1 en détaillant la syntaxe des messages, le routage, et les aspects fondamentaux du protocole.
	[Lien](https://www.rfc-editor.org/rfc/rfc9112)

* Liste des differents Content-Encoding
       [Lien](https://www.iana.org/assignments/http-parameters/http-parameters.xhtml#content-coding)


* [Understanding Nginx Server and Location Block Selection Algorithms](https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms)
* [How the web works: HTTP and CGI explained](https://www.garshol.priv.no/download/text/http-tut.html)

* [CGI explained](https://www.tutorialspoint.com/python/python_cgi_programming.htm)

* [Liste des variables CGI](https://fr.m.wikipedia.org/wiki/Variables_d%27environnement_CGI)

* [CGI in depths](https://www.sce.carleton.ca/courses/94580/CGI.html)

### Outils
* [ http request en bash pur](https://youtu.be/tSoFTD9Y8UU?si=oUisaADlMtYD8uWs)
* [HTTP 1 Vs HTTP 2 Vs HTTP 3](https://www.youtube.com/watch?v=UMwQjFzTQXw)
* [L'évolution du protocole HTTP](https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/Evolution_of_HTTP)
* [ Hurl : outil puissant pour ecrire des requetes perso](https://hurl.dev/)

