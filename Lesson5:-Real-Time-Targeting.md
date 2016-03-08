##Objective

In this lesson, we will how a Mobile app can be used both for delivering a personalized experience and also to influence the visitor profile using a real time signal. Note that in the real world we can also pick this signal up from any IoT device such as a FitBit.

Our objective in this lesson is to review an existing mobile project, and have it run on a emulator on your lab machines. The mobile app is preconfigured to make a mbox request for "wellnessMobile" mbox. 

We will update the "LabUser1 - Wellness Activity" to also send a specific experience for the mobile mbox.

##Exercise 1: Update the Wellness Activity.

* Step 1: Login to target and locate the activity that you created in Lesson 2.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img8.png)

* Step 2: Edit the activity as follows:

Add a new location to each experience for the _wellnessMobile_ mbox.
* WellnessActiveStateUnknown audience should be shown _WellnessMobileDefault_ offer
* WellnessActiveStateCouchPotato should be shown _WellnessMobileCouchPotato_ offer
* WellnessActiveStateFitnessFreak should be shown _WellnessMobileFitnessFreak_ offer
* WellnessActiveStateMarathoner should be shown _WellnessMobileMarathoner_ offer

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img9.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img10.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img11.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img12.png)

* Step 3: Click Next after you have added the new offers for the wellnessMobile mbox , for each experience

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img13.png)

* Step 4: Click Next again on the overview of the activity, no changes are needed.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img14.png)

* Step 5: Click Save, without making any changes to the conversion step.

* Step 6: Lets test the changes by having a mobile application call this mbox!


##Exercise 2: Run Wellness Mobile application.

* Step 1: Open Android studio

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img1.png)

* Step 2: Open the project tnt-auth-mobile

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img2.png)

* Step 3: Locate the class that makes the mbox request : .../tnt-auth-mobile/app/src/main/java/summit/adobe/com/summitauthmboxapp/TNTRequestService.java

````java
  public String getContent(String mbox, Map<String, String> mboxParameters,
                           Map<String, String> profileParameters) throws TntApiCallException {
    String host = StringUtils.defaultString(edgeHost, clientCode + ".tt.omtrdc.net");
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
      mboxRequestJson.put("profileParameters", new JSONObject(profileParameters));
      DataOutputStream dStream = new DataOutputStream(urlConnection.getOutputStream());
      dStream.writeBytes(mboxRequestJson.toString());
      dStream.flush();
      dStream.close();
      activity.debug("POST to " + url + " " + mboxRequestJson.toString());
````

* Step 4: Run the emulator, you will see a default view, with a form to enter the Lab User name and profile id.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img3.png)

* Step 5: Enter Lab User Name, and Profile User Id to match with your tests before and hit submit. 

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img4.png)

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img5.png)

You will start see messages in the debug console about the request being sent to the Target server, and the response.
![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img6.png)

* Step 7: Move your mouse over the form in the mobile app, you will see the activeState move from couchPotato to fitnessfreak and then to marathoner.

You should see the HomeAutomationServer immediately change the experience at real time showing the corresponding colored light bulb when the experience changes.

![](http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson5_img7.png)
http://adobe-marketing-cloud.github.io/target-iot-lab/lab-images/lesson4_img9.png

