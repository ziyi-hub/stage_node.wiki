Voici la page pour le requêtage:

Pour l'inscription:
http://localhost:3333/auth/signup

POST
body => json
{
    "pseudo": "kevin2",
    "email": "kevin@gmaill.com",
    "password": "erezrze",
    "event": 0,
    "claw": 0,
    "king": 0,
    "exchange": 0,
    "rewardLevel": ""
}

reponse => access token

---

Pour la connexion:
http://localhost:3333/auth/signin
POST

body=>json:
{
    "pseudo": "kevin2",
    "password": "erezrze"
}

reponse => access token
