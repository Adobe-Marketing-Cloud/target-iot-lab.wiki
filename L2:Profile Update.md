## Objective

In this lesson you will learn how to use various ways to update profiles within Target. The Target profiles can be updated using mbox requests, profile update apis, or Bulk profile update APIs.
You will use each of these methods to update profiles.

## Exercise 1: Passing profile parameters via mbox requests

In this exercise, we will review our wellness web application to check how profile parameters are passed in.

* Step 1: In the Chrome browser, navigate to the javascript source 
http://adobe-marketing-cloud.github.io/target-api-examples/wellness-demo/js/site.js

* Step 2: Note how the JS file has a profile. parameter being passed in the code.

* Step 3: Update the JS file to pass in an additional parameter by editing the code.

* Step 4: Refresh the page and enter a new value for the new profile parameter

* Step 5: Use the profile fetch api to get the profile and see that the value is returned.


![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson2_img1.png)

## Exercise 2: Update the profile using Profile Update api

* Step 1: Open the postman call for "Profile Update"

* Step 2: Change the value for the query parameter to pass in the new value.

* Step 3: Refresh the web page now, and you should see the new profile value coming into the page.

* Step 4: Fetch the profile using profile fetch, and you should see the new value as well.

## Exercise 3: Update the profile using Bulk Profile Update api

* Step 1: Open the postman call for "Bulk Profile Update V1"

* Step 2: Edit the file "bulk_profiles.txt", and add a new line for your user as follows:
<USERID>,attribute_value1, attributes_value2
	
* Step 3: Run the postman call.

* Step 4: Fetch the profile using profile fetch, and you should see the new value as well.

## Conclusion

In this lesson you learnt how Target allows you to update the profiles within and out of the context of mbox calls. We will be using this technique as we build out the wellness app even further.