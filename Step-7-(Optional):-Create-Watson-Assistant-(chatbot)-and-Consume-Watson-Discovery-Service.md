### Consume Watson Discovery Service: (optional) 

This is an optional step. In the next couple of screenshots, we will see how we can consume the IBM Watson Discovery API created in Step 7 in IBM Watson Assistant chatbot.

* From the main dashboard screen (the one which was launched at login), search for “assistant” and create Watson Assistant service as shown in the screenshot below.
![](https://user-images.githubusercontent.com/44070137/87862046-dd286980-c919-11ea-856f-bc0393790bf7.jpg)

* Now, launch the service to configure it.
![](https://user-images.githubusercontent.com/44070137/87862047-ddc10000-c919-11ea-8acd-bac5a955b120.jpg)
 
* The first step is to create the intent; here our intent is to get product information by calling Watson discovery service. Give any name to your intent and click “Create”
![](https://user-images.githubusercontent.com/44070137/87862048-ddc10000-c919-11ea-81c7-7a3907ef46c9.jpg)
 
* Next, add some example questions as shown below
![](https://user-images.githubusercontent.com/44070137/87862049-de599680-c919-11ea-8ad7-689092110354.jpg)
 
* Next step is to configure the webhook, here we will enter the API URL which we received in the last step while creating the cloud function in Step 7.
![](https://user-images.githubusercontent.com/44070137/87862051-de599680-c919-11ea-96f9-37b9e404b1f4.png) 

* Configure the “dialog”
  1. add a new node as shown in the screenshot below:
![](https://user-images.githubusercontent.com/44070137/87862052-def22d00-c919-11ea-8020-9da966e5da9a.png)
  2. Enable “Webhooks”:
![](https://user-images.githubusercontent.com/44070137/87862053-def22d00-c919-11ea-8b97-445bb8909276.png)
  3. Specify response, exactly the same as shown below:
![](https://user-images.githubusercontent.com/44070137/87862054-def22d00-c919-11ea-9a1f-3ff8e73a1bba.jpg)
  4. Define input and output parameters exactly the same as shown in the screenshots below
![](https://user-images.githubusercontent.com/44070137/87862050-de599680-c919-11ea-80ae-2b25f953ee56.jpg)

* Let’s "try now", we will validate if the chatbot is calling discovery service.
Make sure your URL as “.json” extension in the end. 
We can see from the screen below when we asked to chat out a question related to product information; it returned the response from discovery service.
![](https://user-images.githubusercontent.com/44070137/87862055-df8ac380-c919-11ea-8c69-da58557a5ca1.jpg)
