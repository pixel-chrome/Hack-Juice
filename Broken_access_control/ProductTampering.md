il faut modifier une description donc récupérer la méthode get de api/products et la transformer en :
PUT /api/products/9/ HTTP/2
donc avec un put, et on ajoute : 

{
"description":"<a href=\"https://owasp.slack.com\" target=\"_blank\">More...</a>"
}

pour que ca devienne du HTML en bien :D