<img src="https://github.com/cheshirekate8/queenOfSauce/blob/77e1b05c507a72a51b491f98ee9a7c0109c27e68/wikiDocs/drawSQL-export-2021-07-29_21_43.png" width="900px">

# Backend Routes
## Users
```GET /api/users/```
Returns the information for all users

```GET /api/users/:id```
Returns the information for one user

```POST /api/users```
Signs a new user up

## Sessions
```GET /api/auth/```
Returns the information for the logged in user

```POST /api/auth/login```
Logs in a user

```DELETE /api/auth/```
Logs out a user

## Fridges
```POST /api/fridges```
Create a new fridge for a user

```GET /api/fridges/:id```
Render a fridge and it's ingredients

```PATCH /api/fridges/:id```
Edit a fridge's name

```DELETE /api/fridges/:id```
Delete a user's fridge

## Ingredients

```GET /api/ingredients```
Render all ingredients

```GET /api/ingredients/:id```
Render a single ingredient

```POST /api/ingredients```
Add an ingredient to a fridge

```DELETE /api/ingredients```
Delete an ingredient to a fridge

## Recipes
```POST /api/recipes```
Create a new recipe

```GET /api/recipes/:id```
Render a recipe and it's ingredients

```PATCH /api/recipes/:id```
Edit a recipe

```DELETE /api/recipes/:id```
Delete a user's recipe