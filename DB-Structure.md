## Users
* id
  * Identifiant auto incrémenté de l'utilisateur
* first_name
* last_name
* email
* username
* password
  * Hashed avec un salt + sha256
* bio
* gender
  * male, female or other
* sexual orientation
  * heterosexual, homosexual, bisexual
* birthdate
* geohash
* heat_score
* online
* date_joined
* date_lastseen
* deleted
* tags
  * json avec liste de tags pré définis true ou false avec function call from mysql


## Messages
* id
* from
* to
* content
* like
* seen
* timestamp

## Interactions
* id
* user_a: id
* user_b: id
* a_like_b: bool
* b_like_a: bool
* is_match: bool
* match_timestamp

## Blocked users
* id
* from
* to
* reason
* timestamp
* fake user ? : bool

## Profile pictures
* id
* user
* image number (numero d'image/placement d'ordre des images)
* is principal image