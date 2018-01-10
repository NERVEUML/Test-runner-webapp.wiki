Create, Read, Update and Delete Process. 

All updates are logged and save with HTML5 localStorage.

### Get Data

1. The first step on creating data is to write into one of the three forms:

   1.1 The function getObjectFromForm() -> found in [main.js](https://github.com/NERVEUML/Test-runner-webapp/blob/single/www/js/main.js)
   
    1.2 This will return an object containing the from each input element for the given form. The form is defined by the idname parameter. Below is an example of what that might. [Data Models](https://github.com/NERVEUML/Test-runner-webapp/wiki/Data-Models)
```javascript
getobjectFromForm(idname)
   return KeyVaueObject;
// this can be one of the data models located at this 
//for example
KeyValueObject = {
         "team" : "NERVE",
         "task":  "1-1-1"
         }
```   

### Save Data to session

2. Then the forms all have a submit action of saveToArray() -> found in [main.js](https://github.com/NERVEUML/Test-runner-webapp/blob/single/www/js/main.js)

    2.1 Then it has a parameter with similar keys as the first function ("runs","configs","evals","location")
     
    2.2 Saves the object create from getobjectFromForm() and then pushes it on to the corresponding array in the allthings object
   
    2.3 Then saves the allthings object to localStorage

    2.4 Then will call rerenderall() see below for description. 

```javascript
saveToArray(thingtosave)
   object = getobjectFromForm();
   allthings[thingtosave].push(object);
   savealltolocalstorage();
   rerenderall();
```  

### Save Data to Local Storage

3. As you see the savetoArray() calls the savealltolocalstorage() -> found in [main.js](https://github.com/NERVEUML/Test-runner-webapp/blob/single/www/js/main.js).
    
   3.1 this results in the allthings local object to match the local storage allthings object

```javascript
savealltolocalstorage()
    localStorage.setItem("allthings", JSON.stringify(allthings));

```  

