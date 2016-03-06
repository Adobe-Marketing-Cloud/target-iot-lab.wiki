##Objective

In this lab, we want to show how the Wellness Mobile app can be used both for delivering a personalized experience, but also influence the visitor profile using a real time signal. Note that in the real world we can also pick this signal up from any IoT device such as a FitBit.

Our objecting in this lesson is to review an existing mobile project, and have it run on a emulator on your lab machines. The mobile app is preconfigured to make a mbox request for "wellnessMobile" mbox. 
We will update the "Wellness activity" to also send a specific experience for the mobile mbox.

##Exercise 1: Review and run the mobile app.

* Step 1: Open Android studio

* Step 2: Open the project tnt-auth-mobile

* Step 3: Locate the class that makes the mbox request

* Step 4: Run the emulator, see no default experience returned. ( this is because we dont have the activity updated yet)

* Step 5: Enter Lab User Name, and Profile User Id to match with your tests before and hit submit.

##Exercise 2: Update the Wellness Activity.

* Step 1: Login to target and locate the activity that you created in Lesson 2.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img8.png)

* Step 2: Edit the activity as follows:

Add a new location to each experience for the _wellnessHomeAutomationServer_ mbox.
# WellnessActiveStateUnknown audience should be shown _WellnessHomeAutoDefault_ offer
# WellnessActiveStateCouchPotato should be shown _WellnessHomeAutoCouchPotato_ offer
# WellnessActiveStateFitnessFreak should be shown _WellnessHomeAutoFitnessFreak_ offer
# WellnessActiveStateMarathoner should be shown _WellnessHomeAutoMarathoner_ offer

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img9.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img10.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img11.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img12.png)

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

