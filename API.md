**GET - /new_game**

Creates a new Gatsby instance, and returns the location and ID of it

		Response

			gatsby_url	-	Location of new Gatsby instance
			gatsby_id	-	Gatsby instance ID

**POST - /close_game**

Closes down a Gatsby instance by ID

		Request

			gatsby_id	-	Gatsby instance ID

**POST - /heartbeat**

Called by Gatsby instances at regular intervals to denote server status

		Request

			secret		-	Gatsby instance secret