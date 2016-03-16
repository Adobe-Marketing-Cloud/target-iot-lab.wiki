##Objective

In this lesson, you will be setting up an experience targeted activity to personalize the SmartFridge web page.

Our goal is to setup an activity that will be powering experiences for the SmartFridge web page. We will setup an activity for 4 experiences targeted to a visitor's profile attribute called "activeState".

We will be following these rules to set up our experience in this lesson.

![](https://github.com/Adobe-Marketing-Cloud/target-iot-lab/blob/master/lab-images/activestate-offers.jpg)

* Show "Fridge_Default" offer for a visitor whose activeState is unknown
* Show "Fridge_CouchPotato" offer for a visitor with activeState = "couchpotato" 
* Show "Fridge_FitnessFreak" offer for visitor profile activeState = "fitnessfreak"
* Show "Fridge_Marathoner" offer for visitor profile activeState = "marathoner"


##Exercise 1: Create the XT activity.

* Step 1: Navigate to [https://adobesummit021.marketing.adobe.com/content/mac/adobesummit021/target/activities.html](https://adobesummit021.marketing.adobe.com/content/mac/adobesummit021/target/activities.html)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img1.png)

* Step 2: Click on Create Activity, and choose Experience Targeted 

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img2.png)

* Step 3: In the New Activity window, choose Form based Activity

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img3.png)

* Step 4: Choose the wellnessFridgeMbox from the drop down as shown for "LOCATION 1"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img4.png)

* Step 5: Change the Default Content by clicking the triangle to the right and select "Change Offer"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img5.png)

Select the Fridge_Default offer which will be the new default offer for this activity.

![](https://github.com/Adobe-Marketing-Cloud/target-iot-lab/blob/master/lab-images/lesson2_selectoffer.jpg)

The Fridge_Default was a HTML offer that was previously created. You can see the contents of the HTML offer below.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img6.png)

* Step 6: Click on "Add Refinements" to the location to add a mbox parameter check, to make this activity unique to your labuser id. Under "Add Rule" select "mbox parameter".

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img8.png)

Change the "Parameter" to "name". Select the evaluator to be "is (case senstive)". Type your unique labuser id as the value to be checked.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img9.png)

* Step 7: Click on the drop down next to "All Visitors", and choose the audience WellnessActiveStateUnknown 

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img10.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img11.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img12.png)

* Step 8: Add the rest of the experiences as follows:

1. WellnessCouchPotato audiences --> Fridge_CouchPotato offer
1. WellnessFitnessFreak --> Fridge_FitnessFreak offer
1. WellnessMarathoner --> Fridge_Marathoner offer

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img13.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img14.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img15.png)

Click Next, Your final setup should look like this

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img17.png)

* Step 9: Make sure you name your activity as "_Labusername_ - Wellness Activity" before you save it !

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img17.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img18.png)

* Step 10: Click Next, and choose _Conversion_ as the primary goal, and action as _"Viewed an mbox"_ and _"** display mboxes **"_. Remember to "Save" your activity.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img19.png)

* Step 11: You have now created an activity but it is currently inactive. Go back into your activity and click the "Activate" button to make it active.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img20.png)

* Step 12: Go back to the SmartFridge Display that you have already opened in your browser. Refresh the page to clear out any previously entered lab user name. 
You should see that no content is returned, this is because your activity requires you to pass in "labuserX" as the name mbox parameter.

 [http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-kiosk/index.html](http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-kiosk/index.html)


![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img21.png)

* Step 13: Enter your lab user name and the User id like below and click Ok.

User Name = labuserid02 
Profile UserId = labuserid02-visitor1

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img22.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img23.png)


* Step 14: In the SmartFridge Kiosk page, access the "Update Active State" menu to change the activeState and see the experience targeting in action.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img24.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img25.png)


##Conclusion

In this lesson we learnt how to create an Experience Targeted Activity.









