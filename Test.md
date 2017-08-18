<h2>Prototype</h2>
https://what-we-eat.herokuapp.com/#!/ 
<h3> User to User Relation</h3>
<b>Restaurant Manager and General User</b><br>
1. Followed or unfollowed by users<br>
2. Follow or unfollow users<br>
<h3>Test for User to User Relation</h3>
<b>Restaurant manager</b><br>
alice/alice<br>
<br>
1.Follow bob.<br>
Steps:<br>
-Log in as alice,search keyword "bob". Click user result "bob" and go to user detail of bob. Click Follow.
-The "follow" button will turn "unfollow" and click followers alice will be in the followers list.
-Click "unfollow", the button will turn "follow" and alice will be removed from the followers list.
-Click "follow". Go to Profile and then click "go to detail" and see "bob" is in the following list.
Expected result: <br>
a. bob's followers have alice<br>
b. alice's followings have bob<br>
<br>
2.Unfollow bob<br>
a. alice is removed in bob's followers<br>
b. bob is removed in alice's followings<br>
<br>
<b>General User</b><br>
bob/bob<br>
<br>
1.Follow alice<br>
a. alice's followers have bob<br>
b. bob's followings have alice<br>
<br>
2.Unfollow alice<br>
a. bob is removed in alice's followers<br>
b. alice is removed in bob's followings<br>
<br>

<h3>User to Domain Relation</h3>
<b>Restaurant Manager</b><br>
1. Can CRUD his restaurant.<br>
2. Can CRUD dishes in his restaurant.<br> 
<br>
<b>General User</b>
1. CRUD his favorite restaurant list.<br>
2. Have public posts(review) and private posts for local restaurants, CRUD these reviews.<br>
4. Star restaurants.<br>
<br>
<h3>Test for User to Domain Relation</h3>
<b>Restaurant Manager</b>
alice/alice<br>
1. CRUD his restaurants<br>
-Log in as alice. Click the "My restaurant" in the home page or click "go to restaurant" in the profile page. If a manager has not have a restaurant, he will go to the create page; else he will go to his restaurant page. 
-Create a restaurant   
<b>General User</b><br>
bob/bob<br>
1. CRUD restaurant lists<br>
2. CRUD posts about restaurant<br>
3. Comment other gereral users' posts<br>
a. bob's comments have this comment<br>
b. this post's have this comment<br>
<br>
4. Like other gereral users' posts<br>
a. bob's likes have this comment<br>
b. this post's likes have this like<br>
<br>
5. Like other gereral users' restaurant list<br>
a. bob's likes of this restaurant list have this comment<br>
b. this restaurant list's likes have this like<br>
