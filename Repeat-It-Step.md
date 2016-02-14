##A step comprises of the following attributes - 

###1. selector 
This is used to find the necessary element.

###2. wait (optional, default = `20` //10 seconds)
Wait is how many seconds a step selector has to be checked for before failing the entire recipe. It should be specified twice the number of seconds you want that step to wait.
>CATCH - RepeatIt finds elements every 500ms, hence the wait for 10 seconds, has to be specified as 20.

###3. action (optional, default `click`);
##### input
Used for input[type=text] HTML elements.
##### redactor
Used for contenteditable=true which are using the redactor plugin.
##### click
Any clickable element.
