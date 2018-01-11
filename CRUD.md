Create, Read, Update and Delete Process. 

All updates are logged and save with HTML5 localStorage.

### Get Data

1. The first step on creating data is to write into one of the three forms:

   1.1 The function getObjectFromForm() -> found in [main.js](https://github.com/NERVEUML/Test-runner-webapp/blob/single/www/js/main.js)
   
    1.2 This will return an object containing the from each input element for the given form. The form is defined by the idname parameter. Below is an example of what that might. [Data Models](https://github.com/NERVEUML/Test-runner-webapp/wiki/Data-Models)
```javascript
getobjectFromForm(idname){
   return KeyVaueObject;
}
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
saveToArray(thingtosave){
   object = getobjectFromForm();
   allthings[thingtosave].push(object);
   savealltolocalstorage();
   rerenderall();
}
```  

### Save Data to Local Storage

3. As you see the savetoArray() calls the savealltolocalstorage() -> found in [main.js](https://github.com/NERVEUML/Test-runner-webapp/blob/single/www/js/main.js).
    
   3.1 this results in the allthings local object to match the local storage allthings object

```javascript
savealltolocalstorage(){
    localStorage.setItem("allthings", JSON.stringify(allthings));
}
```  

### Update and Display the Data

4. The rerenderall() calls the specific elements to reload the objects from local storage.

```javascript
function rerenderall() {
  rerenderElements('runs');
  rerenderElements('configs');
  rerenderElements('locations');
  rerenderElements('evals');
}
```
    4.1 rerender elements grab the list id sets the .innerHTML to empty and reloads all new data 


``` javascript
// the rerender elemtents is broken down to
 function rerenderElements(kv){
  list =  getElementbyId(kv);
    if(kv = runs) if(kv= configs) if(kv=locations) if(kv=eval)
// calls one of the following fucntions
createRunElements();
createConfigElements();
createEvalElements();
createLocationElements();

```

### Load on refresh from local Storage

 5. This is done just with just using the localStorage.getItem() call and below is the function I created to be called on document.onreadystatechange = () => 

```javascript

function returnallfromlocalstorage() {
  return JSON.parse(localStorage.getItem("allthings"));
}

// This function is called here :
 document.onreadystatechange = () => {
  if (localStorage.allthings !== undefined) {
    allthings = returnallfromlocalstorage();
    rerenderall();
  }
};
```

### Delete data from lists

6. This is done by calling a function deleteElementFromAllThings(thingtype, idx) which takes the item of the array it is being called on. Then will remove is from the global allthings object. After that it will call the two previous mentioned functions rerenderall() and  savealltolocalstorage(). 

```javascript
function deleteElementFromAllThings(thingtype, idx) {
  var x = allthings[thingtype].splice(idx, 1);
  rerenderall();
  savealltolocalstorage();
  return x;
}
```




