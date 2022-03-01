Table merchant_periods {
  id int [pk]
  merchant_id int
  country_code int
  start_date datetime
  end_date datetime
}
# Users
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| username       | string         | not null, unique |
| email          | string         | not null, unique |
| hashedPassword | binary string  | not null         |

# Spots
| column name    | data type      |  details           |
|----------------|----------------|--------------------|
| id             | integer        | not null, PK       |
| userId         | integer        | not null, FK(Users)|
| name           | string         | not null, unique   |
| address        | string         | not null           |
| city           | string         | not null           |
| state          | string         | not null           |
| country        | string         | not null           |
| price          | decimal        | not null           |
| createdAt      | datetime       | not null           |
| updatedAt      | datetime       | not null           |

# Images
| column name    | data type      |  details            |
|----------------|----------------|---------------------|
| id             | integer        | not null, PK        |
| spotId         | integer        | not null, FK(Spots) |
| url            | string         | not null, unique    |
| createdAt      | datetime       | not null            |
| updatedAt      | datetime       | not null            |

# Bookings
| column name    | data type      |  details            |
|----------------|----------------|---------------------|
| id             | integer        | not null, PK        |
| userId         | integer        | not null, FK(Users) |
| spotId         | integer        | not null, FK(Spots) |
| startDate      | datetime       | not null            |
| endDate        | datetime       | not null            |
| createdAt      | datetime       | not null            |
| updatedAt      | datetime       | not null            |

# Reviews
| column name    | data type      |  details            |
|----------------|----------------|---------------------|
| id             | integer        | not null, PK        |
| userId         | integer        | not null, FK(Users) |
| spotId         | integer        | not null, FK(Spots) |
| review         | text           | not null            |
| createdAt      | datetime       | not null            |
| updatedAt      | datetime       | not null            |

# Messages
| column name    | data type      |  details            |
|----------------|----------------|---------------------|
| id             | integer        | not null, PK        |
| recipientId    | integer        | not null, FK(Users) |
| senderId       | integer        | not null, FK(Users) |
| spotId         | integer        | not null, FK(Spots) |
| message        | text           | not null            |
| createdAt      | datetime       | not null            |
| updatedAt      | datetime       | not null            |
