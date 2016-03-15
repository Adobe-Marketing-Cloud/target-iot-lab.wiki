##Objective

This lesson will get you familiar with the tools that will be used during the session. 
You will do some basic operations with each tool to make sure that the rest of the lessons can be completed without issues.

Here are few things will be needed before you begin your lab:

**KR**add this part to PPT deck**
* **Your Lab User Id**. This will be of the format : LabUserIdXX. The user Id will be used to prefix all your work during the lab session.
* **Your Adobe ID/ password**. This will be used by you to login to the marketing cloud.

##Exercise 1: Adobe Target – a quick intro

In this exercise, you will familiarize yourself with Adobe Target's UI. You will log into the Adobe Marketing Cloud and access Adobe Target to view a list of activities. 

* Step 1: Browse to url for Adobe Marketing Cloud: https://adobesummit021.marketing.adobe.com/content/mac/adobesummit021/target/activities.html

* Step 2a: Choose "Sign in with Adobe ID" blue button from the login page. If prompted for which account to use, select "Adobe ID/Personal account" and not "Enterprise ID/Company or school account".

* _**Note** : Your adobe id, password will be provided by your instructor._

* Step 2b: Login using your Adobe Id. For example:  
User Name: **userID**@adobe.com  
Password: *******

* Step 3: Click on the "Target" link on the left pane under "Solutions". After clicking the "Target" link you will see a "Target" card in the main pane. Please click the "Target" card to get into Target.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img1.png)

Adobe Target is where you will create the experiences to deliver to your various devices.

*KF - at this point maybe we walk someone through a simple activity to explain: activity, offers, audience, experience, profile, location (mbox)?

##Exercise 2: SmartFridge Wellness Application - first look.

In this exercise, you will familiarize yourself with the SmartFridge Wellness application that we will be using throughout this lab. The SmartFridge application has already been instrumented with Target code for your convenience. 

**Note: For this lab, we will be using a webpage to mimic the SmartFridge interface.**

* Step 1: Visit the SmartFridge web page. [http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-kiosk/index.html](http://adobe-marketing-cloud.github.io/target-iot-lab/wellness-kiosk/index.html)
You will see an empty form as shown in the screenshot below. 

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img2.png)

* Step 2: In the form on the right of the page, specify your lab username that you used to login to Target, like **labUserId1** in the field labeled "Enter Lab User Name".
* For the "Enter Profile VisitorId" field, enter an ID to identify you as a visitor to the page. Use your labUserId combined with a visitor ID. For example, enter **labUserId1_visitor1**. 

**Note: Write down the value that you use here, as you'll need it in future lessons.**

* Click OK

Right below the OK button, you will see a text window that shows what is being sent in the Target request. The Target request did not change the site since we have not yet setup the activity, but lets change that in the next lesson.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img3.png)

##Exercise 3: Chrome Browser Tools : Using PostMan plugin to see APIs in action

**KR - update screenshots to use the Chrome plugin version of Postman**

In Exercise 3, you will get familiar with PostMan and Target APIs.

PostMan is a useful Chrome browser plugin that can be used to make REST api calls. We will be using this tool throughout this lab to test out various Target APIs.

*KR Add a screenshot of the PostMan icon in Windows Chrome Browser

(Note: If PostMan collection is missing please import it from https://www.getpostman.com/collections/bdd56f243c69d69e9ac8 )

* Step 1: Click on the PostMan Icon on the Chrome browser toolbar, or access from Plugins

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img4.png)

* Step 2: View the collections  
  A collection is a set of APIs that allows you to save data from one API and use it in another API in the same collection. We'll use these APIs to get authentication tokens and other information, and then use them to make updates and read information in Target.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img5.png)

* Step 3: Select the 1st API for "View Profile by thirdPartyId" and change the value **labUserId1-1** in the API URL to the value you entered on the SmartFridge webpage for the Profile Visitor ID (example: **LabUserId1_visitor1**) and click "Send"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img6.png)

The response should show you the profile that was created by the server call from the SmartFridge page.

##Exercise 4: IntelliJ: Launch the IDE.

Open the IntelliJ community edition and open the project for "wellness-desktop"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img7.png)

##Exercise 5: Android Studio: mobile application development.

Open the Android Studio and open the project for "wellness-mobile"

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson1_img8.png)





## Conclusion

You are now ready with all the tools needed for the rest of the lab.


