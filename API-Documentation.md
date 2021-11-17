## 1. /*

### Description
Il s'agit d'une requête de type `GET`, permettant de recevoir le HTLM du site internet.

## 2. /Register

### Description
Il s'agit d'une requête de type `POST`, permettant de s'inscrire sur le site internet.

### Body de la requêter
```javascript
{
    "nom": "Charlier",
    "prenom": "François",
    "username": "Toto007",
    "email": "f.charlier@students.ephec.be",
    "password": "12345678" 
}
```

## 3. /isUserAuth

### Description
Il s'agit d'une requête de type `GET`, permettant de vérifier le Token de l'utilisateur. Si il est correct, cela renvois comme réponse "tu es authentifié"

## 4. /Login

### Description
Il s'agit d'une requête de type `POST`, permettant de se connecter au site web.

### Body de la requêter
```javascript
{
    "username": "Toto007",
    "password": "12345678", 
}
```

### Réponse
Si le nom d'utilisateur correspond à un utilisateur inscrit et que son mot de passe est correct alors cela renvois comme réponse { "auth": true } ainsi que le token de connexion