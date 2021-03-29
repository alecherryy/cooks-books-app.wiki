## Overview
To populate our website, we decided to use the popular food API, [Spoonacular](https://spoonacular.com/food-api), "a complex food ontology, which allows us to understand the relationships between ingredients, recipes, nutrition, allergens, and more". Our application's main focus and functionality will be focused on searching, browsing and view recipes; however, Spoonacular offers many additional functions such as Meal Planning, Wine Pairing and Products Searching.

## API Functions
In this section, we explore the API functions we have integrated into our application, their functionality, sample response and expected output.

### Recipe Information
When browsing to an individual recipe page, two separate calls are made to the API to retrieve detailed information about the specified recipe.
```
GET /recipes/{id}/information
```

| Attribute      | Type        | Required    | Description                   |
| :------------- | :---------- | :---------- | :---------------------------- |
| id             | string      | yes         | The id of the recipe          |


Example response:
```
{
  "id": 716429,
  "title": "Pasta with Garlic, Scallions, Cauliflower & Breadcrumbs",
  "image": "https://spoonacular.com/recipeImages/716429-556x370.jpg",
  "imageType": "jpg",
  "servings": 2,
  "readyInMinutes": 45,
  "license": "CC BY-SA 3.0",
  "sourceName": "Full Belly Sisters",
  "sourceUrl": "http://fullbellysisters.blogspot.com/2012/06/pasta-with-garlic-scallions-cauliflower.html",
  "spoonacularSourceUrl": "https://spoonacular.com/pasta-with-garlic-scallions-cauliflower-breadcrumbs-716429",
  "aggregateLikes": 209,
  "healthScore": 19.0,
  "spoonacularScore": 83.0,
  "pricePerServing": 163.15,
  "analyzedInstructions": [],
  "cheap": false,
  "weightWatcherSmartPoints": 17,
  "dishTypes": [
    "lunch",
    "main course",
    "main dish",
    "dinner"
  ],
  "extendedIngredients": [...],
  "summary": "Pasta with Garlic, Scallions, Cauliflower & Breadcrumbs might be a good recipe...",
  "winePairing": {
    "pairedWines": [
      "chardonnay",
      "gruener veltliner",
      "sauvignon blanc"
    ],
    "pairingText": "...",
    "productMatches": [...]
  },
}
```
We simultaneously make an additional call to receive a preformatted list of instructions for the given recipe, by running the following query:
```
GET /recipes/{id}/analyzeInstructions
```
| Attribute      | Type        | Required    | Description                   |
| :------------- | :---------- | :---------- | :---------------------------- |
| id             | string      | yes         | The id of the recipe          |

Example response:
```
{
  "parsedInstructions": [
    {
      "name": "",
      "steps": [
        {
          "number": 1,
          "step": "Put the garlic in a pan and then add the onion.",
          "ingredients": [
            {
              "id": 11215,
              "name": "garlic",
              "localizedName": "garlic",
              "image": "garlic.png"
            },
            {
              "id": 11282,
              "name": "onion",
              "localizedName": "onion",
              "image": "brown-onion.png"
            }
          ],
          "equipment": [
            {
              "id": 404645,
              "name": "frying pan",
              "localizedName": "frying pan",
              "image": "pan.png"
            }
          ]
        },
        {
          "number": 2,
          "step": "Add some salt and oregano.",
          "ingredients": [
            {
              "id": 2027,
              "name": "oregano",
              "localizedName": "oregano",
              "image": "oregano.jpg"
            },
            {
              "id": 2047,
              "name": "salt",
              "localizedName": "salt",
              "image": "salt.jpg"
            }
          ],
          "equipment": []
        }
      ]
    }
  ],
  "ingredients": [...],
  "equipment": []
}
```

### Search Recipe
Complex search incorporating search by query, by ingredients, and by nutrients into one endpoint; the number of expected results (1 through 100) is appended to the URL to customize the number of returned items.
```
GET /recipes/complexSearch?query={keyword}&number={number}
```

| Attribute      | Type        | Required    | Description                   |
| :------------- | :---------- | :---------- | :---------------------------- |
| id             | string      | yes         | The id of the recipe          |
Example response:
```
{
  "offset": 0,
  "number": 2,
  "results": [
    {
      "id": 716429,
      "calories": 584,
      "carbs": "84g",
      "fat": "20g",
      "image": "https://spoonacular.com/recipeImages/716429-312x231.jpg",
      "imageType": "jpg",
      "protein": "19g",
      "title": "Pasta with Garlic, Scallions, Cauliflower & Breadcrumbs"
    },
    {
      "id": 715538,
      "calories": 521,
      "carbs": "69g",
      "fat": "10g",
      "image": "https://spoonacular.com/recipeImages/715538-312x231.jpg",
      "imageType": "jpg",
      "protein": "35g",
      "title": "What to make for dinner tonight?? Bruschetta Style Pork & Pasta"
    }
  ],
  "totalResults": 86
}
```
Before displaying each result, objects are run through the following query
```
GET /recipes/{id}/information
```
to retrieve additional informatin about each recipe; we specifically want to collect the following data: summary, score, time of preparation and servings. The information is then plugged into our `<Teaser />` component along side the recipe title and image.

### Random Recipes
Return a specified number of random recipes:
```
GET /recipes/random?number={number}
```
| Attribute      | Type        | Required    | Description                   |
| :------------- | :---------- | :---------- | :---------------------------- |
| number         | integer      | no         | The `num` of desired results  |

Example response:
```
{
  recipes: [
  { vegetarian: true, vegan: true, glutenFree: false, … },
  { vegetarian: false, vegan: false, glutenFree: false, … }​,
  ],
  length: 2
}
```
