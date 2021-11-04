# Shoe Listing (CRUD)

## User Story
### 1. As a User I want to create a shoe listing for other users to purchase
_Acceptance Criteria_
 - A link/button is displayed in the navigation for Creating a new Listing 'Sell Shoes' ( if user is logged in )
 - When clicking the link/button the user will be redirected to a create Shoe Listing form.
 - After filing the form out with title, price, description , brand , size , images and clicking the submit button the user has now created their own shoe listing
 - A message is displayed to the user indicating that the user has successfully created a shoe listing
 - the user is redirected to the products page
 - the user can then see that their new shoe listing has been created in the products page
### 2. As a User I want to be able to display an individual shoe and show its details
_Acceptance Criteria_
- In the home page all shoe Images are attached with a link to their details page 
- When a user clicks on the shoe Image 
- the user will be redirected to the shoe's details page
- the shoe's title, price, description , brand , size , images will be displayed on the page
- if the shoe listing belongs to the user then an 'edit' link/button is displayed at the bottom
- if the shoe listing does not belong to the user then a 'purchase' link/button is displayed at the bottom
### 3. As a user I want to edit a shoe listing that belongs to me
_Acceptance Criteria_
- A user clicks on a shoe listing that belongs to them
- A 'edit' link/button will be displayed at the bottom ( only if that listing belongs to the logged in user )
- When clicking the link/button the user is redirected to an edit form
- After filling out the form with either title, price, description, image, size and clicking the submit button the user has now edited their own shoe listing
- The user is redirected to the specified shoe details page
- The user can then see the changes they made to that specified shoe
### 4. As a user I want to be able to delete a shoe listing that belongs to them
_Acceptance Criteria_
- A user clicks on a shoe listing that belongs to them
- A 'edit' link/button will be displayed at the bottom ( only if that listing belongs to the logged in user )
- When clicking the link/button the user is redirected to an edit form
- At the bottom of the form is a link/button appears that says 'delete'
- After the user clicks the 'delete' link/button a message is displayed saying 'Shoe Listing has been removed'
- The user is redirected towards the home page displaying all the shoe listings

# Review (CRUD)
### 1. As a logged in user I want to be able to view all the reviews for a shoe
_Acceptance Criteria_
- A user can click on a shoe image to be redirected to the shoe's details
- At the bottom of the of the page all the reviews for the shoe will be displayed
- each review will be displayed with the username who created the review, comments , and review rating , and the image of the shoe being reviewed
- a link/button will be displayed on top of the reviews container to create a new review for that specified shoe (Only for logged in Users)
### 2. As a user I want to be able to create a new review for a shoe
_Acceptance Criteria_
- A logged in user can click on a shoe image to be redirected to the shoe's details
- At the bottom of the of the page all the reviews for the shoe will be displayed
- each review will be displayed with the username who created the review, comments ,and review rating, and image of the reviewed shoe
- a link/button will be displayed on top of the reviews container to create a new review for that specified shoe (Only for logged in 
- After the review form has been filled with its comment and rating, the user clicks on the submit button, the user has now created a new review
- the user is redirected back to the specified shoe's details page
- the user's new review will be displayed as the first review container in the reviews container
### 3. As a user I want to be able to edit a review that the user has created
_Acceptance Criteria_
- A user can click on a shoe image to be redirected to the shoe's details
- At the bottom of the of the page all the reviews for the shoe will be displayed
- each review will be displayed with the username who created the review, comments , and review rating
- If a review belongs to the user a 'edit' link/button will be displayed next to the review
- The user is redirected to a edit review form with its review data already filled inside the form and a submit button at the bottom of the form
- After the user has inputed the new data for the review ( comment & rating ) and clicked the submit button
- The user is redirected towards the specified shoe's details with the updated review in the review's container
### 4. As a user I want to be able to delete a review that the user has created
_Acceptance Criteria_
- A user can click on a shoe image to be redirected to the shoe's details
- At the bottom of the of the page all the reviews for the shoe will be displayed
- each review will be displayed with the username who created the review, comments , and review rating
- If a review belongs to the user a 'edit' link/button will be displayed next to the review
- The user is redirected towards the specified review edit page where a delete link/button can be clicked
- After the user clicks the delete button the review will be erased and the user will be redirected back to the shoe's details page
# Shopping Cart
### 1. As a user I want to be able to see all the shoes I have added to the shopping cart
- A user can click on the shopping cart link/button in the top right of the nav bar
- After the button has been clicked the user can view all the shoes the user has added to the cart
- Each item in the cart will be displayed with their image, title, and price and remove button
- At the bottom of the shopping cart container a total price and 'purchase' button will be displayed
- After the user clicks the 'purchase' button the cart then will be empty 
- All shoes inside the cart will be removed from the products page after purchased
### 2. As a user I want to be able to remove shoes I wish to not purchase 
_Acceptance Criteria_
- A user can click on the shopping cart link/button in the top right of the nav bar
- After the button has been clicked the user can view all the shoes the user has added to the cart
- Each item in the cart will be displayed with their image, title, and price
- A remove button will be displayed next to each item inside the shopping cart
- After the user clicks the remove button the shoe that was specified to be removed will be removed from the shopping cart
- The total price will then be adjusted to the correct price after a item has been removed
### 3. As a user I want to be able to add new items to my shopping cart
- A user can click on the shopping cart link/button in the top right of the nav bar
- After the button has been clicked the user can view all the shoes the user has added to the cart
- Each item in the cart will be displayed with their image, title, price , and a remove button
- After a user clicks on the add to cart button from the shoe's details page
- The newly added shoe will then be rendered inside the shopping cart
- The total price will then be updated 





