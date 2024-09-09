## Syntaxe
`directive [OPTIONS...];`
Les directives doivent finir par `;`

Deux directives peuvent ouvrir des blocs : `server` et `location`.

### Exemple

```
server {
      listen 127.0.0.1:80;
      server_name www.monsite.fr monsite.fr;
      alias /var/www/html;
      location /meteo {
            alias /var/www/html/site_meteo;         
      }
     location / {
            autoindex on;
      }

}
```
### Priorite
Deux niveaux de priorite : `server` et `location`.
`server` : le setting va s'appliquer a toutes les location du server.
`location` : le setting ne va s'appliquer que si la location 'matche' et va **surcharger** le setting server preexistant.


### Mots-cles
| commande      |  arguments                   | fonction                                                               |  bloc autorise |
| ------------- | -------------                | -------------                                                          |  -------------  |
|`server`       | aucun [BLOC]    | Ouvre un bloc server. Un bloc server doit contenir au moins un `listen`|  aucun(toplevel)|
|`listen`| [ADDR:PORT] ou [PORT]| Configure le couple addresse:port sur lequel le serveur va ecouter. Il doit y avoir au moins un `listen` par bloc `server`. Si l'addresse n'est pas fournie, le serveur ecoute sur toutes les addresses disponibles | `server` uniquement 
|`location`| [URI] [BLOC] | Definit un ensemble de regles valables pour une URI specifique. Toutes les instructions a l'interieur d'un bloc location surchargent les instructions precedentes dans le bloc server | `server` uniquement
|`alias` | 