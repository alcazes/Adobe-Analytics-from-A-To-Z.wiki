* [Simple JavaScript Array](#simple-javascript-array)
* [Complex JSON object containing Arrays](#complex-jso-object-containing-arrays)

# Simple JavaScript Array

Simple JavaScript Array
````javascript
var testArray = ["value1","value2","value3"];
````
By default in JavaScript if you want to extract first value then you would use
````javascript
testArray[0]
````

In DTM it is different. If you want to create a data element to extract first value then you will have to use:
````
testArray.0
````

Example of rule: 

![Example1](https://github.com/alcazes/Adobe-Analytics-from-A-To-Z/blob/master/wiki/images/DTM/Data%20Element/Array/example1.png)

Outcome in browser console:

![Example1 outcome](https://github.com/alcazes/Adobe-Analytics-from-A-To-Z/blob/master/wiki/images/DTM/Data%20Element/Array/example1%20outcome.png)

# Complex JSON object containing Arrays

Complex JSON object using Array
````javascript
var digitalData = {
            "user" : [{
                "profile" : [{
                    "profileInfo" : {
                        "userName" : "Alexis"
                    }
                }]
            }]
        }
````

By default in JavaScript if you want to extract userName value then you would use
````javascript
digitalData.user[0].profile[0].profileInfo.userName
````

In DTM it is different. If you want to create a data element to extract userName value then you will have to use
````
digitalData.user.0.profile.0.profileInfo.userName
````

Example of rule: 

![Example2](https://github.com/alcazes/Adobe-Analytics-from-A-To-Z/blob/master/wiki/images/DTM/Data%20Element/Array/example2.png)

Outcome in browser console:

![Example2 outcome](https://github.com/alcazes/Adobe-Analytics-from-A-To-Z/blob/master/wiki/images/DTM/Data%20Element/Array/example2%20outcome.png)
 

>So to be able to extract value from an array in JavaScript you would use arrayName[x] where x is the index of the value >in the array.
>
>In DTM when you use a data element based on JS path then you will need to use the following if you want to extract a >value from a JavaScrtipt array : arrayName.x where x is the index of the value in the array.
