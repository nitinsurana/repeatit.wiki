##Recipe class the following properties/methods -

0. Steps (required)

Every recipe should have an array of selectors known as the steps. These are the steps that will be performed in the order of definition.

For e.g.
```
var steps = [
{
  selector : '#input-email',
  action: 'input',
  value: 'abc@xyz.com'
},
{
  selector: '#passwd',
  action: 'input',
  value: 'passw@rd'
}
]
```

1. PreCondition (optional)                       
  returns $.Deferred

This method will be called before executing an recipe and should return a promise. Make necessary checks in this method to make sure the pre-requisites for the recipe are met and resolve the promise else reject the promise. In case of rejection, if a msg is sent it will be displayed to the user.

For e.g.

```
var myRecipe = window.recipe.Recipe();
myRecipe.preCondition = function(){
  var defer = $.Deferred();
  if($("#somethingShouldExist").length===0){
    defer.reject('This page does not meet the requirements to run the recipe. Make sure you are on XYZ page');
  }else{
    defer.resolve();
  }
```

2. onStart (optional)

3. onStop (optional