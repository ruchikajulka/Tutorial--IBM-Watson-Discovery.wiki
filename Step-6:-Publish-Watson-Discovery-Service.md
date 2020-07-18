### Step 6: Publish Watson Discovery Service

### In the next few steps, we will see how we can deploy/publish the Watson discovery service as an API.

* Keep a note of the important api parameters by clicking on to th “api” button
![](https://user-images.githubusercontent.com/44070137/87861878-a00fa780-c918-11ea-9fdc-38524bd1073c.jpg)
 

* As shown below from the main dashboard screen, we will get the auto-generated service URL
![](https://user-images.githubusercontent.com/44070137/87861879-a00fa780-c918-11ea-96ad-079db2e89785.jpg)
 

### Next, we will create a cloud function by following the below steps –

* Search for function as shown below:
![](https://user-images.githubusercontent.com/44070137/87861880-a0a83e00-c918-11ea-8878-2404a9c62768.jpg)
 
* To create a function, we must define an action as shown below and then click “create”
![](https://user-images.githubusercontent.com/44070137/87861882-a0a83e00-c918-11ea-82e2-cf9aea4833a0.jpg)

* Now we will define the parameters for the action, add the following 4 parameters and enter the parameter values the same as what we captured previously (by clicking “API” button”). Click “Save”.
![](https://user-images.githubusercontent.com/44070137/87861883-a0a83e00-c918-11ea-8838-f07b1a9a02c7.jpg)
 
* Next, Go to the Code tab and copy the code from code.js file, you can find the code.js file under the code folder. Click “Invoke” to test your cloud function. 
![](https://user-images.githubusercontent.com/44070137/87861884-a140d480-c918-11ea-9d21-5555f57290ad.jpg)
 
* The last step is to enable cloud function as web action i.e. expose it as API. Keep a note of this HTTP URL, this will be used by an application which will call this service.
![](https://user-images.githubusercontent.com/44070137/87861885-a140d480-c918-11ea-8eae-453e0a3f460e.jpg)
 
