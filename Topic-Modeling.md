This is the documentation of the topic modeling component. You can find the corresponding repository [here](https://github.com/NewsAnalyseTool/topicmodel_wordcloud_analysis).

# Topic Modelling

## Description
A module of the HTW Search Trend Analysis Project. It performs topic modelling on a provided Dataset.
The text Data of a specific format is read from the MongoDB and then the component creates a new Document for the results. 
The Results take the form of Word Vectors that together describe the Topic mathematically. The Component can easily be reconfigured to instead produce a graphic representation as word-clouds.  

The topic modeling component was developed at the end of the project and unfortunately could not be integrated into the whole project due to lack of time. That's why the topics are not visualized in the frontend. However, you can still run it and look at the word clouds yourself.

This component uses Top2Vec for more information on that refer to this: https://github.com/ddangelov/Top2Vec

## Getting Started
  Requirements
    Python 3.10.11
    for the installed packages, check the requirements.txt  
  The Formatting of the DB source Collection can be seen in the public_information folder. 


## Adding a config.ini file
In order to get data from MongoDB you have to configure a connection. 
This should be done in a file called application.conf under {project root}/config.ini and should look like this:  
[Database]  
host = hostname  
port = 27017  
username = smth  
password = smthelse  
database_name = DUMMY  
src_collection_name = DUMMY_SRC  

## Adding an embedding_model
You should download your preferred embedding_model and put it in {project root}/private_dir. 
A usable one can be found here:  
https://www.kaggle.com/models/google/universal-sentence-encoder/frameworks/tensorFlow2/variations/multilingual  
If you do not have one, top2vec will download a standard usable one to your temp folder, 
this might lead to issues after around 7 days starting with the first launch. 
To bug fix you should download one as instructed or delete the folder that shown in the Error.

