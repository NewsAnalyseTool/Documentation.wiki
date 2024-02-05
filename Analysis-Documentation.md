This is the documentation of the analysis component. You can find the corresponding repository [here](https://github.com/SearchTrendAnalyseTool/Analysis).

# Overview
In the beginning it was not very clear what the purpose of the analysis component was besides the obvious one stated in the name. It is highly dependant on the system and idea of the project as a whole. The initial idea for the project was the analysis of Google search data, it's aggregation and presentation.

While developing an idea we decided to analyze different news sources of their sentiment. With this decision we set a clear goal for the analysis component. On a high level it should get a text as input, feed it through a pretrained sentiment analyzer and spit out the resulting text with a sentiment label varying between: positive, negative and neutral. Additionally it should give scores to the different labels in the form of a percantage describing to what degree one of the labels. This gives us the opportunity to analyze the labels further. 

# Architecture
![swappy-20240205_144228](https://github.com/SearchTrendAnalyseTool/Documentation/assets/74624512/4debfbac-c86f-45f4-b37a-8354fcd389be)

In general there is a reading stream reading from a certain collection of the mongoDB. We had 3 sources which were [Tagesschau](https://www.tagesschau.de), [Reddit](https://www.reddit.com/) and [BBC](https://www.bbc.com/). If you want to learn more about the data gathering please refer to the Crawlers in this documentation. Furtheron we will just assume that there is data which is being inserted into the collection every now and then. 

The mongoDB is not a single instance but rather a replica set of 3 instances which is required by Spark Streaming for maintaining the connection. 

## Class Diagramm

# Getting Started
In order to run the project you need:
- JVM **11** 
- sbt 1.9.6
- Apache Spark 3.2.3 with Hadoop 3.2
- [Spark NLP](https://sparknlp.org/) models inserted into the `/model` folder.


### Help
- The specific Apache Spark version can be downloaded and installed from maven central.

## Configuration
The connection to the mongoDB database can be defined in the `src/main/ressources` file. Therefor i have used the following scheme: 
```hocon
mongodb {
  host = "HOST"
  port = "PORT"
  database = "DATABASE"
  readTagesschau = "READ-COLLECTION"
  writeTagesschau = "WRITE-COLLECTION"
  username = "USERNAME"
  password = "PASSWORD"
  readReddit = "READ-COLLECTION"
  writeReddit = "WRITE-COLLECTION"
}
```
This schema isn't final and can be tailored to your needs. The saved variables can be read out just like in the `ConfigLoader.scala` file. 
```scala
import com.typesafe.config.ConfigFactory

object ConfigLoader {
  val config = ConfigFactory.load()

  val mongoConfig = config.getConfig("mongodb")
  val host = mongoConfig.getString("host")
  val port = mongoConfig.getInt("port")
  val database = mongoConfig.getString("database")
  val username = mongoConfig.getString("username")
  val password = mongoConfig.getString("password")
  val readTagesschau = mongoConfig.getString("readTagesschau")
  val writeTagesschau = mongoConfig.getString("writeTagesschau")
  val readReddit = mongoConfig.getString("readReddit")
  val writeReddit = mongoConfig.getString("writeReddit")
  val readBbc = mongoConfig.getString("readBbc")
  val writeBbc = mongoConfig.getString("writeBbc")
}
```
It seemed like a good solution for seperating a configuration which shouldn't be visible on GitHub from the code using it. Furthermore it had just to be added once when running the component on the HTW virtual machine.

## Local Development
The connection to the actual mongoDB server was established quite late in the project and up until then I used a locally running mongoDB replica set runnning with docker compose. 

## Dependencies
The execution of the programm depends on a MongoDB which has to be initialized before that. At the moment the component is written in such a way that it expects data continously. It probably won't work if you just connect it to an already populated database.

# Details
During development we came across the problem of tracking which data was already analyzed and which has not been analyzed yet. First ideas brought us to some tracking in a variable or checking at runtime but we knew that these were "hacky" solutions which were not quite elegant. This lead us to [Apache Spark Streaming](https://spark.apache.org/docs/latest/streaming-programming-guide.html) which is a part of Apache Core taking care of streaming data which can be aggregated and analyzed in a batch or in streaming mode. We didn't use Apache Spark Streaming directly but used it's implementation provided by the [MongoDB Spark Connector](https://www.mongodb.com/docs/spark-connector/current/). This allowed us to read in the data derectly into a DataFrame. 

# Running the Analysis
The whole thing can be ran as an sbt project with 
`sbt -J-Xmx10G run`


or you can build it with 
`sbt assembly`
and run the jar the followin way afterwards:


`spark-submit --class <PACKAGENAME.CLASSNAME> --master local --driver-memory 3G --name <NAME> --packages org.mongodb.spark:mongo-spark-connector_2.12.:10.2.1 ./target/scala-2.12/*assembly*.jar`


You have to adjust the name of the package and class, `--master local` means that it will run the spark cluster locally. The mongodb spark connector has to be defined additionaly because it isn't packaged with `sbt assembly`.