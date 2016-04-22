# Welcome to the Kibitz wiki!

This wiki will provide information on the architecture of the system.

# Kibitz Git Directory Contents:

### [src/kibitz](https://github.com/qqliu/kibitz/tree/master/src/kibitz): contains the Java source files for the Kibitz Server:

1. [DatahubDataModel](https://github.com/qqliu/kibitz/blob/master/src/kibitz/DatahubDataModel.java)--deals with all communications with Datahub
2. [EmbeddingJettyWithServlet](https://github.com/qqliu/kibitz/blob/master/src/kibitz/EmbeddingJettyWithServlet.java) -- runs the Kibitz server on kibitz.csail.mit.edu
3. [IndividualRecommender](https://github.com/qqliu/kibitz/blob/master/src/kibitz/IndividualRecommender.java) -- deals with making the recommendations, retrieving items (by calling the DatahubDataModel functions), user login for each individual recommender, other individual recommender functionalities
4. [KibitzServer](https://github.com/qqliu/kibitz/blob/master/src/kibitz/KibitzServer.java) -- interfaces with each individual frontend client, manages the list of all individual recommender instances (each instance operates in its own individual thread)
5. [Recommender, RecommenderService, Item](https://github.com/qqliu/kibitz/tree/master/src/kibitz) -- all Thrift generated files

### [examples](https://github.com/qqliu/kibitz/tree/master/examples): 

This contains a very simple implementation of a Kibitz client using only HTML and JavaScript. 