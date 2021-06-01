These steps are very general, you do not actual need any code to setup a github application. What is needed is the url's where the application will be hosted.

1. First step, click on your profile, and choose settings, then click Developer Settings.

<p align="center">
<img height="500" alt="image1" src="./ScreenShot2021-05-28at9.32.17PM.png">
<img height="500" alt="image3" src="./ScreenShot2021-05-28at9.32.56PM.png">
</p>

2. Three different options should then be available to you, you want to be sure the GitHub Application option is selected. Go ahead and select the create New GitHub App button at the top right side of the screen.

<p align="center">
<img height="500" alt="image5" src="./ScreenShot2021-05-28at9.33.20PM.png">
</p>

3. You will need to provide your password at this point.

<p align="center">
<img height="400" alt="image6" src="./ScreenShot2021-05-28at9.33.36PM.png">
</p>

4. At this point you will be provided with a form. I will call this the **Application Creation Page**, there are a few items that are required in order to register the application with GitHub.

<p align="center">
<img height="500" alt="image7" src="./ScreenShot2021-05-28at9.36.30PM.png">
</p>

The required items are:

* GitHub App name - it is what it says the name you want to call your application
* Homepage URL - a link to the GitHub repository or the homepage of the application
* Webhook URL - a way to communicate between GitHub and a server you are hosting

5. We can get an appropriate webhook url fromm [smee.io](https://smee.io/). I won't get into the details on how to receive payloads from GitHub using a server it is enough to simply have the url and copy it into the Webhook URL field on the **Applications Settings Page**. 

<p align="center">  
<img height="500" alt="image8" src="./ScreenShot2021-05-28at9.36.51PM.png">
</p>

Click Start a New Channel button.

6. A screen will appear giving you some advice on how to get a server running, but all you need is the url.

<p align="center">  
<img width="300" alt="image9" src="./ScreenShot2021-05-28at9.37.01PM.png">
</p>

7. The next step on the **Application Creation Page** is to define the permission that your app needs in order to execute. For instance, if my app only interacts with the settings I may only need to ensure the application has permission to make changes there. 

<p align="center">  
<img width="500" alt="image10" src="./ScreenShot2021-05-28at9.38.50PM.png">
</p>

8. There are a few more options, but that covers the essentials. On the bottom of the **Application Creation Page** you can click the Create App button.

<p align="center">  
<img width="600" alt="image12" src="./ScreenShot2021-05-28at9.40.02PM.png">
</p>

9. A new page will appear the **Application Settings Page**. At this point your app has been registered with GitHub and it will be assigned a unique id the **App Id** which will show up near the top of the **Application Settings Page**. This number is needed by Py-CGAD when actually building a python app so you should take note of it. Probably the best thing about GitHub applications is their secure authentication. At this point your app has no way of authenticating itself. You will notice in the image below immediately after creating the app there will be a banner at the top of the page indicating that there are no secret keys associated with your app. 

<p align="center">  
<img alt="image13" src="./ScreenShot2021-05-28at9.40.29PM.png">
</p>

10. Nearer the bottom of the **Application Settings Page** there is an option to create a private key. 

<p align="center">  
<img width="400" alt="image14" src="./ScreenShot2021-05-28at9.41.15PM.png">
</p>

Click the Generate Private Key and save the pem file downloaded by your browser. The pem file is essential for authenticating with GitHub through RESTful API calls. 

<p align="center">  
<img width="600" alt="image14" src="./ScreenShot2021-05-28at9.41.26PM.png">
</p>

11. All that remains is to install the application on the repositories that you want to use it with. 

   ![image16](./ScreenShot2021-05-29at10.23.51AM.png)
   ![image17](./ScreenShot2021-05-29at10.24.29AM.png)
