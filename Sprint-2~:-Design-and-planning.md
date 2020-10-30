### Look at examples of other team ([design_example](https://github.com/swsnu/swppfall2020/blob/master/project/design-and-planning-examples/Design_and_Planning_example.pdf), [기완팀](https://github.com/swsnu/swpp2019-team8/wiki/Design-and-Planning-Document))
### Refer to the markdown page provided: [design-and-planning](https://github.com/swsnu/swppfall2020/blob/master/project/design-and-planning.md)

# System architecture
- Use standard architectural features (MVC, client-server...)
- Major interfaces between components

## Models 
- ER diagram (optional)
![ER DIAGRAM](https://github.com/swsnu/swpp2020-team3/blob/master/Photos/Backend_model.PNG)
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
      - Allows the user to create a new recipe.
      - User input: 'recipe title', 'recipe cooking time', 
      - User selects: 'ingredients-type', 'ingredients-quantity'
      - [optional for each step added] Allows the user to add images for each step of the recipe. 
      - [mandatory for each step added] User must input explanations for each step added. 
      - By clicking on the "Add a new step", the user can add a new step (a pair of image-upload and explanation-space).
      - By clicking on the appropriate category buttons, the user can select which category the recipe will fit in. 
      - Displays the estimated price of the recipe based on the ingredients and quantities selected.
      - By clicking on the "Submit" button, the user can save a new recipe. The user will be redirected to the recipe detail page. 

  5. `/recipe/:id` Display details of recipe 
      - Displays the details of the selected recipe.
      - The details enclose the recipe ingredients, recipe making steps, recipe-related images.
      - In the side, the users can view the comments. The comments bar floats as the user scrolls up and down the page. The user can look at all the comments by clicking on the comment pages.
      - The user can add a comment and edit, delete a comment that the user made. 

  6. `/recipe/:id/edit` Edit recipe details 
      - Allows the user to edit a user-written recipe.
      - Similar to the create page, except that the default values of all the editable components are the original recipe.
      - By clicking on the 'Submit' button, the user can save the changes made.
      - By clicking on the 'Cancel' button, the user can go back to the previous page visited.
      - By clicking on the 'Preview' button, the user can preview how his/her input will appear on the screen.
      - By clicking on the 'Delete' button, the user can delete the currently displayed recipe. The user will be redirected to the previous page.

  7. `/my-page` Display My page 
      - Allows the user to edit his/her personal information and set default values for the prices.
      - The user can also view the list of scrapped articles and liked articles.
      - The user edits his/her information by clicking on the 'edit' button of each section.
      - The user can switch between sections by clicking on the tabs on the right.

  8. `/list` Display list of recipes (search result) 
      - Displays a list of recipes (main image and explanation) that satisfy the conditions the user previously inputted.
      - Each recipe is clickable and should redirect to the corresponding detail page.
      - The user can view more recipes by clicking on the pages at the bottom of the page. 
      - The user can decide the order of sorting of recipes (sorted from min price to max price, highest rating to lowest rating...)

## Controller
![models-view-controller](https://github.com/swsnu/swpp2020-team3/blob/master/Photos/models.png) 
   
The above diagram represents the model-view-controller relationship of the website.  
What is written above the arrow represents the data that the user sends to the server.   
What is written below is the data that the server sends back to the user along with a HTTP response.


# Design details

## Frontend Design
### Frontend components
![Frontend Components](https://github.com/swsnu/swpp2020-team3/blob/master/Photos/Frontend_components.png)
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

| Model | API | GET | POST | PUT | DELETE |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| User | /signup | X | Create new user  | X | X |
|  | /signin | X | Log in | X | X |
|  | /signout | Log out  | X | X | X |
|  | /user/:id | Get specific user | X | X | X |
| Recipe | /recipe | Get recipes | Post recipe | X | X |
|  | /recipe/:id | Get specified recipe | X | Modify specified recipe | Delete specified recipe |
|  | /recipe/:id/comment | Get comments of specified recipe | Post comment to specified recipe | X | X |
| Ingredient | /ingredient | X | Post ingredient  | X | X |
|  | /ingredient/:id | Get specified ingredient | X | Modify specified ingredient | Delete specified ingredient |
| Comment | /comment/:id | Get specified comment | X | Modify specified comment | Delete specified comment |
|  | /comment/:id/reply | Get replies of specified comment | Post reply to specified comment | X | X |
| Reply | /reply/:id | Get specified reply | X | Modify specified reply | Delete specified reply |

- Look at example

# Implementation plan
- Table that divides workload

# Testing plan
### Unit testing
Every components and modules should be tested. In each sprint, we will test implemented modules using following frameworks. We expect the code coverage to be over 90%.
- React: Jest & Enzyme
- Django: Python unit test
### Functional testing
Every APIs must be tested. We will use following frameworks and mock data to test. In sprint 3, we will cover testing RESTful API for authentication, recipe, ingredient, comment, reply and photo. We will also test API for reply.
- React: Jest & Enzyme
- Django: Python unit test
### Integration testing
Since Cucumber automatically maps user stories into tests for users and provides testing without a human in the loop to perform the actions, we will use Cucumber for acceptance testing. We already wrote necessary user stories in sprint 1. We will test them in sprint 5. For integration testing, we will use Travis CI.
- Acceptance Testing: Cucumber
- Integration Testing: Travis CI
# Document revision history
Rev 1.0 -- initial version
