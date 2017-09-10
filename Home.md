# Orders system

Welcome to the Team Grapes FinalProject's wiki!

For our project we have used Trello, Marvel and Github. 
You can find our:

 **trello** boards [here](https://trello.com/b/8wdsP150)

**marvel** mock up [here](https://marvelapp.com/2796cf7/screen/31046853)

### Our app in short:

It is a modern fully responsive app that allows three side communication: 

From one part we have client that can order product (in our case software), in the middle we have administrator that can accept, modify and delete his order and assign a team. From the other part we have team of developers that can monitor their orders and team members. 

### Roles
We have 3 roles: administrator, teamMember and user. When client register our app assign default role - user.
All 3 roles have different privileges. 

**User** can make order, view his own orders and their status. He can change his order only if it's primary status is not changed. The main idea here is when the product is entered in production user can't change the order. 

**TeamMember** - can view other team members, can view the orders he is assigned to.

**Administrator** - can view all orders, can assign teams, can assign roles, can change orders and can delete orders.

### Validations

We provided front end and back-end protection for our forms. In addition we have verification if the user is logged in and if not we redirect him to log in.

![Home page](https://github.com/mirmeleon/JSFinalProject/blob/master/img/imgWiki/home.jpg)
