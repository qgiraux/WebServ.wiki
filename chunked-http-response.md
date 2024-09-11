### Pour faire une envoi par chunk :
* set event.events = EPOLLOUT | EPOLLET (set la socket pour l'envoi de donnees)
* creer une structure State qui contient : 
> * un bool "header_sent", initialise a False
> * un int "chunk_index", qui regarde a quel chunk on en est
> un char* "chunks[]",  qui pour chaque ligne contient un chunk de taille size, precede par "size\r" et termine par "/r/n". la derniere ligne du tableau doit etre "0/r/n/r/n"

* Loader le fichier a envoyer dans *chunk[]

* creer une fonction pour send, qui retourne un booleen false tant qu'il reste des chunks a envoyer. Dans cette fonction :
>* envoyer le header, qui doit contenir la ligne "Transfer-Encoding: chunked\r\n" si State.header_sent = False, et le set a True
>* envoyer le prochain chunk State.chunk[chunk_index] et incrementer le chunk_index
>* return True si le chunk envoye est "0/r/n/r/n"
* si on a un return True, set event.events = EPOLLIN | EPOLLET (set la socket pour l'ecoute de donnees entrantes)

