##Objective

This lesson will get you familiar with the tools that will be used during the session. 
You will do some basic operations with each tool to make sure that the rest of the lessons can be completed without issues.

Here are few things will be needed before you begin your lab:

* Your Lab User Id. This will be of the format : labuserXX. The user Id will be used to prefix all your work during the lab session.
* Your Adobe ID/ password. This will be used by you to login to the marketing cloud.

##Exercise 1: Adobe Target – a quick intro

In this exercise, you will familiarize yourself with Adobe Target's UI. You will log into the Adobe Marketing Cloud and access Adobe Target to view a list of activities. 

* Step 1: Browse to url for Adobe Marketing Cloud: https://adobesummit021.marketing.adobe.com/content/mac/adobesummit021/target/activities.html

* Step 2a: Choose "Sign in with Adobe ID" blue button from the login page. If prompted for which account to use, select "Adobe ID/Personal account" and not "Enterprise ID/Company or school account".

* Step 2b: Login using your Adobe Id. For example:
User Name: ninair+lab01@adobe.com
Password: *******

* _**Note** : Your adobe id, password will be provided by your instructor._

* Step 3: Click on the "Target" link on left pane. After clicking the "Target" link you will see a "Target" card in the main pane. Please click the "Target" card to see the list of activities.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img1.png)

*KF - at this point maybe we walk someone through a simple activity to explain: activity, offers, audience, experience, profile, location (mbox)?

##Exercise 2: Your Wellness Site - first look.

In this exercise, you will familiarize yourself with the SmartFridge Wellness application that we will be using throughout this lab. 
The SmartFridge application has already been instrumented with Target code for your convenience.

* Step 1: Visit the web page that you will be personalizing. You will see an empty form as shown in the image below.  [http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-demo/index.html](http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-demo/index.html)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img2.png)

* Step 2: Navigate to the bottom of page and fill form, specifying the user name to your lab user name like _labuser1_, and profile user id to be _labuserX-profile1_. Click OK.

On the site you will see a default greeting and an image delivered by Target

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img3.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img3a.png)

##Exercise 3: Chrome Browser Tools : Using PostMan plugin to see APIs in action

In Exercise 3, you will get familiar with PostMan and Target APIs.

PostMan is a useful Chrome browser plugin that can be used to exercise REST api calls. We will be using this tool throughout this lab to test out various Target APIs.

(Note: If PostMan collection is missing please import it from https://www.getpostman.com/collections/bdd56f243c69d69e9ac8 )

* Step 1: Click on the PostMan Icon on the Chrome browser toolbar, or access from Plugins

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img4.png)

* Step 2: View the collections

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img5.png)

* Step 3: Select the entry for "Get Profile", enter the value for the UserName you used earlier and click "Send"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img6.png)

You should be seeing the profile that was updated by you from the wellness site.

##Exercise 4: Android Studio: Launch the simulator.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img7.png)

## Conclusion

You are now ready with all the tools needed for the rest of the lab.


