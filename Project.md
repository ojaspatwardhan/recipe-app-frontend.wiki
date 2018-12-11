## Problem Statement
<br />
These days one of the most important devices you can use to help with your life is a smartphone. If you already have one, then you will know how important they are. There is so much that you can do with a smartphone and so many different ways in which they play a key role in your life which includes cooking. <br/>
Millennial are bringing their I-want-to-do attitudes and their mobile devices into the kitchen. They’re turning to mobile at every phase of the cooking journey—deciding what to make, learning how to prepare it, and actually cooking or baking—and smart brands are there to help in each micro-moment. <br/>
Due to the lack of good online recipe applications cookbooks are still widely used but cookbooks come with their own set of limitations. Buying cookbooks can be expensive because not every recipe in a cookbook is the one you are going to use. You will have some tried and true favorites and then others you won't cook at all. Not every cookbook is well organized, when you read a cookbook it can take you a while to figure out which recipes you like the best. Also, if you lose your cookbook you will lose your recipes. Instead if there an online website then the chances of losing that recipe is non-existent. Sometimes watching a video about making a recipe rather than reading, which is something cookbooks lack. These are the issues with cookbooks that we intend to solve.

***


## Target Audience
<br />
Any person who wants to try a new recipe or wants to share their recipe with the world.

***

## Solution
<br />
The proposed solution is a web application where registered users can browse existing recipes, add their recipes, add recipes to their favorite,leave comments and buy PDF version of cookbooks. Anonymous users can browse existing recipes but they need to be registered to perform other actions such as leave comments, add recipes etc. Chefs are special users whose rating for a particular recipe will give it a higher weightage and they also have their own cooking schools which registered users can enroll in. Advertisers can post ads about various events happening around the city the user resides in. These events need not be necessarily related to cooking. 

***

## Data Source(s)
<br />
Sign up/ Login: Facebook or Google, Recipes: BigOven API, Advertising: EventBrite

***

## Domain Objects
1. Recipes
2. Advertisements
3. User comments
4. Cooking school
5. Ingredients
6. Cookbooks

***

## Human users
1. Registered users
2. Anonymous user
3. Advertiser
4. Chefs

***

## Goals each user can achieve
1. Registered user - Can view, comment, follow other users, enroll in cooking school, purchase cookbooks, create recipes
2. Anonymous user - Can search for recipes, view recipes, view rating and comments
3. Advertiser - Post advertisements
4. Chef - Rate user's recipes, opens a cooking school, creates cookbooks, creates recipes

***

## Domain Object to User Relationships
1. Users read recipes
2. Users create recipes
3. Advertisers post advertisements
4. Users view advertisements
5. Users write comments
6. Users enroll in cooking schools
7. Users buy cookbooks

***

## User to User Relationships
1. Registered users follow other registered users
2. Chef upvotes recipe by registered user
3. Users view ads from advertisers
4. Anonymous users view recipes posted by registered users

***

## Domain Object to Domain Object Relationships
1. Recipes have ingredients
2. Recipes have user comments
3. Cookbooks have recipes
4. Cooking school teaches recipes
5. Advertisements appear in-between recipes

***

## API Description
1. **Recipes API** - The API that we are going to use for our project is a free source of recipes and related data. This API will be used to fetch the recipes, recipe images, recipe reviews, search for a recipe. In addition to the recipe and related data, this API also consists of data like reviews about a particular recipe and user related information like username, id, first name, last name etc. The format of the data provided by the API is JSON which is easy to read and manipulate.

2. **Eventbrite** - This API will be used to get events and related data. It is open source and has endpoints to fetch data related to categories, pricing, media, external ticketing, refund requests etc. The format of the data is JSON which is easy to store and manipulate. The data fetched from this API will be used to display advertisements between recipes.