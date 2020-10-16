# Project abstract

Recipick is a service that helps users to find recipes. And while we do recognize that there are many other web-services that recommend recipes based on categories, our service differs from them in that our recommendations are primarily based on budget. Just like some people would want some recipe ideas to lose/gain weight, we highly believe that many people would want to choose recipes based on money. Our website targets these people and offers them the unique budget-based recipe recommendation service. 
Our service aims to provide tight-on-budget people who want to make sure that they can eat the cheapest (or most extravagant) meals that they can find. Given a certain budget that you decide, we find you the best recipes out there that fits into the budget. You can also upload your personal recipes to share them with other people. 

# Customers

1. Those who live alone
2. Those who want to save up money on eating
3. Korean soliders...?
4. Busy people who want ideas for a quick meal

# Market competitors

![](https://github.com/swsnu/swpp2020-team3/blob/master/Photos/Market%20Competitors%20Analysis.png)


# User stories

1. Login
2. Logout
3. Sign Up
4. Mainpage:
- Actor: Users
- Feature: Search, Move between pages
- Precondition: The user already logged in. After logged in, the page is 
- Scenario: 
    1. Logged in, the user would want to search for new recipes, look at recommended recipes and click for more detail, go onto his/her own mypage, go onto the category list...
5. Price based search
I am a customer who wants to search recipes based on price
⇒ Three search bars
6. Get Recipe's details
   - Actor: User
   - Preconditions: Logged in, shown a list of recipes
   - Scenario: 
      - I searched a keyword (ex: 김치찌개) and was shown a list. 
      - I clicked on a specific category, and was shown a list.
      - I searched for a range of price, and was shown a list.
   - Exception:
      - If a user is watching a recipe detail page, and the author of the recipe deletes / edits the page, the page must be redirected to a not found page on the next page refresh.
   - Acceptance test:
      - When the user clicks on an image, or the title of the recipe the user wants to see the details of, the page should be redirected to this detail page.
7. View a list of recipes after search
   - Actor: User
   - Preconditions : Logged in, clicked the recipe searched button
   - Scenario : 
      - I searched a keyword(+ possibly budgets and some tags)
      - List are shown based on those keywords and tags
      - I can change the sort method (ex) accuracy, RECIPICK recommendation ranking, Likes, etc
   - Exception:
   - Acceptance test:
      - Make a script that generates random selections of budget, categories and see if appropriate recipes are well recommended
8. Add a recipe
   - Actor: User
   - Preconditions: Logged in
   - Scenario: 
      - I want to share my idea of a good, cheap or fast recipe
   - Exception:
      - The price of the ingredients are changed while the user is writing a recipe. 
   - Acceptance test: 
      - After the user clicks on “Confirm recipe”, the recipe must be added to the recipe database.
      - All the details the user inputted must be saved. (Ex: Title: 김치찌개, Instructions: {...}..., must be saved).
9. Edit, delete a recipe
   - Actor: A person who want to edit/delete recipe.
   - Preconditions: Logged in, shown a recipe detail which is made by the person.
   - Scenario1: 
      - I clicked the edit recipe button in recipe detail page.
      - Go to recipe edit page.
      - Revise content.
      - Click confirm button.
      - Recipe edited.
   - Scenario2:
      - I clicked the delete recipe button in recipe detail page.
      - Risk : Really delete? Are you sure?????
         - If I click yes, the recipe and its comments will be deleted.
         - If I click no, trying to delete will be canceled.
   - Acceptance Test:
      - I clicked the edit recipe button, it should go to the recipe edit page.
      - I changed the comment in the recipe edit page and click the confirm button, it should go to the recipe detail page and the content should be changed to what I put.
      - I clicked the delete recipe button -> reask : really delete?
         - case1: click confirm -> delete the recipe and go to the previous page of detail page.
         - case2: click cancel -> return to detail page.
10. Comment on recipe (Add, edit, delete comments)
 - Actor: Users who want to add a comment, or edit/delete comments already written.
 - Preconditions: Must be logged in, clicked on article/detail page and has already written comments (for edit and delete).
 - Scenario 1(writing comments):
      - Locate the text area of the recipe detail page to write the comment.
      - Write the comment you want in that text area.
      - Click on the confirm button to submit your comment.
      - If you don't click on confirm and redirect to another page, your comment will disappear.
 - Scenario 2(edit/delete comment):

댓글을 작성하는 text area 아래에는 작성한 코멘트들이 열거되어 있어요. 그 곳에서 니가 작성한 댓글을 찾으세요.
거기에 댓글을 삭제/수정하는 버튼이 있어요. 누르세요.
삭제 버튼을 누르면, 진짜로 삭제할 거에요? 라는 alert가 나와요. yes 누르면 삭제됨 / no 누르면 삭제되지 않음. 
수정 버튼을 누르면, text area(또는 prompt)가 뜸. 거기에서 댓글을 수정할 수 있음.
confirm 누르면 댓글이 수정되고 detail 창으로 돌아감. cancel 버튼을 누르거나 다른 링크로 가면 수정이 취소됨.
11. Like or/and scrap a recipe
   - Actor: A person who wants to like or scrap the recipe.
   - Preconditions: Logged in, in recipe detail page.
   - Scenario1:
      - I clicked like button in the recipe detail page.
      - The number of likes increases.
   - Scenario2:
      - I clicked scrap button in the recipe detail page.
      - The number of scraps increases.
      - The recipe is scraped.
   - Acceptance Test:
      - If I click like button in the recipe detail page -> the number of likes should increase by 1.
      - If I click scrap button in the recipe detail page -> the number of scraps should increase by 1 -> I should be able to find the scrapped recipe in my page.
12. Follow a cook
   - Actor: Users
   - Preconditions: I’m logged in, I want to follow this particular user I appreciate
   - Scenario:
      - I was searching around some recipes
      - I’ve found a user who uploads great recipes
      - I want to follow him/her
      - I clicked follow on him.her
      - Now I get alarms if he/she uploads recipes
13. Advanced search for category search
   - Actor: user
   - Preconditions: none (the user doesn’t have to be logged in)
   - Scenario: 
      - the user would want to get the list of recipes that fit in the categories and include the keyword, price already typed in, or to be typed
   - Exception: 
   - Acceptance test: 
      - Should get the list of recipes when the user selects categories, enters keyword, price.
      - Should get the list of recipes when the user already entered keyword, price.
14. 크롤링 → 주기별로 크롤링
15. 유저 관리, 
   - Actor: Master(Manager)
   - Preconditions: manage 권한 획득, 유저에 대한 신고를 접수받음.
   - Scenario:
      - 마스터만 들어갈 수 있는 manage page로 들어감.
      - 접수된 신고들을 확인할 수 있음.
      - 유저에 대한 신고를 보고 관리자는 유저에게 제재를 할 수 있음.
16. Add an ingredient when you can't find a certain ingredient in our DB
   - Actor: User
   - Preconditions: 
      - The user must be logged in, and must be trying to add a recipe.
   - Scenario:
      - The user wants to add an ingredient to the recipe, but cannot find the ingredient in the DB.
   - Exceptions:
   - Acceptance test: 
      - After the user added an ingredient, price of the ingredient, both information must be saved for the recipe.
      - The added information must not be saved on the DB.
17. 레시피 추가할 때 재료 가격 표시 (+재료당 가격 계산)
18. Recommend similar (same ingredients, same category...) to the current recipe
   - Actor: User
   - Preconditions: User clicked the recommended recipe and is in Recipe Detail page
   - Scenario: 
      - User is watching the recipe detail page
      - You can see the recommended recipes that include ingredients used in the current recipe you are watching.  
      - If you have some of the ingredients left after following the recipe you might move on to these recommended recipes  
19. 요청 게시판: DB에 추가해줬으면 하는 재료
 Actor: 레시피를 구성하는 도중 데이터베이스에 없는 재료를 추가하길 원하는 유저
 Preconditions: logged in, 레시피 추가하는 페이지에 들어감
 Scenario:
재료 추가하는 곳에서 직접 입력을 선택할 수 있음.
재료의 이름과 가격을 입력함.
추가 버튼을 누르면 없던 재료가 데이터베이스에 추가됨.

# UI details

## Main Page
<img src="https://github.com/swsnu/swpp2020-team3/blob/master/Photos/Main_page_UI.png" width="550" height="500">

## Detail Page
<img src="https://github.com/swsnu/swpp2020-team3/blob/master/Photos/Detail page.PNG" width="500" height="800">