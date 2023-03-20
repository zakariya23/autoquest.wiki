![image](https://user-images.githubusercontent.com/111306158/226480955-7fca918f-5cae-4648-bb92-6dd5440123fd.png)


Table users {
  id INT [pk, increment]
  email VARCHAR
  username VARCHAR
  password VARCHAR
}

Table car_listings {
  id INT [pk, increment]
  user_id INT [ref: > users.id]
  make VARCHAR
  model VARCHAR
  year INT
  trim VARCHAR
  body_type VARCHAR
  exterior_color VARCHAR
  interior_color VARCHAR
  mileage INT
  created_at TIMESTAMP
  updated_at TIMESTAMP
}

Table car_photos {
  id INT [pk, increment]
  car_listing_id INT [ref: > car_listings.id]
  photo_url VARCHAR
}

Table reviews {
  id INT [pk, increment]
  user_id INT [ref: > users.id]
  car_listing_id INT [ref: > car_listings.id]
  rating INT
  review_text TEXT
  created_at TIMESTAMP
  updated_at TIMESTAMP
}
