# Official documentation for performanceTiming plugin

You can find the official documentation [here](https://marketing.adobe.com/resources/help/en_US/sc/implement/performanceTiming.html)

# Explanation on how the plugin works

So by default the implementation needs 10 events that will capture the following from **performance.timing**.

|Event| Name |Calculated From|
| --- | --- | --- |
|1 |Redirect Timing| fetchStart - navigationStart|
|2 |App Cache Timing| domainLookupStart - fetchStart|
|3 |DNS Timing| domainLookupEnd - domainLookupStart|
|4 |TCP Timing| connectEnd - connectStart|
|5 |Request Timing| responseStart - connectEnd|
|6 |Response Timing| responseEnd - responseStart|
|7 |Processing Timing| loadEventStart - domLoading|
|8 |onLoad Timing| loadEventEnd - loadEventStart|
|9 |Total Page Load Time| loadEventEnd - navigationStart|
|10 |Performance Instances| Counter|

**This would be the overall performance of the webpage.**

So to use it successfully you need to reference this in AppMeasurement.js (if you choose these events) :

````
s.pte = 'event10,event11,event12,event13,event14,event15,event16,event17,event18,event19'
//[--------------------------- 1 to 8 ----------------------------------][-- 9 --][- 10 -]
s.ptc = false;
````

Make sure to use the plugin getPreviousValue to capture the previous pageName value as the data returned are for the previous page. This plugin should be used in doPlugins function: 

````
/* Performance Timing */
s.eVar9 = s.getPreviousValue(s.pageName,'gpv_v9','');  //Record the previous page name in the designated eVar of your choice
````

On top of this first functionality of global web page performance, you can also capture performance data about each asset of the previous page. The plugin can optionally use the performanceEntries object to record the **asset name, asset load time start, and asset load time duration** details for each individual asset loaded on a given page.
**You will need to use a list var and make sure to configure it to expire on hit and separator needs to be !**. 
To use this functionality you will simply need to use this line of code in doPlugins :
````
s.performanceTiming('list2'); // in this example we use the list var 2
````
Explanation of the data being returned:

* The list var will contain values from performance.getEntries()
  * Each entry will be separated by an exclamation point “!”. For each entry we will capture the following:
    * Name of entry|startTime|duration
    * startTime correspond to the start time of the request (fetchStart) in comparison to the beginning of the page load.
    * duration correspond to the total of time that it took for the request to be sent (fetchStart - ResponseStart)(does not include response time).
    * So the list var contains:
      * the fully-resolved URL of the attribute| the time a resource started being fetched | the overall time required to fetch the resource

**Warnings :**
* The content on the list var can contain a lot of data:
  * Make sure that you have implemented Latest VisitorID services and AppMeasurement so the image request is sent via POST if it is too long
  * You can quickly run into the issue where there are too many uniques values being sent to the list var. You will therefore meet unique exceeded. It is therefore required to enable the list var tracking for only 1- 2 days at a time. 
