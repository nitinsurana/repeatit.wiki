0. Run `gulp dev` task
1. Create a new Recipe.js file (for e.g. MyNewRecipe.js)
2. Create a new entry in the array defined in recipes.json for this new recipe.
3. If the extensions is not already installed, please see the [video on how to install (source-code)](https://www.youtube.com/watch?v=cnG9MnIIfjw).
4. Click on "background page" in chrome://extensions and clear all stored recipes by executing
`chrome.storage.sync.clear()`
5. Click on "Reload" to reload the extension
6. You should now see the new recipe in recipes list.

>NOTE - Make sure the `id` of the new entry matches with the global namespace of the recipe. For e.g. window.recipe.myNewRecipe should always have `"id" :"myNewRecipe"` in `recipes.json` and mention `project` field for which project your recipe belongs expected values are `"ls"`, `"edulastic"` & `"glider"`.