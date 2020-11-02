## API calls
### Add user
* Method : POST
* URL : https://dev.jdecale.fr/api/capcodes/new
* Headers : apiKey
* Content : application/json

`{
  "id": "new",
  "address": "0688700",
  "alias": "username",
  "agency": "agency",
  "icon": "user",
  "color": "Black",
  "pluginconf": {
    "Pushsafer": {
      "enable": true,
      "priority": "0",
      "device": "deviceid",
      "sound": "5"
    }
  },
  "ignore": 0
}
`

### List users
* Method : GET
* URL : https://dev.jdecale.fr/api/capcodes
* Headers : apiKey
* Content : application/json

### Update user
* Method : GET
* URL : https://dev.jdecale.fr/api/capcodes/id
* Headers : apiKey
* Content : application/json

`{
  "id": "id",
  "address": "0688700",
  "alias": "username",
  "agency": "agency",
  "icon": "user",
  "color": "Black",
  "pluginconf": {
    "Pushsafer": {
      "enable": true,
      "priority": "0",
      "device": "deviceid",
      "sound": "5"
    }
  },
  "ignore": 0
}
`