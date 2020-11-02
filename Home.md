## New API features:
### Add user:
Method : POST
URL : https://dev.jdecale.fr/api/capcodes/new
Headers : apiKey : <APIKEY>
Content : application/json

`{`
  `"id": "new",`
  `"address": "<matricule>",`
  `"alias": "<Prenom NOM>",`
  `"agency": "<Agency>",`
  `"icon": "user",`
  `"color": "Black",`
  `"pluginconf": {`
     `"Pushsafer": {`
      `"enable": true,`
      `"chat": "0123456789"`
    `},`
   `"Adminbot": {}`
  `},`
  `"ignore": 0`
`}`



