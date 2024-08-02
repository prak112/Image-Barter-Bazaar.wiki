<h1 align="center"> Information about 🎨 <i>Image Barter Bazaar</i> 📸 </h1>

<hr>
<hr>

# Contents
- [Walkthrough](#walkthrough)
- [Resources](#resources)

</br>
<hr>

# Walkthrough
## User Login/Sign Up
  - Login/Signup includes User Authentication & Authorization
  - System(database and Backend) authenticates and authorizes User based on their credentials
  - Upon successful authentication, Users/Customers can 
    - View or edit their profiles, 
    - Browse or search for products and
    - Proceed to [**Checkout**](#checkout) to barter an image in exchange for the images they would like to own
<!--- To insert images :
[[/images/path/to/image.ext|ALT TEXT]]
--->

- **User *login* page**
[[/images/screenshots/login.png|Login Page]]

- **User *registration* page** ( logo and text remain the same for sign up page as well )
[[images/screenshots/signup.png|Sign Up Page]]

<br>

## Home Page
  - Customers once authenticated will be welcomed with their name
  - Home page consists of :
    - 'Photo' & 'Art of the Day' images,
    - Images related to 'Theme of the Day'
  - If unauthenticated Users access the **Home** page they will be redirected to *Login* upon doing either of the following actions :
    - add image to Cart, Or
    - access [**Checkout**](#checkout)
  - Unauthenticated Users can still :
    - search for images using the Search bar,
    - browse images in 'Products'

- **Non-User *Home* page**
[[/images/screenshots/home-nonUser.png|Non-User Home page]]


- **User *Home* page** 
[[/images/screenshots/home-user.png|User Home page]]

<br>

## Products
  - *Images*
    - 'Photo' & 'Art of the Day' images,
    - Authenticated and Unauthenticated Users can access all images using *Search Filters*
    - Only verified Users/Customers can add items to *Cart* and *Checkout* for payment
  - *Search Filters*
    - Authenticated and Unauthenticated Users can filter images by - *Image Theme, Image Type & Artist*
  - *Cart*
    - After authentication, Customer can :
      - add/remove items 
      - access *Checkout* to purchase added products
  - *Inventory*
    - Only Admin has access
    - All Users/Customers information is accessible
    - All images information is accessible
    - All Carted items & Orders are accessible

- **Filter images by Type, Theme and Artist**
[[/images/screenshots/products.png|Products page]]

<br>

### Checkout
  - Displays all items added to *Cart*
  - Provides options to 'Change Quantity' or 'Remove', default quantity is 1
  - Provides options to 'Continue Shopping' or 'Proceed to Payment'

- **Checkout view of verified Customer**
[[/images/screenshots/checkout.png|Checkout]]

<br>

### Payment Gateway
  - Final display of all items added to Cart with quantity
  - Provides options to 'Remove'
  - Explains payment procedure
  - Information about payment is to be filled in the form
  - Upon successful payment, redirects to *Home* page with success message

- **Payment view - payment procedure & items summary**
[[/images/screenshots/payment1.png|Payment summary]]

- **Payment view - payment information**
[[/images/screenshots/payment2.png|Payment details]]

- **Successful Payment view - order & payment confirmation message**
[[/images/screenshots/payment-success.png|Payment success message]]

<br>
<hr>

> _Demo video_

*...production in progress...*

<br>
<hr>

# Features Implemented
## Project Design
- [X] Define project directories and files
- [X] Use Figma to build ecommerce store design
- Resources: Figma

## Project Setup and HTML/CSS
- [X] Project Setup: Create a Django project.
- [X] HTML/CSS: Review and strengthen HTML and CSS skills.
- Resources: Online HTML/CSS tutorials, Django documentation.

## Django Fundamentals
- [X] Django Basics: Learn about Django's project structure, settings, and apps.
- [X] Models: Create Django models for products and categories.
- Resources: Official Django documentation.

## Django Views and Templates
- [X] Views: Create views to render product listings and detail pages.
- [X] Templates: Build HTML templates for product pages.
- Resources: Django documentation on views and templates.

## User Authentication
- [X] User Authentication: Implement user registration and login functionality.
- [X] Custom User Model: Create a custom user model with additional fields.
- Resources: Django documentation on User authentication.

<br>
<hr>


# Resources
- Django
  - [Official Django Documentation](https://docs.djangoproject.com/)
  - [CS50 Web Programming](https://cs50.harvard.edu/web/2020/weeks/3/)
  - [Mozilla Developer Network (MDN) - Django tutorial](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django)

- SQLite
  - [Official SQLite Documentation](https://www.sqlite.org/docs.html)


<br>
<hr>