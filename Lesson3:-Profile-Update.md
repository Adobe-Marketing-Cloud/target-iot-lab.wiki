## Objective

In the previous lesson, we were able to update the active state for a give Profile ID using the SmartFridge Display. 
In this lesson you will learn how to update Profile ID information via API.

You will use each of the API-based methods to update profiles.

## Exercise 1: View the profiles using our Profile Fetch API 

In this exercise, you will use the API to pass a Profile ID (labuserXX-visitor1) to Target. You will receive a response containing the activity state associated with that Profile ID.  

In our last lesson we set the activity state for labuserXX-visitor1 to "marathoner" using the SmartFridge Display.  

* Step 1: Select the 1st API in the collection: "01. View Profile by thirdPartyId". Change the value **labuseridXX-visitor1** in the API URL to the value you entered on the SmartFridge Display for the Profile ID (example: **labuserid01-visitor1**). Click "Send".

![](https://github.com/Adobe-Marketing-Cloud/target-iot-lab/blob/master/lab-images/Lesson3_updatelabuserid.PNG)

The response should reflect the activity state that you set for the user in the SmartFridge Display, "marathoner". 

![](https://github.com/Adobe-Marketing-Cloud/target-iot-lab/blob/master/lab-images/Lesson3_marathoner.PNG)

Note that there is a delay of several minutes between when you update the activity state in the SmartFridge Display and when it gets updated in the system.  If you change the activity state and then use the Profile Fetch API to check it, the update will take several minutes to reflect.  If you update the activity state via API, it will update immediately in the system.

## Exercise 2: Update the profile using Profile Update API

Next, let's update the profile for that Profile ID with a new activity state using the API.

* Step 1: Open the postman call "02. Update profile by thirdPartyID".

* Step 2: Go to the URL. Update the value for the query parameter "profile.activeState" to pass in a new value, *fitnessfreak*.  Do this by changing the text after "profile.activeState=" to *fitnessfreak*.

![](https://github.com/Adobe-Marketing-Cloud/target-iot-lab/blob/master/lab-images/Lesson3_updateactivitystate.PNG)

* Step 3: Now go back to the first call in the collection, "01.View profile by thirdPartyID".  Hit send again and you should see the response now reflect the _fitnessfreak _activity state within a couple of seconds.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img3.png)

* Step 4: Next, go back to the SmartFridge Display.  Hit "OK' again and you should see the image on left change.  This is because we just updated the activity state to fitness freak.

If this doesn't work, clear cookies on browser, refresh the kiosk web page, and re-enter your user name and user Id.  Then hit send again.

![](https://github.com/Adobe-Marketing-Cloud/target-iot-lab/blob/master/lab-images/Lesson3_fitnessfreakupdate.PNG)

## BONUS Exercise 3: Update the profile using Bulk Profile Update API

**Note: this is an optional exercise: only work on this one once the others are complete in this lesson!**

You can also update a group of profiles at once using the Target Bulk Profile Update API.

* Step 1: Open Postman and go to the click on the call _"09. Profile Batch Update"_


* Step 2: Edit the request body for the call, and change the contents of each row for profileIds to match your lab user.

````
batch=thirdPartyId,name,activeState
labuserid02-visitor1,Sid,couchpotato
labuserid02-visitor2,Akhil,marathoner
labuserid02-visitor3,Anshul,fitnessfreak
labuserid02-visitor4,Sachin,marathoner
labuserid02-visitor5,Jane,couchpotato
labuserid02-visitor6,Kristen,fitnessfreak
labuserid02-visitor7,Mark,couchpotato
labuserid02-visitor8,Ram,fitnessfreak
````

* Step 3: Click "Send" to run the command. The response will look like this:

````xml
<response>
    <success>true</success>
    <batchStatus>http://mboxedge28.tt.omtrdc.net/m2/adobesummit021/v2/profile/batchStatus?batchId=adobesummit021-756279005&m2Node=56</batchStatus>
    <message>Batch submitted for processing</message>
</response>
````

* Step 4: Fetch the profiles using profile fetch, and you should see the new values

## Exercise 4: Verify that profile targeting does work for the various profiles that you have updated using the API

* Step 1: Go to the wellness kiosk page, clear the cookies.

* Step 2: Login using different values of userid from the batch profile upload

* Step 3: Validate that you are seeing a different experience

## Conclusion

In this lesson you learnt how Target allows you to update the profiles within and out of the context of mbox calls. We will be using this technique as we build out the wellness app even further.