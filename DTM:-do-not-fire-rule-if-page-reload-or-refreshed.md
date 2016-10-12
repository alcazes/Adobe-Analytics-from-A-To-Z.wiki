Check this first: http://stackoverflow.com/questions/5004978/check-if-page-gets-reloaded-or-refreshed-in-javascript

So when the page is loaded for the first time the following:
````javascript
    window.performance.navigation
````
Return this:
````javascript
    PerformanceNavigation { type: 0, redirectCount: 0 }
````
Now if you reload the page you should see the following:
````javascript
    PerformanceNavigation { type: 1, redirectCount: 0 }
````
To check if page was reloaded but not to prevent the page load rule to fire. You need to put:
````javascript
    return false;
````
So the final code should look as follow:
````javascript
    var loadRule = true;
     
    if(window.performance)
    {
        //Reload of page
        if(performance.navigation.type  == 1 ){
            loadRule = false;
        }
    }
    return loadRule;
````
I would also advise you to put this custom code in a Data Element to reuse it in all of your rules: example data element : loadRule
````javascript
    //Place in condition of any rule
    return _satellite.getVar("loadRule");
````

