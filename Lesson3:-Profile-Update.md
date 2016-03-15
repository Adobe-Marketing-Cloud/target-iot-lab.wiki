## Objective

In this lesson you will learn how to use various ways to update profiles within Target. 
The Target profiles can be updated using mbox requests, profile update APIs, Bulk profile update APIs, or via the Marketing Cloud Customer Attributes capability.

You will use each of the API-based methods to update profiles.

## Exercise 1: View the profiles using the fetch API

* Step 3: Select the 1st API for "View Profile by thirdPartyId" and change the value **labuseridXX-visitor1** in the API URL to the value you entered on the SmartFridge webpage for the Profile Visitor ID (example: **labuserid01-visitor1**) and click "Send"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img6.png)

The response should show you the profile that was created by the server call from the SmartFridge page.


For example, change the profileId from labUserId1-1 to be : **labuseridXX-visitor1**

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img1.png)

## Exercise 2: Update the profile using Profile Update API

* Step 1: Open the postman call for "Profile Update"

* Step 2: Change the value for the query parameter "profile.activeState" to pass in a new value ( such as _*fitnessfreak*_, _*couchpotato*_ or _*marathoner*_ ).

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img2.png)

* Step 3: Fetch the profile using profile fetch, and you should see the new value as well.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img3.png)

* Step 4: Clear cookies on browser, refresh the kiosk web page, and enter your user name, and user Id and you should see the new profile value coming into the page.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img4.png)

## BONUS Exercise 3: Update the profile using Bulk Profile Update API

* **Note: this is an optional exercise: only work on this one once the others are complete in this lesson!**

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