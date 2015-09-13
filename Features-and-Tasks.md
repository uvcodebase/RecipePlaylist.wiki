## Draft Task List

The tasks are big-ticket items that need to be completed for the site to function properly

0. ~~Set up basic multi-page meteor framework.~~ MPU
1. ~~Design/setup database for keeping track of groceries (inventory system)~~ See [here](https://github.com/uvcodebase/RecipePlaylist/wiki/Database-Design)
2. ~~Design/setup database for keeping track of recipes~~ (see same page as above)
3. Design user interface (pages), to get started see [here](https://github.com/uvcodebase/demos/tree/master/MeteorTemplates)
   1. Make a page for displaying a recipe
   2. Make a page for displaying an ingredient
   3. Make a form to upload a recipe (perhaps using [aldeed:autoform](https://github.com/aldeed/meteor-autoform) and  [aldeed:collection2](https://github.com/aldeed/meteor-collection2))
   4. Make a form to upload an ingredient (also perhaps using the package mentioned in the previous item)
   5. Make a simple report page to list the number of recipes and number of ingredients in the database
   6. Make a simple report page to list the number of time a chosen ingredient is used in a recipe
4. Design the 'intelligence' feature: food suggestions, etc
5. Populate test-database with ~~recipes~~ and groceries
   * To get started see [here](https://github.com/uvcodebase/demos/tree/master/MongoDBDemo)
6. Set up testing framework
7. Design the look of the site (css + html)
8. Write a utility/function to do unit conversions in Javascript

## Draft Feature List
This is a list of features that we may or may not implement on our Recipe Playlist. 

1. Timing feature
    1. How long does it take to make a recipe
    2. How long did it take me to make a recipe (how many people)
    3. Suggestion on how to improve efficiency
2. Combinations feature (which ingredients go together)
3. Recipe input feature/page/interface/api
4. Modification feature (keep track of modifications to recipes) 
    1. Gluten free transform
    2. Substitutions 
    3. Keep track of satisfaction with modifications
5. Print recipe feature
6. Print grocery list feature
7. Meal planning feature (select recipes for the week)
8. History feature (keep track of previous meals)
9. Social media feature (post recipes/meal-plan on facebook)
10. Cookbook composition feature
11. AutoBloggin feature
12. Add pictures to recipe feature
13. Calorie count feature
14. Nutrition breakout feature
15. Healthy reminders feature
16. Statistics plotting feature
17. Routine Feature
    1. Reminds when to start cooking dinner
    2. Reminds to choose meal
    3. Email proposed dinner
18. Inventory Feature
    1. Keep track of on-hand ingredients based on meals made 
    2. Scan/take picture of grocery receipt -- add to inventory
19. Gardening feature: help with planning garden around eating habits
20. Offline Feature -- can use the app offline
