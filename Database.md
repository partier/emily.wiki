Emily utilizes a Heroku PostgreSQL database. Current tables and schema:

##`cards`

Base repository of all card data utilized by all games.

key|type|value
---|----|-----
`id`|`uuid`|Card UUID
`title`|`varchar`|Title copy of card
`help`|`varchar`|Help copy of card
`type`|`varchar`|Type of card

##`gatsbys`

Listing of all operating Gatsby instances.

key|type|value
---|----|-----
`id`|`uuid`|Gatsby UUID
`uesr_table`|`varchar`|Name of table containing instance user data

Will contain data about game rules et as well

##`gatsby_users_<b57_uuid>`

Current user and card list for Gatsby instance `<b57_uuid>`

key|type|value
---|----|-----
`id`|`uuid`|User UUID
`pending_card`|`uuid`|UUID of user's pending card
`last_seen`|`uuid`|UUID of last card user has confirmed viewing
`last_seen_time`|`timestamptz`|Last time user confirmed viewing card
`heartbeat`|`timestamptz`|Last time of user heartbeat