# User Stories
Our entire project is based off of the Fibonacci number 144. Our effort estimation will be based off this number.

## US1: Backup Pantry
As a [user], I want [a place to store my ingredients] so that [I can keep a secondary record of my current pantry].

Elaboration: Users should have a place to use their data outside of our system. We need to implement some sort of file import functionality so the user can have their data on our application. I think we plan on using a newline delimiter for the import text file. 

Constraints: None

Effort Estimation: 10

Acceptance Test: Perform text file import operation on the interface. Using demo data of a very small list of ingredients(4 ingredients). Perform search with the option for the users imported text file. Check to see if the query result has the correct recipes. These recipes contain the ingredients the user has in their text file. 

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

## US2: Recipe Search
As a [user], I want [a place to search for recipes] so that [I can find out what I want to eat].

Elaboration: Users need something to do searching for recipes based off of two things. Their ingredients and possible recipes they want to lookup. This problem is the biggest issue as it is the main functionality for our application and needs to be the best. We want to make sub one second query results for the user. This will be done using a mySQL database. For querying the list of ingredients we will use an intersection process over the whole set of given ingredients.  

Constraints: Time of searching and displaying being too slow. 

Effort Estimation: 100

Acceptance Test: Perform searching for every piece of our application. Search for recipe by name should result in under a second. Searching with dairy and or nut filtering on a recipe name should result in under one second. Performing search on a users imported ingredient set should result a list of recipes in under 2 seconds. Performing search on a users imported ingredient set with filtering options enabled should result a list of recipes in under 3 seconds.

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

## US3: Beginner Recipes
As an [inexperienced cook], I want [a place to find beginner recipes] so that [I can build on my confidence in cooking].

Elaboration: A user needs some level of knowledge about the difficulty that the recipe they are using. We plan on implementing the level of difficulty based off of the number of ingredients in the recipe. This logic will imply that if you are a beginner looking for recipes we will give you recipes that don't exceed 9 ingredients.   

Constraints: None. 

Effort Estimation: 5

Acceptance Test: After displaying a search of results. Each recipe has a difficulty indicator to show which recipes are easy and which recipes are more difficult.

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

## US4: Recipe Discovery 
As an [intermediate cook], I want [a place where I can discover newer recipes] so that [I can broaden my expertise].

Elaboration: If a user wants to cook something they never have before or learn a new recipe. We can give them a very large database so that they can always have the capability to find new recipes. For this we have decided to build a database that contains over 1.6 million different recipes. This gives the user a vast option for finding recipes.   

Constraints: None. 

Effort Estimation: 20

Acceptance Test: The acceptance test for this story would be having a user constantly loading pages of new recipes so that they can look for new recipes to discover and try out!

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

## US5: Allergen Filter
As a [user], I want [a place to search for recipes that cater to my allergies] so that [I can find new recipes on how to accommodate to myself and others].

Elaboration: If a user wants to have filtering options for allergies and dairy. We need to implement a different type of query that connects to the interface when the filtering buttons are enabled. This should result a set of recipes that do no include any of the ingredients with dairy or nuts.   

Constraints: Returning a list of ingredients with nuts or dairy.

Effort Estimation: 50

Acceptance Test: The acceptance test would be enabling a nut or dairy filtering option and performing a search operation an seeing the results do not include any ingredients that are being filtered.

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||