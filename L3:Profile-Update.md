## Objective

In this lesson you will learn how to use various ways to update profiles within Target. 
The Target profiles can be updated using mbox requests, profile update apis, or Bulk profile update APIs.

You will use each of these methods to update profiles.

## Exercise 1: View the profiles using the fetch api

* Step 1: Open the postman plugin and look for the "01. View profile by thirdPartyId". Edit the Parameter to match the userId you tried and view the response.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-demo/lab-images/lesson3_img1.png)

## Exercise 2: Update the profile using Profile Update api

* Step 1: Open the postman call for "Profile Update"

* Step 2: Change the value for the query parameter "profile.mood" to pass in a new value.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-demo/lab-images/lesson3_img2.png)

* Step 3: Clear cookies on browser, refresh the web page, and enter your user name and you should see the new profile value coming into the page.

* Step 4: Fetch the profile using profile fetch, and you should see the new value as well.

## Exercise 3: Update the profile using Bulk Profile Update api

* Step 1: Open a shell terminal and go to a specific folder.

* Step 2: Edit the file "bulk_profiles.txt", and add a new lines for new profiles as follows:

Note: You can get a sample of this file from:
[http://adobe-marketing-cloud.github.io/target-iot-lab/profileupdate.txt](http://adobe-marketing-cloud.github.io/target-iot-lab/profileupdate.txt)

<code>
batch=thirdPartyId, name, mood
labuser1-id1, User1, glad
labuser1-id2, User2, glad
labuser1-id3, User3, grim
labuser1-id4, Mary, angry
labuser1-id5, Jane, grim
</code>	

* Step 3: Run the following from command line:

<code>
ninair-osx:src ninair$ curl -X POST --data-binary @profileupdate.txt https://adobeinternalsummitl.tt.omtrdc.net/m2/adobeinternalsummitl/v2/profile/batchUpdate -k
<response><success>true</success><batchStatus>http://mboxedge28.tt.omtrdc.net/m2/adobeinternalsummitl/v2/profile/batchStatus?batchId=adobeinternalsummitl-1471666876&m2Node=43</batchStatus><message>Batch submitted for processing</message></response>
</code>

<code>
ninair-osx:src ninair$ curl "http://mboxedge28.tt.omtrdc.net/m2/adobeinternalsummitl/v2/profile/batchStatus?batchId=adobeinternalsummitl-1471666876&m2Node=43"
<response><batchId>adobeinternalsummitl-1471666876</batchId><profile><id>labuser3</id><status>success</status></profile><profile><id>labuser1</id><status>success</status></profile><profile><id>labuser5</id><status>success</status></profile><profile><id>labuser2</id><status>success</status></profile><profile><id>labuser4</id><status>success</status></profile></response>ninair-osx:src ninair$
</code>

* Step 4: Fetch the profiles using profile fetch, and you should see the new values

## Exercise 4: Verify that profile targeting does work for the various profiles that you have updated using the api

* Step 1: Go to the wellness app page, 

* Step 2: login using different values of userid from the batch profile upload

* Step 3: Validate that you are seeing a different experience

## Conclusion

In this lesson you learnt how Target allows you to update the profiles within and out of the context of mbox calls. We will be using this technique as we build out the wellness app even further.