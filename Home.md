## API calls:
### Add user:
* Method : POST
* URL : https://dev.jdecale.fr/api/capcodes/new
* Headers : apiKey
* Content : application/json

`{
  "id": "new",
  "address": "<matricule>",
  "alias": "<prenom nom>",
  "agency": "<agency>",
  "icon": "user",
  "color": "Black",
  "pluginconf": {
     "Pushsafer": {
      "enable": true,
      "chat": "0123456789"
    },
   "Adminbot": {}
  },
  "ignore": 0
}
`

### List users:
* Method : GET
* URL : https://dev.jdecale.fr/api/capcodes
* Headers : apiKey
* Content : application/json