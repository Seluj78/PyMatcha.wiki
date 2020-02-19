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
* birthdate
* geohash
* heat_score
* online
* date_joined
* date_lastseen
* deleted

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