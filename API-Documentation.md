The Charkoots API is organized around REST. The API has predictable resource
oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded
responses, and uses standard HTTP response codes and verbs.

These API routes are not user-facing and should only be used by developers.

Quick Links:
- [Users](#users)
- [Orders](#orders)
- [Boards](#boards)

---

## Users

Endpoints for the `Users` resource:
- `Users`
  - [Log In](#log-in) - `POST /api/auth/login`
  - [Sign Up](#sign-up) - `POST /api/auth/signup`
  - [Log Out](#log-out) - `GET /api/auth/logout`
  - [Authenticate](#authenticate) - `GET /api/auth`
  - [Unauthorized](#unauthorized) - `GET /api/auth/unauthorized`
  - [Retrieve All Users](#retrieve-all-users) - `GET /api/users`
  - [Retrieve Single User](#retrieve-single-user) - `GET /api/users/:id`
- `Users_Orders`
  - [Retrieve All Orders from a Single User](#retrieve-all-orders-from-a-single-user) - `GET /api/users/:id/orders`
  - [Retrieve a Single Order from a Single User](#retrieve-a-single-order-from-a-single-user) - `GET /api/users/:id/orders`
  - [Add an Order to a User](#add-an-order-to-a-user) - `POST /api/users/:id/orders`
  - [Delete a User Order](#delete-a-user-order) - `DELETE /api/users/:id/orders`

---

### Log In

_Logs an existing user into the application_

#### `POST /api/auth/login`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `email`      | `string` | `email` of the user logging in               | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an [errors object](#errors-object) otherwise.

---

### Sign Up

_Creates a new user and logs them into the application_

#### `POST /api/auth/signup`

#### Body Parameters

| Parameter     | Type      | Description                         | Notes             |
| :------------ | :-------- | :---------------------------------- | :-----------------|
| `email`       | `string`  | Desired `email` of the new user     | required, unique  |
| `password`    | `string`  | Desired `password` of the new user  | required          |
| `first_name`  | `string`  | `first_name` of the new user        | required          |
| `last_name`   | `string`  | `first_name` of the new user        | required          |
| `address1`    | `string`  | `address1` of the new user          | required          |
| `address2`    | `string`  | `address2` of the new user          | required          |
| `city`        | `string`  | `city` of the new user              | required          |
| `state`       | `string`  | `state` of the new user             | required          |
| `zipcode`     | `integer` | `zipcode` of the new user           | required          |


#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an [errors object](#errors-object) otherwise.

---

### Log Out

_Logs out the current user_

#### `GET /api/auth/logout`

#### Returns

Returns a [logged out](#logged-out-message) message.

---

### Authenticate

_Authenticates a user_

#### `GET /api/auth/`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |


#### Returns

Returns a [current user object](#current-user-object) if successful, and returns an [errors object](#errors-object)
otherwise.

---

### Unauthorized

_Returns unauthorized JSON when flask-login authentication fails_

#### `GET /api/auth/unauthorized`

#### Returns

Returns an [errors object](#errors-object).

---

### Retrieve All Users

_Returns all users stored in the database._

#### `GET /api/users`

#### Returns

Returns an array of [user object](#user-object)s.

---

### Retrieve Single User

_Returns user specified by id provided in URL_

#### `GET /api/users/:id`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns a [user object](#user-object).

---

### Retrieve All Orders from a Single User

_Returns all orders submitted from a single user_

#### `GET /api/users/:id/orders`

#### Path Parameters

| Parameter | Type | Description                        | Notes    |
| :-------- | :--- | :----------------------------------| :------- |
| `id`      | `ID` | `id` of the user to retrieve from  | required |

#### Returns

Returns an array of [order object](#order-object)s if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Retrieve a Single Order from a Single User

_Returns a single order submitted from a single user_

#### `GET /api/users/:id1/orders/:id2`

#### Path Parameters

| Parameter  | Type | Description                        | Notes    |
| :--------- | :--- | :----------------------------------| :------- |
| `id1`      | `ID` | `id` of the user                   | required |
| `id2`      | `ID` | `id` of the order to retrieve      | required |

#### Returns

Returns the [order object](#rsvp-object) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Add an Order to a User

_Creates an association between an order and a user_

#### `POST /api/users/:id1/orders/:id2`

#### Path Parameters

| Parameter  | Type | Description                        | Notes    |
| :--------- | :--- | :----------------------------------| :------- |
| `id1`      | `ID` | `id` of the user                   | required |
| `id2`      | `ID` | `id` of the order to add           | required |

#### Returns

Returns a [success message](#success-message) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Delete a User Order

_Creates an association between an order and a user_

#### `DELETE /api/users/:id1/orders/:id2`

#### Path Parameters

| Parameter  | Type | Description                        | Notes    |
| :--------- | :--- | :----------------------------------| :------- |
| `id1`      | `ID` | `id` of the user                   | required |
| `id2`      | `ID` | `id` of the order to delete        | required |

#### Returns

Returns a [success message](#success-message) if successful,
and returns an [errors object](#errors-object) otherwise.

---


## Orders

Endpoints for the `Orders` resource:
- `Orders`
  - [Retrieve All Orders](#retrieve-all-orders) - `GET /api/orders`
  - [Retrieve a Single Order](#retrieve-a-single-order) - `GET /api/orders/:id`
  - [Create an Order](#create-an-order) - `POST /api/orders`
  - [Edit an Order](#edit-an-order) - `PUT /api/orders/:id`
  - [Delete an Order](#delete-an-order) - `DELETE /api/orders/:id`
- `Wines`
  - [Retrieve a Wine for an Order](#retrieve-a-wine-for-an-order) - `POST /api/orders/:id/wine`
---

### Retrieve All Orders

_Retrieves all the orders_

#### `GET /api/orders`

#### Returns

Returns an array of [order object](#order-object)s if successful,
and returns an [errors object](#errors-object) otherwise

---

### Retrieve a Single Order

_Retrieves a single order with the specified id_

#### `GET /api/orders/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the order to retrieve | required |

#### Returns

Returns a [order object](#order-object) if successful,
and returns an [errors object](#errors-object) otherwise

---

### Create an Order

_Creates a new order_

#### `POST /api/orders`

#### Body Parameters

| Parameter           |        Type        | Description                                            | Notes    |
| :-------------------| :----------------: | :----------------------------------------------------- | :------- |
| `board_id`          |     `integer`      | `board_id` of the order being created                  | required |
| `wine_id`           |     `integer`      | `wine_id` of the order being created                   | required |
| `shipping_address1` |     `string`       | `shipping_address1` of the order being created         | required |
| `shipping_address2` |     `string`       | `shipping_address2` of the order being created         | required |
| `shipping_city`     |     `string`       | `shipping_city` of the order being created             | required |
| `shipping_state`    |     `string`       | `shipping_state` of the order being created            | required |
| `shipping_zipcode`  |     `string`       | `shipping_zipcode` of the order being created          | required |

#### Returns

Returns the created [order object](#order-object) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Edit an Order

_Edits an existing order of the current user, **requires authentication with a__cookie**_

#### `PUT /api/orders/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the order to edit | required |

#### Body Parameters

| Parameter           |        Type        | Description                                            | Notes    |
| :-------------------| :----------------: | :----------------------------------------------------- | :------- |
| `board_id`          |     `integer`      | `board_id` of the order being created                  | required |
| `wine_id`           |     `integer`      | `wine_id` of the order being created                   | required |
| `shipping_address1` |     `string`       | `shipping_address1` of the order being created         | required |
| `shipping_address2` |     `string`       | `shipping_address2` of the order being created         | required |
| `shipping_city`     |     `string`       | `shipping_city` of the order being created             | required |
| `shipping_state`    |     `string`       | `shipping_state` of the order being created            | required |
| `shipping_zipcode`  |     `string`       | `shipping_zipcode` of the order being created          | required |

#### Returns

Returns the edited [order object](#order-object) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Delete an Order

_Deletes an existing order of the current user, **requires authentication with a__cookie**_

#### `DELETE /api/orders/:id`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :-------------------------- | :------- |
| `id`      | `ID` | `id` of the order to delete | required |

#### Returns

Returns a [success message](#success-message) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Retrieve a Wine for an Order

_Returns a paired wine of an order_

#### `GET api/orders/:id/wine/`

#### Path Parameters

| Parameter  | Type | Description                              | Notes    |
| :--------- | :--- | :----------------------------------------| :------- |
| `id`       | `ID` | `id` of the order to retrieve wine from  | required |

#### Returns

Returns a [wine object](#wine-object) if successful,
and returns an [errors object](#errors-object) otherwise.

---

## Boards

Endpoints for the `Boards` resource:

- `Boards`
  - [Retrieve All Boards](#retrieve-all-Boards) - `GET /api/boards`
  - [Retrieve a Single Board](#retrieve-a-single-board) - `GET /api/boards/:id`
  - [Create a Board](#create-an-board) - `POST /api/boards`
  - [Edit a Board](#edit-an-board) - `PUT /api/boards/:id`
  - [Delete a Board](#delete-an-board) - `DELETE /api/boards/:id`
- `Board_Items`
  - [Retrieve All Board Items for a Single Board](#retrieve-all-board-items-for-a-single-board) - `GET /api/boards/:id/items`

---

### Retrieve All Boards

_Retrieves all the boards_

#### `GET /api/boards`

#### Returns

Returns an array of [board object](#board-object)s if successful,
and returns an [errors object](#errors-object) otherwise

---

### Retrieve a Single Board

_Retrieves a single board with the specified id_

#### `GET /api/boards/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the board to retrieve | required |

#### Returns

Returns an [board object](#board-object) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Create a Board

_Create a new board_

#### `POST /api/boards`

#### Body Parameters

| Parameter           |        Type        | Description                                            | Notes    |
| :-------------------| :----------------: | :----------------------------------------------------- | :------- |
| `board_name`        |     `string`       | `board_name` of the board being created                | required |
| `board_description` |     `textarea`     | `board_description` of the board being created         | required |
| `board_cost`        |     `integer`      | `board_cost` of the board being created                | required |
| `meat1`             |     `integer`      | `id` of `meats` type `board_item`                      | required |
| `meat2`             |     `integer`      | `id` of `meats` type `board_item`                      | required |
| `meat3`             |     `integer`      | `id` of `meats` type `board_item`                      | required |
| `cheese1`           |     `integer`      | `id` of `cheeses` type `board_item`                    | required |
| `cheese2`           |     `integer`      | `id` of `cheeses` type `board_item`                    | required |
| `cheese3`           |     `integer`      | `id` of `cheeses` type `board_item`                    | required |
| `cracker`           |     `integer`      | `id` of `crackers` type `board_item`                   | required |
| `fruit`             |     `integer`      | `id` of `fruits` type `board_item`                     | required |
| `nut`               |     `integer`      | `id` of `nuts` type `board_item`                       | required |
| `spread`            |     `integer`      | `id` of `spreads` type `board_item`                    | required |

#### Returns

Returns the created [board object](#board-object) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Edit a board

_Edits an existing board of the current user, **requires authentication with a__cookie**_

#### `PUT /api/boards/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the board to edit | required |

#### Body Parameters

| Parameter           |        Type        | Description                                            | Notes    |
| :-------------------| :----------------: | :----------------------------------------------------- | :------- |
| `board_name`        |     `string`       | `board_name` of the board being created                | required |
| `board_description` |     `textarea`     | `board_description` of the board being created         | required |
| `board_cost`        |     `integer`      | `board_cost` of the board being created                | required |
| `meat1`             |     `integer`      | `id` of `meats` type `board_item`                      | required |
| `meat2`             |     `integer`      | `id` of `meats` type `board_item`                      | required |
| `meat3`             |     `integer`      | `id` of `meats` type `board_item`                      | required |
| `cheese1`           |     `integer`      | `id` of `cheeses` type `board_item`                    | required |
| `cheese2`           |     `integer`      | `id` of `cheeses` type `board_item`                    | required |
| `cheese3`           |     `integer`      | `id` of `cheeses` type `board_item`                    | required |
| `cracker`           |     `integer`      | `id` of `crackers` type `board_item`                   | required |
| `fruit`             |     `integer`      | `id` of `fruits` type `board_item`                     | required |
| `nut`               |     `integer`      | `id` of `nuts` type `board_item`                       | required |
| `spread`            |     `integer`      | `id` of `spreads` type `board_item`                    | required |

#### Returns

Returns the edited [board object](#board-object) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Delete a Board

_Deletes an existing board of the current user, **requires authentication with a__cookie**_

#### `DELETE /api/boards/:id`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :------------------------   | :------- |
| `id`      | `ID` | `id` of the board to delete | required |

#### Returns

Returns a [success message](#success-message) if successful,
and returns an [errors object](#errors-object) otherwise.

---

### Retrieve All Board Items for a Single Board

_Retrieves all the board items for a single board_

#### `GET /api/boards/:id/items`

#### Returns

Returns an array of [board_items object](#board_items-object)s if successful,
and returns an [errors object](#errors-object) otherwise

---

## Objects

### Current User Object

```json
{
  "id": 1,
  "email": "mace_windu@charkoots.com",
  "first_name": "Mace",
  "last_name": "Windu",
  "address1": "1600 Temple Rd",
  "address2": "Suite 16",
  "City": "Coruscant",
  "State": "NJ",
  "zipcode": "07913"
}
```

### User Object

```json
{
  "id": 1,
  "email": "mace_windu@charkoots.com",
  "first_name": "Mace",
  "last_name": "Windu",
  "address1": "1600 Temple Rd",
  "address2": "Suite 16",
  "City": "Coruscant",
  "State": "NJ",
  "zipcode": "07913"
}
```

### Success Message

```json
{
  "message": "success"
}
```

### Logged Out Message

```json
{
  "message": "User logged out"
}
```

### Errors Object

```json
{
  "errors": "Error occured"
}
```

### Order Object

```json
{
  "id": 41,
  "board_id": 1,
  "wine_id": 1,
  "shipping_address1": "1600 Temple Rd",
  "shipping_address2": "Suite 16",
  "shipping_City": "Coruscant",
  "shipping_State": "NJ",
  "shipping_zipcode": "07913"
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
}
```

### Board Object

```json
{
  "id": 23,
  "board_name": "Mama Maglione",
  "board_description": "We don't know who she is, but doesn't she sound so warm and hospitable? Ingredients: Prosciutto, Soppressata, Pepperoni, Gouda, Manchego, Gruyere, Croccatini, Olives, Pistachio, Fig Jam"
  "meat1": 1,
  "meat2": 4,
  "meat3": 6,
  "cheese1": 3,
  "cheese2": 6,
  "cheese3": 4,
  "cracker": 1,
  "fruit": 6,
  "nut": 3,
  "spread": 3,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
}
```

### Board_Items Object

```json
{
  "id": 10,
  "item_type": "meats",
  "item_name": "Prosciutto",
  "item_image": "https://www.parmashop.com/media/catalog/product//p/r/prosciutto_di_parma_piece_sliced.jpg",
  "item_description": "a thinly-sliced Italian dry-cured ham. Slap a few of the leftovers on a hot griddle, and you got yourself an amazing breakfast, but who has leftovers?",
  "boldness": 4,
  "sharpness": 1,
  "saltiness": 5,
  "spiciness": 0,
  "sweetness": 1
}
```

### Wine Object

```json
{
  "id": 10,
  "wine_type": "cabernet",
  "wine_name": "Chateau Lafite Pauilac",
  "wine_image" "https://media.winefolly.com/chateau-laftite-rothschild-1982-best-bordeaux-history.jpg",
  "wine_description": "How can we afford this wine at this price? Easy, it's called wishful thinking. Taste Profile: Bold, Tannic, Dry, Acidic with Oaky, Earthy, Blackfruit notes",
  "boldness": 4,
  "sharpness": 5,
  "saltiness": 0,
  "spiciness": 2,
  "sweetness": 1
}
```
