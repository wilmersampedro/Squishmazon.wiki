# User Stories
## Users
### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up modal.
  * When I'm on the ```/``` page with the signup modal open:
    - I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form modal.
  - When I'm on the ```/``` page with the login form modal open:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form. So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-in form modal:
     - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.
### Demo User
  - As an unregistered and unauthorized user, I would like an easy to find and clear button on the login modal to allow me to visit the site as a guest without signing up or logging in.
  - I can click on a demo user button to log me in and allow me access as a normal user, so that I can test the site's features and functionality without needing to stop and enter credentials

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
     - I can log out of my account and be redirected to the ```/``` page displaying all the products
     - So that I can easily log out to keep my information secure.

## Products
### Create Products
- As a logged in user, I want to be able to create new Products.
  - When I'm on the ```/my-products``` page:
    - I can click on a ```add new product``` button to open a modal where I can fill out the form with the necessary fields
    - So that I can have my product displayed to be sold. 

### Viewing Products
- As a logged in or logged out user, I want to be able to view products to be sold. 
  - When I'm on the ```/``` page:
    - I can view a tile list of all the products for sale along with their ratings/price
- As a logged in or logged out user, I want to be ale to view a specific product page, which includes at least one image, star rating, as well as its associated reviews. 
  - When I'm on the ```/products/:id``` page: 
    -I can view the details of the product and its reviews. 

### Updating Products
- As a logged in user, I want to be able to edit my product's details by clicking an edit button associated with the product in a 'Manage my products' page. 
  - When I'm on the ```/my-products``` page:
    - I can view all of the products I've listed to sell, in a similar layout to the landing page. 
    - I can click on an "Edit" button that will open a modal, pre-populated with the product's details, where I can make permanent changes to the product I posted. 

### Deleting Products
- As a logged in user, I want to be able to delete my products by clicking a delete button associated with my product in a 'Manage my products' page. 
  - When I'm on the ```/my-products``` page:
    - I can click "Delete" to permanently delete my product I have posted.
    - So if I no longer want to sell that product, I can easily remove it. 

## Reviews

### Create Reviews
- As a logged in user, I want to be able to post new reviews.
  - When I'm on the ```/products/:id``` page: 
    - I should be able to click on the "Post your review!" button.
    - I can write and submit my review for a product.
    - I can only do this if the product is not being sold by me and if I have not previously reviewed the product. 
    - So that I can share my thoughts/opinions on a product

### Viewing Reviews
- As a logged in or logged out user, I want to be able to view all the reviews for a product on the product page
  - When I'm on the ```/products/:id``` page:
    - I can view all the reviews posted for that particular product. 
    - So that I can see what others think about this product. 

### Updating Reviews
- As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with my review.
  - When I'm on the ```/products/:id``` page: 
    - I can click "Edit" button on a review that belongs to me to make an edit to my review I posted. 
    - So that I can fix any errors I made. 

### Deleting Reviews
- As a logged in user, I want to be able to delete my reviews by clicking a delete button associated with the review
  - When I'm on the ```/products/:id``` page:
    - I can click "delete" to permanently delete a review I have posted.
      - So that when I change my mind about leaving a review, I can easily remove it. 

