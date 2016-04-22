# Welcome to the Kibitz wiki!

This wiki will provide information on the architecture of the system.

# Kibitz Git Directory Contents:

### [src/kibitz](https://github.com/qqliu/kibitz/tree/master/src/kibitz): contains the Java source files for the Kibitz Server:

1. [DatahubDataModel](https://github.com/qqliu/kibitz/blob/master/src/kibitz/DatahubDataModel.java)--deals with all communications with Datahub
2. [EmbeddingJettyWithServlet](https://github.com/qqliu/kibitz/blob/master/src/kibitz/EmbeddingJettyWithServlet.java) -- runs the Kibitz server on kibitz.csail.mit.edu
3. [IndividualRecommender](https://github.com/qqliu/kibitz/blob/master/src/kibitz/IndividualRecommender.java) -- deals with making the recommendations, retrieving items (by calling the DatahubDataModel functions), user login for each individual recommender, other individual recommender functionalities
4. [KibitzServer](https://github.com/qqliu/kibitz/blob/master/src/kibitz/KibitzServer.java) -- interfaces with each individual frontend client, manages the list of all individual recommender instances (each instance operates in its own individual thread)
5. [Recommender, RecommenderService, Item](https://github.com/qqliu/kibitz/tree/master/src/kibitz) -- all Thrift generated files

All other files in the src directory are Datahub files.

### [examples](https://github.com/qqliu/kibitz/tree/master/examples): 

This contains a very simple implementation of a Kibitz client using only HTML and JavaScript. 

### [home](https://github.com/qqliu/kibitz/tree/master/home):

This directory contains the set of files that are necessary to run the Kibitz Homepage. 

2 important subdirectories: 

1. [account](https://github.com/qqliu/kibitz/tree/master/home/account) -- all files corresponding to the account page after the user logs in
2. [base](https://github.com/qqliu/kibitz/tree/master/home/base) -- this is the "base" template for each individual recommender that is created

Everything else are CSS/JavaScript files to stylize and create the functionalities on the homepage.

### [lib](https://github.com/qqliu/kibitz/tree/master/lib):

Contains the .jar files necessary to run Kibitz as a standalone Java application

### [target](https://github.com/qqliu/kibitz/tree/master/target):

Compiled Kibitz Server files

### [widget](https://github.com/qqliu/kibitz/tree/master/widget):

Attempt at creating a standalone recommendation widget for plugging into any interface

### [kibitz.thrift](https://github.com/qqliu/kibitz/blob/master/kibitz.thrift)

This is the Thrift file that is used to generate the [Recommender, RecommenderService, Item](https://github.com/qqliu/kibitz/tree/master/src/kibitz) files found in the src/kibitz directory. To read up on Thrift, see [Apache Thrift](https://thrift.apache.org/).

### [kibitz](https://github.com/qqliu/kibitz/tree/master/kibitz):

Contains probably outdated Thrift generated client files.