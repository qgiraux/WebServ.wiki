## Syntaxe
`directive [OPTIONS...];`
Les directives doivent finir par `;`

Deux directives peuvent ouvrir des blocs : `server` et `location`.

### Exemple

```
server {
      listen 127.0.0.1:80;
      server_name www.monsite.fr monsite.fr;
      root /var/www/html;
      location /meteo {
            root /var/www/html/site_meteo;         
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
| commande      |  arguments    | Usage         |  bloc autorise                  |
| ------------- | ------------- | ------------- | -------------                    |


