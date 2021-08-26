## User
| Column Name | Data Type  |  Details |
|:-----------:|:----------:|:--------:|
|      id     |   integer  |    PK    |
|     name    |   string   | not null |
|   username  |   string   | not null |
|   address   |   string   | not null |
|  updatedAt |    date    | not null |
|  createdAt |    date    | not null |

## Shoe Listing
| Column Name | Data Type |  Details |
|:-----------:|:---------:|:--------:|
|     id      |  integer  |    pk    |
|   sellerId  |  integer  |    fk    |
|    title    |   string  | not null |
|   shoeSize  |  integer  | not null |
|    price    |  decimal  | not null |
| image | text | null
|  updatedAt |    date   | not null |
|  createdAt |    date   | not null |
* SellerId references User.Id

## Review
| Column Name | Data Type |  Details |
|:-----------:|:---------:|:--------:|
|      id     |  integer  |    pk    |
|    shoeId   |  integer  |    fk    |
|    userId   |  integer  |    fk    |
|   comment   |   string  | not null |
|    rating   |  integer  | not null |
|    image    |    url    |   null   |
|  updatedAt  |    date   | not null |
|  createdAt  |    date   | not null |
* shoeId references Shoe.id
* userId references User.id

## Order
|   Column Name  | Data Type |  Detials |
|:--------------:|:---------:|:--------:|
|       id       |  integer  |    pk    |
|    sellerId    |   intger  |    fk    |
| shippingOption |  integer  | not null |
|     address    |   string  | not null |
|   updatedAt   |    date   | not null |
|   createdAt   |    date   | not null |
* sellerId references Shoe.sellerId
