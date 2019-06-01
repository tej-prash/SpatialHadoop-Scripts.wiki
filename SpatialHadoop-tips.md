This document is compiled in order to provide insights and tips on how to perform error handling when dealing with Spatial Hadoop

# Configuration
1. HADOOP_HOME=/usr/local/hadoop
# General tips
1. When a job crashes, always check the logs in the path HADOOP_HOME/logs. Every component of Hadoop maintains its own logs
1. Run the jps command and ensure that all services are running. If not, go to the corresponding logs and check reason for failure
1. One of the most common problems is datanode failing to run. A possible solution for this is to ensure that the clusterId assigned by the namenode is the same as the cluster ID of the datanodes. 
1. Cluster ID of datanode is present in HADOOP_HOME/datanode/current/VERSION
1. Cluster ID of namenode is present in HADOOP_HOME/namenode/current/VERSION


# YARN Tuning
. All YARN parameters can be tuned in yarn-site.xml  and mapred-site.xml. 
. ALways ensure that the parameters are tuned according to the Hadoop version. The 3 node cluster setup currently has Hadoop 2.6.4 and parameters are set accordingly. There is a huge difference between parameter configuration for Hadoop 1.0 and Hadoop 2.0

![YARN parameters](https://github.com/tej-prash/SpatialHadoop-Scripts/blob/master/Pictures/YARN%20parameters.PNG)
* Some useful resources for YARN tuning
    . https://www.cloudera.com/documentation/enterprise/latest/topics/cdh_ig_yarn_tuning.html
    . http://crazyadmins.com/tune-hadoop-cluster-to-get-maximum-performance-part-2/
    . https://hortonworks.com/blog/how-to-plan-and-configure-yarn-in-hdp-2-0/

![other parameters](https://github.com/tej-prash/SpatialHadoop-Scripts/blob/master/Pictures/other%20parameters.PNG)
# Metrics collection
1. Some useful tools for collecting system metrics such as CPU util, DIsk IO and so on are iostat and glances

