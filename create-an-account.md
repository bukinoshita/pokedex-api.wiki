## Endpoint

```
POST /registration
```

## Parameters

| Name  | Type   | Description  |
| ----- | ------ | ------------ |
| email | string | user's email |

## Example

```js
{
  "email": "bukinoshita@gmail.com"
}
```

## Response

```js
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwb2tlbW9uLmNvbSIsInN1YiI6IjU5NjUzMTU0YWJkNWI0M2YwYzkyOTZkYiIsImlhdCI6MTUwMDQxNjg4NCwiZXhwIjoxNTAxNzEyODg0fQ.KwsZHwGOLnFo7cWUVs6i2A4YpCa-lTDw2JM9iQTGnxQ",
  "user": {
    "_id": "59653154abd5b43f0c9296db",
    "updatedAt": "2017-07-15T05:17:30.077Z",
    "createdAt": "2017-07-11T20:13:08.961Z",
    "email": "bukinoshita@gmail.com",
    "bag": [
      {
        "name": "Poké ball",
        "slug": "pokeball",
        "quantity": 10,
        "_id": "5969553e143ea60c41597fe7"
      },
      {
        "name": "Great ball",
        "slug": "greatball",
        "quantity": 7,
        "_id": "5969553e143ea60c41597fe6"
      },
      {
        "name": "Ultra ball",
        "slug": "ultraball",
        "quantity": 5,
        "_id": "5969553e143ea60c41597fe5"
      },
      {
        "name": "Master ball",
        "slug": "masterball",
        "quantity": 1,
        "_id": "5969553e143ea60c41597fe4"
      }
    ],
    "pokedex": 0,
    "pokemons": [],
    "balance": 5000,
    "emailConfirmed": false
  }
}
```