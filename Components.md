## Homepage `/` 
### Contains:
- Navigation bar (available throughout the application) with:
  - `/orders` and `/menus` tabs
  - `User` and `Order` icons
- Image links to the latest curated Charkoot boards
- Brief introduction to how _Perfect Wine_ pairing works
- `START YOUR ORDER` button, that will initiate ordering sequence

### Functionality:
- Image links will redirect to _curated_ tab under menu navbar
- Splash page for all visitors (guests & logged-in users)

---

## Menu Page `/menus`
### Contains:
- internal navbar to toggle each section of a menu
- `START YOUR ORDER` button, that will initiate ordering sequence
- Table display of all available board items, with `INFO` button to redirect to corresponding tabs
- Card display of curated Charkoot boards, with `START YOUR ORDER` button to initiate ordering sequence

### Functionality:
- Acts as a homepage for all curated Charkoot boards and board items
- Available for all visitors

---

## Curated Page `/menus/curated`
### Contains:
- Charkoot board name, image, description and statistics
- `CUSTOMIZE` button that will initiate ordering sequence, with selected Charkoot board to customize

### Functionality:
- Acts as a reference page to all available Charkoot boards and its stats

---

## Board Items Page `/menus/meats` , `/menus/cheeses` , etc. 
### Contains:
- Item name, image description and statistics

### Functionality:
- Acts as a reference page to all available board items, divided by item types

---

## Login `/login`
### Contains:
- Text field for user email address and password
- `Login` button
- `Demo Login` button, for demo user login

### Functionality:
- Authenticates and logs in a user
- Visitors can log in as a demo user
- _Don't have an account?_ link to `/signup`

---

## Create Your Account `/signup`
### Contains:
- Form for user information
- `Login` button

## Functionality:
- Creates a new user
- Authenticates valid data entry and log in as newly created user
- Redirect to `/orders`

---

## Start Your Order `/orders`
### Contains:
- `BUILD YOUR OWN` button to initiate custom ordering sequence, with empty board
- Card display of curated Charkoot Boards
   - `ADD TO ORDER` button to skip custom ordering sequence, redirect to `/orders/:id/wine`
   - `CUSTOMIZE` button to initiate custom ordering sequence, with board items pre-selected

### Ordering Sequence `/orders/`
- Popup window to create new Charkoots board or Customize existing board:
   1. Progress bar of board items
   1. Visual representation of each board items rendering
   1. Table of radio button with board items for appropriate stage of progress
   1. `PREVIOUS` and `NEXT` button to navigate progress
   1. `SUBMIT` button at the end of progress bar to add Charkoot board to order and redirect to _Perfect Wine_ pairing `/orders/:id/wine`

## Functionality:
- Creates, customizes, or adds board to order with interactive popup feature
   
---

## _Perfect Wine_ `/orders/:id/wine`
### Contains:
- Image rendering of Charkoot board in order created in previous step
- Table rendering of board characteristics
- Image, name, type, description, and characteristics of paired wine
- `ADD & REVIEW YOUR ORDER`

### Functionality:
- View stats of ordered Charkoot board
- Pairs board with _Perfect Wine_ based on board characteristics
- Proceed to checkout

---

## Review Your Order `/orders/id/checkout`
### Contains:
- Image display, name, price, description, and characteristics of both Charkoot board and _Perfect Wine_
- Shipping Information
   - radio button to select either user address, or enter different address
- Table display of food & beverage total, delivery fee, applied taxes and grand total
- `CHECKOUT` button to complete the process

### Functionality:
- Acts as a one-pager summary of order before submission. 
