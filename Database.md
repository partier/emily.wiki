Emily utilizes a Heroku PostgreSQL database. Current tables and schema:

##`cards`

Base repository of all card data utilized by all games.

key|type|value
---|----|-----
`uuid`|`uuid`|Card UUID
`title`|`varchar`|Title copy of card
`body`|`varchar`|Body copy of card
`help`|`varchar`|Help copy of card
`type`|`varchar`|Type of card

##`users`

Global user data.

key|type|value
---|----|-----
`uuid`|`uuid`|User UUID
`email_addr`|`varchar`|User e-mail
`hashed_pass`|`varchar`|Hashed user password (salt internal to bcrypt)

Can't use `email` due to reservations in Postgres

##`gatsbys`

Listing of all operating Gatsby instances.

key|type|value
---|----|-----
`uuid`|`uuid`|Gatsby UUID
`table_name`|`varchar`|Name of table containing instance user data

Will contain data about game rules et as well

##`gatsby_users_<uuid>`

Current user and card list for Gatsby instance `<uuid>`

key|type|value
---|----|-----
`uuid`|`uuid`|User UUID
`next_card`|`uuid`|UUID of user's pending card
`current_card`|`uuid`|UUID of last card user has confirmed viewing
`last_seen`|`timestamptz`|Last time user confirmed viewing card