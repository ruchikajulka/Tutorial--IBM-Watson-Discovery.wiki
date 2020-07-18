### Step 4: Data Annotation & Model Training

* Now we will configure the data, click “Configure data” as shown below:
![](https://user-images.githubusercontent.com/44070137/87861729-0dbad400-c917-11ea-8780-ecc8942d1173.jpg)
 
* In this step, we will manually annotate the data for model to return better results. Following the below approach:
1.	Label the data you care for as title, text or subtitle, table
2.	Label the data you don’t care for, i.e you don’t want to include in searches as footer, header, and table of content
3.	Click submit on each page you label.
4.	After a few pages, the model will learn the labels and you will not be required to hand label every single page of the document. However, you will still have to verify and click the submit button on each page.
5.	After you complete scanning through your document, you will notice a green checkmark on each page of your document

Click the label from the right pane and then select the text you want to label it-
![](https://user-images.githubusercontent.com/44070137/87861730-0e536a80-c917-11ea-839e-da4e91061787.jpg)
 

* After annotation is complete, click the “Apply changes to collection” button and reload the data so that the trained model can be applied to our data.
![](https://user-images.githubusercontent.com/44070137/87861731-0e536a80-c917-11ea-974c-a5700ec58eda.jpg)
![](https://user-images.githubusercontent.com/44070137/87861732-0e536a80-c917-11ea-8270-4df0b9a40d8e.jpg)
 
* Now go back to the configuration data page and click manage fields tab and tell the model what fields are indexed i.e. should be considered while searching. In our case, we are only interested in text and title. We will also split the document by title.
![](https://user-images.githubusercontent.com/44070137/87861733-0eec0100-c917-11ea-9cb0-590a21a469d3.jpg)
 
Again, click the “Apply changes to collection” button and reload the data to apply the new model.
![](https://user-images.githubusercontent.com/44070137/87861734-0eec0100-c917-11ea-9d09-a88159a6c7cf.jpg)

* You will now notice that instead of 1 document, there are quite a few documents created, this is because in the previous step we split the document by title. This will improve our search queries.
![](https://user-images.githubusercontent.com/44070137/87861735-0eec0100-c917-11ea-89e0-594568b31bf2.jpg)
 

