0. `cd` to the project folder in console/terminal
0. Execute `gulp dev` command
1. Create a new *Recipe.js* file (for e.g. *_MyNewRecipe.js_*)
  - _It is mandatory for the recipe file name to end with `Recipe` word._
2. Create a new entry in the array defined in recipes.json for this new recipe.
  - _Make sure the `id` of the new entry matches with the global namespace of the recipe. For e.g. window.recipe.myNewRecipe should always have `"id" :"myNewRecipe"` in `recipes.json`_
3. If the extensions is not already installed, please see the [video on how to install (source-code)](https://www.youtube.com/watch?v=cnG9MnIIfjw).
4. Click on `"background page"` in `chrome://extensions` and clear all stored recipes by executing
`chrome.storage.sync.clear()` in the console of background page.
5. Click on `"Reload"` to reload the extension
6. You should now see the new recipe in recipes list.

>NOTE - Do not forget to mention `project` field for which project your recipe belongs expected values are `"ls"`, `"edulastic"` & `"glider"`.

Options for new recipe entry in `recipes.json` :

1. `id` (mandatory)
2. `title` (mandatory)
3. `description` (mandatory, keep it blank if not required)
4. `type` (mandatory, possible values - parent, child)
5. `version` (optional)
6. `params` (optional)
7. `children` (optional)