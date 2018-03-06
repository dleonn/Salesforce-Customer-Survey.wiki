# Welcome to the Salesforce-Customer-Survey wiki!

The idea of this project is to show a survey where the customer can rate the service a company provided to him.

Requirements

- Force.com Site
- Visual force page with Angular + Bootstrap (if you want you can use your own css3 classes)

Step by Step

This diagram explains what we have to do : 

![Diagram](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/DER_QSS.png)

We have to create two custom objects : 
* CustomerService - Object which will have a sum of all of its CustomerServiceQuestion ratings
* CustomerServiceQuestion - Object with Question and rating

(You can name them with the name you want)

Let me share you the object configuration for both Objects.

CustomerService

![CustomerService](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/CustomerService.png)


CustomerServiceQuestion

![CustomerServiceQuestion](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/CustomerServiceQuestio.png)

And the communication between Force.com Site and the Apex Controller will work like this : 

![Diagram](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/Function_CSS.png)

I created a Custom Setting where I can create Questions in a way I dont have to modify the code, but of course, maybe this wont suit your needs but probably this will give you more ideas : 

Custom Setting

![Custom Setting](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/CustomSetting.png)

When you click Manage you can "Create your questions"

![Questions](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/CSQ_CustomSettings.png)

And when you create them it will look something similar like this

![Question detail](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/CSQ_Detail.png)

Ok, now let's see what you will get when you send your survey answers, the image below shows what the JSRemoting method sends back after making the insertion of the CustomerService and CustomerServiceQuestion objects

![Example](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/CSS_Example.png)

And this is what you will see (I just made it simple)

![Web example](https://github.com/dleonn/Salesforce-Customer-Survey/blob/master/img/CSS_Example_Web.png)

Once you have everything working, you can make something like this to make even more visual the rating on your CustomerService object : 

https://success.salesforce.com/answers?id=90630000000gzeVAAQ (Lead Quality or Lead Score)

Hope this help you to make an even better and complex page of customer survey !

😎 