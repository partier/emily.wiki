Emily utilizes a Heroku PostgreSQL database. Current tables and schema:

gatsby_instances

		instance_id		uuid	PRIMARY KEY
		secret			uuid	PRIMARY KEY
		url				text
		active			boolean