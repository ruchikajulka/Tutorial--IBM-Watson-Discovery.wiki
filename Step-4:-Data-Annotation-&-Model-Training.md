Data Annotation & Model Training: Now we will configure the data, click “Configure data” as shown below:
 
In this step we will manually annotate the data for model to return better results. Follow the following approach:
1.	Label the data you care for as title, text or subtitle, table
2.	Label the data you don’t care for, i.e you don’t want to include in searches as footer, header and table of content
3.	Click submit on each page you label.
4.	After few pages the model will learn the labels and you will not be required to hand label every single page of the document. However, you will still have to verify and click the submit button on each page.
5.	After you complete scanning through your document, you will notice green check mark on each page of your document


 

After annotation is complete, click “Apply changes to collection” button and reload the data so that new model can be applied on our data.
 
 

Now go back to the configuration data page and click manage fields tab and tell the model what fields are indexed i.e. should be considered while searching. In our case we are only interested in text and title. We will also split the document by title.

 
Again, click “Apply changes to collection” button and reload the data to apply the new model.

 

You will now notice that instead of 1 document, there are quite a few documents created, this is because in the previous step we split the document by title. This will improve our search queries.
 

