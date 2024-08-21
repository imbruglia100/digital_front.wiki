## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
 - When I am on the ```/signup``` page:
   - I would like to be able to enter my email, username, password, and phone number in a form
   - I would like the website to log me in upon a successful sign-up
 - When I enter invalid data on the sign-up form:
   - I would like the website to inform me of the failed constraints
   - So that I can fix them and refill forms with valid data

### Log In
- As an unregistered and unauthorized user, I want to be able to sign in for the website via a sign-in form
 - When I am on the ```/login``` page:
   - I would like to be able to enter my email or username, and password in a form
   - I would like the website to log me in upon a successful sign-in
 - When I enter invalid data on the sign-up form:
   - I would like the website to inform me of the failed constraints
   - So that I can fix them and refill forms with valid data

### Demo User
- As an unregistered and unauthorized user, I would like to easily find the demo login on both the ```/signup``` and ```/login``` pages
  - When I am on either the ```/signup``` or ```/login``` pages:\
    - I can click the demo login button to easily access the demo account
      - So I can test the site without credentials

### Log out
- As a logged-in user, I want to log out via an easy to find log out button on the navigation bar. 
  - While on any page of the site:
    - I can log out of my account and be redirected to the home screen.
      - So that I can easily log out to keep my information secure.

## 1. Store

### Create Store
- As a logged-in user, I want to be able to create contracts
  - When I'm on the ```/current/stores``` page:
    - I can click a create store button and fill out the form
      - So I can open up a store

### View Store
- As a logged-in or logged-out user, I want to be able to see all stores
  - When I'm on the ```/stores``` page:
    - I can view all stores from all users

### Edit Store
- As a logged-in user, I want to be able to edit my Store
  - When I'm on the ```/current/stores``` page:
    - I can see and click the edit button on my store
      - So I can edit a Store

### Delete Store
- As a logged-in user, I want to be able to delete my store
  - When I'm on the ```/current/stores``` page:
    - I can see and click delete on my store
      - So I can delete a store

## 2. Products

### Create Product
- As a logged-in user, I want to be able to create a Product
  - When I'm on the ```/current/stores/:storeId``` page:
    - I can click a create products button and fill out the form
      - So I can have more Products on my storefront

### View Products
- As a logged-in user or logged-out user, I want to be able to see all my Products
  - When I'm on the ```/current/stores/:storeId``` page:
    - I can see a list of all my products

### Edit Products
- As a logged-in user, I want to be able to edit a payment method
  - When I'm on the ```/current/stores/:storeId``` page:
    - I can click an edit button on the payment method I'd like to edit
      - So I can edit a payment method

### Delete Products
- As a logged-in user, I want to be able to delete a Product
  - When I'm on the ```/current/stores/:storeId``` page:
    - I can click a delete button on the product I'd like to delete
      - So I can delete a product