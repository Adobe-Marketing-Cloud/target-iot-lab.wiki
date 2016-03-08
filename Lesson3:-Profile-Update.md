## Objective

In this lesson you will learn how to use various ways to update profiles within Target. 
The Target profiles can be updated using mbox requests, profile update apis, or Bulk profile update APIs.

You will use each of these methods to update profiles.

## Exercise 1: View the profiles using the fetch api

* Step 1: Open the postman plugin and look for the "01. View profile by thirdPartyId". Edit the Parameter to match the userId you tried and view the response.

For example, change the profileId to be : _*labUserId1-1*_

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img1.png)

## Exercise 2: Update the profile using Profile Update api

* Step 1: Open the postman call for "Profile Update"

* Step 2: Change the value for the query parameter "profile.activeState" to pass in a new value ( such as _*fitnessfreak*_, _*couchpotato*_ or _*marathoner*_ ).

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img2.png)

* Step 3: Fetch the profile using profile fetch, and you should see the new value as well.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img3.png)

* Step 4: Clear cookies on browser, refresh the kiosk web page, and enter your user name, and user Id and you should see the new profile value coming into the page.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson3_img4.png)

## Exercise 3: Update the profile using Bulk Profile Update api

* Step 1: Open a shell terminal or console on your PC, and go to Desktop where profileupdate.txt is saved.

* Step 2: Edit the file "profileupdate.txt", and change the contents as you see fit.

Note: You can get a sample of this file from:
[http://adobe-marketing-cloud.github.io/target-iot-lab/profileupdate.txt](http://adobe-marketing-cloud.github.io/target-iot-lab/profileupdate.txt)

````
batch=thirdPartyId,name,activeState
labUserId1-1,Nipun,couchpotato
labUserId1-2,John,marathoner
labUserId1-3,David,fitnessfreak
labUserId1-4,Mary,marathoner
labUserId1-5,Jane,couchpotato
labUserId1-6,Kristen,fitnessfreak
labUserId1-7,Mark,couchpotato
labUserId1-8,Ram,fitnessfreak
````

* Step 3: Run the following from command line:

<code>
ninair-osx:src ninair$ curl -X POST --data-binary @profileupdate.txt https://adobesummit021.tt.omtrdc.net/m2/adobesummit021/v2/profile/batchUpdate -k
<response><success>true</success><batchStatus>http://mboxedge28.tt.omtrdc.net/m2/adobeinternalsummitl/v2/profile/batchStatus?batchId=adobeinternalsummitl-1471666876&m2Node=43</batchStatus><message>Batch submitted for processing</message></response>
</code>

<code>
ninair-osx:src ninair$ curl "http://mboxedge28.tt.omtrdc.net/m2/adobeinternalsummitl/v2/profile/batchStatus?batchId=adobeinternalsummitl-1471666876&m2Node=43"
<response><batchId>adobeinternalsummitl-1471666876</batchId><profile><id>labuser3</id><status>success</status></profile><profile><id>labuser1</id><status>success</status></profile><profile><id>labuser5</id><status>success</status></profile><profile><id>labuser2</id><status>success</status></profile><profile><id>labuser4</id><status>success</status></profile></response>ninair-osx:src ninair$
</code>

* Step 4: Fetch the profiles using profile fetch, and you should see the new values

## Exercise 4: Verify that profile targeting does work for the various profiles that you have updated using the api

* Step 1: Go to the wellness kiosk page, clear the cookies.

* Step 2: Login using different values of userid from the batch profile upload

* Step 3: Validate that you are seeing a different experience

## Conclusion

In this lesson you learnt how Target allows you to update the profiles within and out of the context of mbox calls. We will be using this technique as we build out the wellness app even further.