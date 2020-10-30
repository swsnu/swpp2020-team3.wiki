### Look at examples of other team ([design_example](https://github.com/swsnu/swppfall2020/blob/master/project/design-and-planning-examples/Design_and_Planning_example.pdf), [기완팀](https://github.com/swsnu/swpp2019-team8/wiki/Design-and-Planning-Document))
### Refer to the markdown page provided: [design-and-planning](https://github.com/swsnu/swppfall2020/blob/master/project/design-and-planning.md)

# System architecture
- Use standard architectural features (MVC, client-server...)
- Major interfaces between components

## Models 
- ER diagram (optional)
- relation schema

## Views 
- UI for view design
- Functionality and requirements for each page:
  1. `/signup`: Signup 
      - Sign up a new user
      - User inputs: 'name', 'id', 'email', 'password'.
      - Confirm for password and send verification to the email.
      - User will be automatically signed in after the signup process.
      - Upon verification, user can use the notification feature. (Get alerts via email...)
   
  2. `/login`: Log in 
      - Log in an already registered user
      - User inputs: 'id', 'password'.
      - If the credentials are authenticated, log in and redirect to `/main-page`
      - Else, alert the user that the credentials are false/unregistered and redirect to `/signup`
 
  3. `/main-page`: Main page 
      - Displays the 'recipe of the day'.
      - Displays list of recipes of each category.
      - [optional] user input: a keyword to search with (tags, title, author name...)
      - [optional] user input: price range in which the user wants the recipes to be
      - By clicking the "Create" button, the user is redirected to the `/create` page.
      - By clicking anywhere on a recipe (title, or image), the user is redirected to the corresponding `/recipe/:id` page.

  4. `/create` Create new recipe 
  5. `/recipe/:id` Display details of recipe 
  6. `/recipe/:id/edit` Edit recipe details 
  6. `/my-page` Display My page 
  7. `/list` Display list of recipes (search result) 


## Controller
- What we need to get from views, and send to models.

# Design details

## Frontend Design
### Frontend components
- Containers, components and actioncreators
- Look at example (kiwan team)
### Frontend algorithms
- What each function does
### Frontend relations
- Relation between components
![Frontend Relation Schema](https://github.com/swsnu/swpp2020-team3/blob/master/Photos/Frontend_Relation_Schema.png)
- Look at sample example

## Backend Design
- Detailed specifications of API
- Look at example

# Implementation plan
- Table that divides workload

# Testing plan
### Unit testing
### Functional testing
### Integration testing

# Document revision history
Rev 1.0 -- initial version
