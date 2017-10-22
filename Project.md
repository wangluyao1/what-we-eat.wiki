# Project Description
## Project Name: 
****************Where We Eat****************
## Problem Statement
Choosing where to eat is always a complex decision. There are many restaurants people are interested when they are not going to restaurants and struggling which one to choose. However, they can hardly come up with one of these restaurants at the time of picking a restaurant. Maybe they once had a good experience in some restaurants or their friends once shared some with them, but they do not remember the names. Finally, they choose a restaurant to go. When they want to record this experience and share their feelings after dinner with others, they may not find a convenient tool.
## Proposed Solution
The solution to the above problem is creating a platform where people can create a list of restaurants they are interested, record the feeling about restaurants. People can follow others who have similar taste with them and know more restaurants they may like. Restaurants can have a platform to post their food, get feedbacks from guests.   
## Domain Object
* List of restaurants: created by a general user to favorite restaurants.
* posts: user's posts about restaurants
* restaurants: searching result 
* menu: restaurants' menu
* associations: includes comments, favorites and follows
## Human Users
* General user: registered users 
* Restaurant managers 
## Goals For Human User
### General User:
1. Login to the website as a general user
2. Logout from the website
3. Search and get a list of users and restaurants
4. See the detail of users and restaurants
5. Put favorite restaurants in a list
6. Post experience about a restaurant
7. Follow other users and restaurants 
### Restaurant managers:
1. Login to the website as a restaurant owner
2. Logout from the website
3. CRUD the restaurant under his/her account
4. CRUD the menu under the store under his/her account
5. Search and get a list of users and restaurants
6. See the detail of users and restaurants 
## Human User: Relations with other human users
### General User:
1. Followed or unfollowed by users
2. Follow or unfollow users
### Restaurant managers:
1. Followed or unfollowed by users
2. Follow or unfollow users
## Human User: Relations with domain objects
### General User:
1. Favorite restaurants 
2. Comment on restaurants
### Restaurant managers:
1. CRUD his restaurants
2. CRUD plates in his restaurants
