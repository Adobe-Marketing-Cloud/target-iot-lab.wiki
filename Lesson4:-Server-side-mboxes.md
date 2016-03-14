##Objective

In this part of the lab we will demonstrate how you can use Adobe Target to control a physical light bulb using the **Server Side Delivery API**. The Server Side Delivery API can be used to integrate Adobe Target with any server side platform that can make HTTP calls. 

The lightbulb cannot operate without an application to control it.  As such, we have built an application that we will call the Wellness Home Automation server.  The Wellness Home Automation server will make an API call to Target using the **Server Side Delivery API**, determine the right experience to show, and then adjust the setting on the lightbulb accordingly.

Since we could not provide you all with an actual light-bulb, we have simulated one for you on your screen.  We will demo how the same setup can personalize the actual light bulb settings in the front of the room.
We will be doing the following :

* Setup a mbox request from the Wellness Home Automation server application.
* Update the Wellness activity that we setup in Lesson 2, to deliver a personalized experience to this new mbox.
* See how this is used to personalize the experience on the light bulb

For reference of the Server Side delivery mbox please review: [https://marketing.adobe.com/developer/documentation/test-target/serverside-delivery](https://marketing.adobe.com/developer/documentation/test-target/serverside-delivery)

##Exercise 1: Setting up your Home Automation Server project

The Home Automation Server is a Java project which will launch a simple screen to control our smart lightbulb.
We will be editing this project in IntelliJ (a Java development environment) and inspecting the server side mbox call.  

* Step 1: Open up IntelliJ , and launch the project "wellness-desktop"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img1.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img2.png)

* Step 2: Browse to the file ../target-iot-lab/wellness-desktop/src/com/adobe/summit2016/SessionMboxCallService.java

The following logic makes the call to Targets Edge server to fetch the mbox content.
You can see that the mbox name itself is being passed in from a different class ( Main ), and the call includes the third party id and the mbox parameters.

````java
	String url = "http://" + host + "/rest/v1/mbox/" + thirdPartyId +
            "?client=" + clientCode;
    try {
        URL urlToRequest = new URL(url);
        HttpURLConnection urlConnection = (HttpURLConnection) urlToRequest.openConnection();
        urlConnection.setDoOutput(true);
        urlConnection.setRequestMethod("POST");
        urlConnection.setRequestProperty("Content-Type", "application/json");
        JSONObject mboxRequestJson = new JSONObject();
        mboxRequestJson.put("mbox", mbox);
        mboxRequestJson.put("thirdPartyId", thirdPartyId);
        mboxRequestJson.put("mboxParameters", new JSONObject(mboxParameters));
        DataOutputStream dStream = new DataOutputStream(urlConnection.getOutputStream());
    ..
````



* Step 3: Execute the project ! You should see the following screen show up:

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img3.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img4.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img5.png)


* Step 4: Enter the value for your lab user in the User Name field, and the corresponding thirdPartyId value in the Profile UserId field like below:
User Name = labuser1
Profile UserId = labUserId1-1

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img6.png)

* Step 5: Click Submit, and you will see calls go out to Target and return a "default response" as shown. Click "Stop" after you have seen some responses.

<code>
	POST to http://adobesummit021.tt.omtrdc.net/rest/v1/mbox/labUserId1-1?client=adobesummit021 {"thirdPartyId":"labUserId1-1","mboxParameters":{"name":"labuser1"},"mbox":"wellnessHomeAutomationServer"}

	Response from Target: {"thirdPartyId":"labUserId1-1","edgeHost":"mboxedge28.tt.omtrdc.net","content":"","sessionId":"labUserId1-1"}
</code>

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img7.png)


Next, we will fix the Target activity to return a response for our new mbox !

##Exercise 2: Updating the Wellness activity for the new mbox.

* Step 1: Login to target and locate the activity that you created in Lesson 2.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img8.png)

* Step 2: We will be editing the activity as follows:

* WellnessActiveStateUnknown audience should be shown _LightBulb_Default_ offer
* WellnessActiveStateCouchPotato should be shown _LightBulb_CouchPotato_ offer
* WellnessActiveStateFitnessFreak should be shown _LightBulb_FitnessFreak_ offer
* WellnessActiveStateMarathoner should be shown _LightBulb_Marathoner_ offer

First click "Add Location" in the activity created in previous lesson, and choose _wellnessHomeAutomationServer_ mbox

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img9.png)

Now for each experience, choose the right "LighBulb" offer - as follows.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img10.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img11.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img12.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img12a.png)

* Step 3: Click Next after you have added the new offers for the wellnessHomeAutomationServer mbox , for each experience

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img13.png)

* Step 4: Click Next again on the overview of the activity, no changes are needed.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img14.png)

* Step 5: Click Save, without making any changes to the conversion step.

* Step 6: Lets test the changes, by going back to the Java application that is still running and clicking submit

You should see that we get a response for "Green" lightbulb since this corresponds to the thirdPartyId that we updated.

<code>
	POST to http://adobesummit021.tt.omtrdc.net/rest/v1/mbox/labUserId1-1?client=adobesummit021 {"thirdPartyId":"labUserId1-1","mboxParameters":{"name":"labuser1"},"mbox":"wellnessHomeAutomationServer"}

	Response from Target: {"thirdPartyId":"labUserId1-1","edgeHost":"mboxedge28.tt.omtrdc.net","content":"virtual_light=green\nphysical_light={\"color\": \"green saturation:0.5\", \"duration\": 1}\nname=Looking great nipun! Hit the gym!","sessionId":"labUserId1-1"}
	
</code>


![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img15.png)

* Step 7: You can go and update the profile in the web kiosk application for the same labuser and Profile User id, and see that the changes come thru after a short delay


##Conclusion

In this lesson we learnt how to make a server side api call to deliver mbox requests for a connected experience.
