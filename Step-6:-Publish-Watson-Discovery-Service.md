Publish Watson Discovery Service: In the next few steps we will see now we can deploy/publish the Watson discovery service as an API.
Keep a note of the important api parameters by clicking on to th “api” button:
 
As shown below from the main dashboard screen, we will get the auto-generated service url
 

Next, we will create a cloud function; follow the following steps to create –
Search for function as shown below:
 
To create a function, we must define an action as shown below and then click “create”
 


Now we will define the parameters for the action, add the following 4 parameters and enter the parameter values the same as what we captured previously (by clicking “API” button”). Click “Save”.
 
Go to the Code tab and copy the code from code.js file. Click “Invoke” to test your cloud function. 
 









The last step is to enable cloud function as web action i.e. expose it as API. Keep a note of this HTTP URL, this will be used by an application which will call this service.
 
