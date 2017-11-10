[Apache Flume](https://flume.apache.org/) is used widely to move large amounts of log data reliably and efficiently. One of the commonly used destination to store the logs is HDFS (Hadoop Distributed File System) but it comes with the pain of "Do It Yourself". So here I will explore the option of sending all the logs to ADLS (*Azure Data Lake Store*). According to Microsoft, Azure Data Lake store is HDFS for the cloud. So setting up ADLS sink in Flume will give you huge benefit of low maintenance and high reliability at a better scale. 

ADLS is HDFS compatible file system and we will it's advantage in Flume. Flume comes with HDFS sink which is highly configurable. And we will be able to use all those configurations for pushing logs in ADLS as well with few extra properties. Let's see how.

We will start by setting up normal HDFS sink in Flume and then modify few things to get it working for ADLS. And to keep things simple we will use Memory channel and Sequence Generator as source.

### Setting up HDFS
First step is to setup the flume conf properties file. In Flume_HOME under /conf directory there is a template file provided already which goes by the name flume-conf.properties.template. I have modified that a bit to make it work with hdfs. Here is a sample file which works with hdfs [flume-conf-hdfs.properties](https://github.com/milanchandna/blog/blob/master/assets/flume-adls/flume-conf-hdfs.properties)
Notable changes are at the *lines 26, 35, 49*. 
1. line26 `agent.sinks = hadoop` we have mentioned the sink name we have to setup.
2. line35 `agent.sinks.hadoop.type = hdfs` we have mentioned the type of sink we want to use. For us it's *hdfs*
3. line49 `adlagent.sinks.hadoop.hdfs.path = hdfs://localhost:8020/logs/` we have mentioned the path of hdfs where logs have to be stored.
4. line50-53 has some of the commonly used hdfs properties.

This configuration file is good enough for us to setup HDFS sink in Flume assuming we have right jars in the classpath. We will see which jars are to be included later on. A point to note here is that setting up Hadoop on the server is not mandatory to setup ADLS but just the inclusion of right jars is sufficient.

### Setting up ADLS
The only change required in this configuration file for ADLS to work is at line49. Here is the modified configuration file(https://github.com/milanchandna/blog/blob/master/assets/flume-adls/flume-conf-adls.properties) which works with ADLS sink.

To setup ADLS we haven't changed the sink type which is still *hdfs*. This is where the ADLS and HDFS compatibility part comes in. And the benefit we get is that other hdfs related configurations are valid for adls as well.

The part we changed is
* line49 `agent.sinks.hadoop.hdfs.path = adl://accountname.azuredatalakestore.net/logs/` which is now pointing to adl path rather than hdfs path.

Here the *accountname* is the name of your adls account that you have to setup in adls. If you haven't done already then please do so [here](https://docs.microsoft.com/en-us/azure/data-lake-store/data-lake-store-get-started-portal). 
Once you have setup the account you also need to get 3 things namely *application id*, *authentication key* and *OAuth 2.0 token endpoint*. We will need these for Flume to connect to your account safely. [Here](https://docs.microsoft.com/en-us/azure/data-lake-store/data-lake-store-service-to-service-authenticate-using-active-directory) is how to get them.