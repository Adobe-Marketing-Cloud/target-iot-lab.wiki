##Objective

In this lesson, you will be setting up an experience targeted activity to personalize the wellness demo site.

Our goal is to setup an activity that will be powering experiences for the web page. Our goal is to setup an activity for 4 experiences targeted to a visitors profile attribute called "activeState".

We will be following these rules to set up our experience in this lesson.

* Show "WellnessDefault" offer for a visitor whose activeState is unknown
* Show "WellnessCouchPotato" offer for a visitor with activeState = "couchpotato" 
* Show "WellnessFitnessFreak" offer for visitor profile activeState = "fitnessfreak"
* Show "WellnessMarathoner" offer for visitor profile activeState = "marathoner"


##Exercise 1: Create the XT activity.

* Step 1: Navigate to [https://adobesummit021.marketing.adobe.com/content/mac/adobesummit021/target/activities.html](https://adobesummit021.marketing.adobe.com/content/mac/adobesummit021/target/activities.html)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img1.png)

* Step 2: Click on Create Activity, and choose Experience Targeted 

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img2.png)

* Step 3: In the New Activity window, choose Form based Activity

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img3.png)

* Step 4: Choose the wellnessImageMbox from the drop down as shown (*KF- CHANGE 'IMAGE' TO 'FRIDGE)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img4.png)

* Step 5: Change the Offer to be WellnessKioskDefault as shown (*KF- CHANGE 'KIOSK' to 'FRIDGE')

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img5.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img6.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img7.png)

* Step 6: Click on "Add Refinements" to the location to add a mbox parameter check, to make this activity unique to your labuser id.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img8.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img9.png)

* Step 7: Click on the drop down next to "All Visitors", and choose the audience WellnessActiveStateUnknown 

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img10.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img11.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img12.png)

* Step 8: Add the rest of the experiences for WellnessImageCouchPotato, WellnessImageFitnessFreak and WellnessImageMarathoner, to end up with the following views

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img13.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img14.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img15.png)

Your final setup should look like this

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img16.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img17.png)

* Step 9: Make sure you name your activity prefixed with LabuserX Wellness Activity before you save it !

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img17.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img18.png)

* Step 10: Click Next, and choose _Conversion_ as the primary goal, and action as _"Viewed an mbox"_ and _"** display mboxes **"_

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img19.png)

* Step 11: Click Activate

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img20.png)

* Step 12: Go to the web page, and refresh the page. You should see that no content is returned, this is because your activity requires you to pass in "labuserX" as the name mbox parameter.

 [http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-demo/index.html](http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-demo/index.html)


![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img21.png)

* Step 13: Enter your lab user name and the User id like below and click Ok.

User Name = labuserX 
Profile UserId = labuserX-1

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img22.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img23.png)


* Step 14: Now try updating your profile to various radio button options and see the profile targeting in action.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img24.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson2_img25.png)


##Conclusion

In this lesson we learnt how to create an Experience Targeted Activity.










