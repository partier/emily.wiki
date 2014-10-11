#Headers

Clients are expected to provide the following headers in all requests to server

key|value
---|-----
`Authorization`|Base64 encoding of user's UUID
`Accept`|`application/json; version=1`
`User-Agent`|Agent identification for tracking

#Endpoints

##/card

###GET

Retrieves a new card

Response:

key|type|value
---|----|-----
id|`string`|UUID of card
title|`string`|Title of card
body|`string`|Body copy of card
help|`string`|Help/flavor copy of the card
type|`string`|Behavior type of card

##/card/\<card_b57_uuid\>

###GET

Retrieves card with specified card id. `card_b57_uuid` is a url-safe base57 encoded UUID.

Response:

key|type|value
---|----|-----
id|`string`|UUID of card
title|`string`|Title of card
body|`string`|Body copy of card
help|`string`|Help/flavor copy of the card
type|`string`|Behavior type of card

##/redirect

###GET

Redirects to a randomly select `/card/<card_b57_uuid>` endpoint. Used to test client redirection behaviors.
