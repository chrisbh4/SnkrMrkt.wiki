## User
* GET /api/users/:id
* POST /api/users/:id
* DELETE /api/users/:id

## Shoe Listing
* A logged in and logged out user can view all the shoes available on the home page
  * GET /api/products
* A logged in user can create a new shoe listing without causing a refresh 
  * POST /api/products/new
* A logged in user can edit their own shoe's listing
  * PUT /api/products/:id
* A logged in user can delete their own shoe's listing
  * DELETE /api/products/:id

## Review 
* A logged in and logged out user can view all the reviews for a specified shoe in the shoe's details page
  * GET /api/products/:id
* A logged in user can create a new review for a specified shoe in the shoe's details page
  * POST /api/products/:id/review
* A logged in user can edit a review they created for a specified shoe in the shoe's details page
  * PUT /api/products/:id/review/:id
* a logged in user can delete a review they created for a specified shoe in the shoe's details page
  * DELETE /api/products/:id/review/:id



