[Learning Tools Interoperability](https://www.imsglobal.org/activity/learning-tools-interoperability) (LTI) is a standard specification developed by IMS Global Learning Consortium. The principal concept of LTI is to establish a way of integrating rich learning applications with platforms like learning management systems, portals, learning object repositories, or other educational environments. 

In LTI the learning applications are called Tools (delivered by Tool Providers) and the LMS, or platforms, are called Tool Consumers.

## User Guide

As teacher, the fist step is create or select the class to allow the lti access:

Select the game
![1true](https://cloud.githubusercontent.com/assets/5657407/21312248/58f3c6f8-c5eb-11e6-95ad-ded730e2417a.png)

Create or select the class
![2true](https://cloud.githubusercontent.com/assets/5657407/21312250/5ab326d2-c5eb-11e6-92cd-fcab2c8ee454.png)

Once in the class, we will write our secret (any key) and we will press the button _Configure LTI_
![4true](https://cloud.githubusercontent.com/assets/5657407/21312255/5df366b8-c5eb-11e6-81ed-ac42c7f3e53b.png)

This operation will return three values ​​with which we must configure our LMS or "Tool Consumer", in our case Moodle
![5true](https://cloud.githubusercontent.com/assets/5657407/21312259/605e9742-c5eb-11e6-8006-7c17eacf4eae.png)

These values ​​are:
* Key and Secret, to validate the communication between the ToolProvider (rage-analytics in this case) and the ToolConsumer
* Launch URL, to tell the ToolProvider where to make the request to loggin the user

With these values ​​the following is to configure the ToolConsumer, Moodle in this example, for this we create an external tool activity.
![5-1](https://cloud.githubusercontent.com/assets/5657407/21312260/624d72ee-c5eb-11e6-88a5-3bf69dcd4271.png)

We have to configure the tool consumer with the key, the secret and the launch URL
![6](https://cloud.githubusercontent.com/assets/5657407/21312262/6445d474-c5eb-11e6-95e3-ba826fd0c7ac.png)

We save the configuration and enter the activity. We will be able to verify how the user is logged in the activity automatically even if he does not have an account in RageAnalytics.
![8](https://cloud.githubusercontent.com/assets/5657407/21312266/67db898a-c5eb-11e6-971a-b6570c13566f.png)