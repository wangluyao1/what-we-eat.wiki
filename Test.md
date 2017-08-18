<h2>Test</h2>
https://what-we-eat.herokuapp.com
<h3>Test for User to User Relation</h3>
<h4>Role:Restaurant Manager and General User</h4><br>
1. Followed or unfollowed by users<br>
2. Follow or unfollow users
<h4>Restaurant manager:alice/alice</h4>
<b>Expected result:</b> <br>
1.Follow bob.<br>
a. bob's followers have alice<br>
b. alice's followings have bob<br>
<br>
2.Unfollow bob<br>
a. alice is removed in bob's followers<br>
b. bob is removed in alice's followings<br>
<br>
<b>Steps:</b><br>
-Log in as alice,enter keyword "bob" in the search bar and click "search users". Click user result "bob" and go to user detail of bob. Click Follow.<br>
-The "follow" button will turn "unfollow" and click "show" under the "followers". alice will be in the followers list.<br>
-Click "unfollow", the button will turn "follow" and alice will be removed from the followers list.<br>
-Click "follow". Go to Profile and then click "go to detail" and see "bob" is in the following list.<br>
-If this user is restaurant manager, click "Go to his store" to see his restaurant.<br>
-If this user is general user, click "go to his favorite restaurants" to see his favorite restaurant.<br>
<h4>General User:bob/bob</h4>
<b>Expected result:</b> <br>
1.Follow alice<br>
a. alice's followers have bob<br>
b. bob's followings have alice<br>
<br>
2.Unfollow alice<br>
a. bob is removed in alice's followers<br>
b. alice is removed in bob's followings<br>
<h3>User to Domain Relation Test</h3>
<h4>Restaurant Manager alice/alice</h4>
1. Can manage his restaurant.<br>
2. Can mangage dishes in his restaurant.<br> 
3. Manage their own personal info.<br>
<b>Steps</b><br>
-Log in as alice. Click the "My restaurant" on the home page or click "My restaruant" on the profile page. If a manager has not had a restaurant, he will go to the create page; else he will go to his restaurant page. Alice has not had a restaurant, we will create a restaurant.<br>
-Enter the restaurant name "alice's res" and click "create" and go to the restaurant edit page.<br>
-Make changes of restaurant info and click "save info" to save info.<br>
-Click the "+" and enter a new plate information and click the "+ in circle" to add this new plate<br>
-Make changes to menu and click "save menu" on the right to save the changes of menu.<br>
-Click the "×" to delete the plate.<br>  
-On the home page, enter the keyword "alice's res"(alice's restaurant name) and click "Search Local Restaurants". Click alice's res to see restaurant detail. It should show contents after we make changes in the restaurant edit page. <br>
-On the profile page, make changes to their personal info and click the "√" on the up right to save changes.
<h4>General User</h4>
1.Star restaurants.<br>
2.Manage his favorite restaurant list.<br>
3.Write public posts(review) and private posts for local restaurants, manage these reviews.<br>
4.Manage their own personal info.<br>
<br>
<b>Steps</b><br>
1.For api restaurants(search : address is necessary, keyword is optional)<br> 
-On the home page, enter "boston ma" in the address bar and click "search eatstreet restaurants" and click a result restaurant.Click the empty star on the right to favorite this restaurant. Click black star to unstar. When star it, this restaurant from api will be put into local database as a restaurant object.<br>
-Go to "profile" on the right bottom and click "Starred Restaurant List" and see all favorite restaurants including that one starred just now<br> 
-On the favorite restaurants page. Click restaurant name to see restaurant detail. Click "write review" to add review for this restaurant. <br>
-On the write review page, enter the content of review and click "save as private" to add to private review and click "send to restaurant" to post this review to that restaurant. Click "profile" on the left down then click "reviews" will see these reviews. <br>
-On the profile page, make changes to their personal info and click the "√" on the up right to save changes.<br>
<br>
2.For local restaurants (search : name keyword is necessary)<br>
-On the home page, enter "alice" in the search bar and click "search local restaurants" and click a result restaurant.Click the empty star on the right to favorite this restaurant. Click black star to unstar.<br>
-Click write review to write review for this restauant.<br>
-On the write review page, enter the content of review and click "save as private" to add to private review and click "send to restaurant" to post this review to that restaurant. If the review is public, restaurant detail will show the review just now.<br>
<br>
3.Starlist<br>
-Go to profile page and go to "starred Restaurant List". The starred restaurant should be shown here.Click restaurant name to go to that restaurant. Click write review to write review for it. Click the "×" to delete this restaurant.<br>
<br>
4.Reviews<br>
-Go to the profile page and click "reviews".Click restaurant to go to that restaurant. Click edit to edit this review.
-If this review is public, We can save the changes we make. If the review is private, we can save changes and send it as public to that restaurant.<br>
-Click delete to delete that review. If this review is public, this review should be removed in the restaurant detail page. <br>
<h3>Test for Object to Object Relation</h3>
1.Manage plates in menu for restaurant<br>
2.Manage reviews for restaurant<br>
3.Manage star of restaurant<br>
<br>
<b>Steps</b><br>
1.Plates and Restaurant<br>
-Log in as alice.<br>
-Click the "My restaurant" on the home page or click "Store" on the profile page.<br>
-Click the "+" and enter a new plate infomation and click the "+ in circle" to add this new plate<br>
-Make changes to menu and click "save menu" on the right to save the changes of menu.<br>
-Click the "×" to delete the plate.<br>  
-On the home page, enter the keyword "alice's res"(alice's restaurant name) and click "Search Local Restaurants". Click alice's res to see restaurant detail. It should show contents after we make changes in the restaurant edit page.<br>
<br>
2.Review and restaurant<br>
-Log in as bob.<br>
-On the home page, enter "boston" in the address bar and enter "alice" in the search bar and click "search restaurants" and click alice's restaurant.<br>
-click "Write reviews" in the restaurant detail page. Click "send to restauant and this review should be shown on the restauarnt detail page.<br>
<br> 
3.Relation(star) and restaurant<br>
-Click the empty star on the right to favorite this restaurant. Click black star to unstar.<br>
<br>
<h3>Test for API search</h3>
<b>Search</b><br>
-On the home page, input the address or input both address("boston ma" and keyword "al", then click "search restaurants" and both local and eat street restaurant results will be shown.<br>
<b>Result lists</b><br>
-The result shows restaurants logo, name, address and type. Click the restaurant name, and will enter the restaurant detail page. If this restaurant was starred, the star will not be empty. Click "empty star" to star this restarant and click "full star" to cancel star. If a new eat street restaurant is starred, this restaurant will be saved in the database locally and show the star relation(not empty) in its detail page.
<h3>User Test</h3>
1.Profile page (For user himself)<br>
-Show username(readonly), role(readonly), email, first name and last name.<br>
-Click "go to detail" will show user detail page.<br> 
-Click "Starred Restaurant List" will go to his favorite restaruants page.<br>
<br>
2.User Detail Page (For whom view user's detail)<br>
-Show number of reviews, followers and Followings.<br>
-Click "show" under followers will show follower users list<br>
-Click "show" under followings will show following users list<br>
 <h3>Test for Security</h3>
1. For anonymous, he can see home page and search result but cannot see details of search results.<br>
2. For general users, they cannot create or edit restaurant including menus("/restaurant/create"and "/restaurant/edit").<br>
3. Only admin users can manage objects.
<h3>Test UI is different For Different users</h3>
<b>Home Page header buttons, Profile Page and User detail page</b><br>
1. Admin has "manage all".<br>
2. Restaurant managers have "my restaruant"<br>
3. General Users have "My reviews" and "My favorite restaurants"
