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

##/card/\<card_b64_uuid\>

###GET

Retrieves card with specified card id. `card_b64_uuid` is a url-safe base64 encoded UUID.

Response:

key|type|value
---|----|-----
id|`string`|UUID of card
title|`string`|Title of card
body|`string`|Body copy of card
help|`string`|Help/flavor copy of the card
type|`string`|Behavior type of card
