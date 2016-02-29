# L321 - Target everywhere: Power experiences across IoT using Adobe Target APIs

##Introduction

Personalization is everywhere, and with Adobe Target APIs, you can enable a consistent and continuous experience across a wide variety of digital touch-points. In this session we show how Adobe Target can be used to deliver personalization and targeting to any Internet-connected device, such as a kiosk, TV screen or in-store digital signage. We will get you hands on with the Target APIs to create experiences to power cross device personalization.

##Key takeaways: 

* Introduction to Adobe Target APIs, including testing, delivery and activity and campaign management
* Hands-on experience using Adobe Target APIs in a cross-channel use case
* Use third-party IDs and profile data to target across channels

In this lab we try to simulate an use-case for a group of marketers and developers that work at a major appliance manufacturer (think GE).  Our team is focused on light bulbs.  We released a smart light bulb last year.

##The marketing problem

The market for smart light bulbs is getting competitive.  We need to find a way to differentiate our brand to improve retention (% customers that re-buy our light bulb).  How will we do this?

##What do we know? 

Research has shown the following: 
1) wellness is very important to our customers, 
2) a high % of our light bulb customers have a mobile phone with our app installed, 
3) levels of light can impact someone’s mood and motivation.

##What will we do?  

We will introduce "wellness capabilities" to a cross device experience including:

* Web Page that shows an image to reflect the current mood of the person
* A light bulb that dims or brightens up controlled by a Home Automation Server application
* A mobile app that shows a personalized experience, while picking up real time signals to indicate activity.
  
We will use Adobe Target to deliver personalized experience based on a visitors profile to a web page, as well as the Light bulb. We will take in accelerometer signals from the customers mobile device and use that to change the brightness of the lights and the content in the user’s mobile app. 

If someone needs to be more active, we show a brighter light and a running image on the app.  If someone has been very active we show a dimmer light and a meditation image on the app.  We will also allow profiles to be updated based on third party data ( activity data from Fitbit ) to personalize the experience.

##How will we measure success? 

We will compare retention data for people who have taken advantage of the "wellness capabilities" vs. those who have not (this is theoretical but we will show some stats for the purpose of the story)

