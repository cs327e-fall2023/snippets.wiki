Follow these steps to create and set up your GCP project for this class. 

### Create project

1. Go to the [GCP Console](https://console.cloud.google.com) and log in using your gmail account (not your utexas account). If you do not have a gmail account, please create one now before proceeding.

2. Once logged in, you will see the following: Click on **Try for Free**. (GCP gives you $300 initially as a free trial, which is for your personal use. 

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/Google%20Try%20for%20Free.PNG)

3. Please enter all the information in the form. (Note: Though credit/debit/bank account information is being asked for, you will only be charged if you exceed the $300 credit. We will be creating a billing alert to avoid this issue.)

4. Once you have signed up for the free trial, a GCP project will be created by the name of **My First Project**. The name of this project needs to be changed to your chosen group name (group name == repo name == GCP project). 

5. To rename the GCP project, change the context of your console to **My First Project**. This can be done by clicking on the dropdown menu on the top navigation bar right next to the Google Cloud Platform heading.

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/First%20Project%20Heading.PNG)

6. Once the context has been changed, click on the three dots on the top right on the navigation bar and click on **Project Settings** in the dropdown.

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/three%20dots.PNG)

7. Under **Settings**, you will be able to change the Project name. Change the Project Name to your team name. Once you have changed the Project Name, click **Save**.

### Grant permissions on your project
8. Click on the navigation menu on the top-left corner, select **IAM & admin**, and navigate to the **IAM** menu.

9. Click on **Add** to add the instructor account as a co-owner of your GCP Project. This will give the instructors access to your GCP Project for grading and debugging purposes.

10. Enter **cs327e.spring2022@gmail.com** in the **New Members** input box. Under **Role**, select **Project** and assign the **Owner** role to this email account.

11. Repeat steps 9 and 10 with your partner's gmail account to grant them ownership access to your joint GCP project. 

### Create billing alert

12. Click on the navigation menu on the top-left corner, select **Billing**. 

13. From the Billing overview page, click on the Budgets & alerts link on the left-hand side of the page. 

14. Click on the Create Budget button and fill out the form as follows:
    * Budget name: Free trial budget
    * Time range: monthly
    * Projects: select your project
    * Services: all services
    * Uncheck Discounts
    * Uncheck Promotions and others
    * Budget type: specified amount
    * Target amount: $300
    * Keep the default alert threshold rules of 50%, 90%, and 100%. 
    * Make sure that Email alerts to billing admins and users is checked
    * Click the Finish button
