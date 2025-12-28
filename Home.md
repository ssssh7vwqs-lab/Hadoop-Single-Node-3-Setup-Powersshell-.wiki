* * * _**Hadoop-Single-Node-3-Setup-Powersshell- wiki!**_

* * * _**GET EC2 DETAILS**_
* * * _**GET PUBLIC IPV4 ADDRESS FROM RUNNING INSTANCE**_
* * * _**MAKE SURE IBOUND SETTINGS**_

* * * _**Hadoop Web UIs: 9870 (NameNode), 8088 (ResourceManager)**_

* * * _**connect to ec2**_
* * * _**ssh -i /path/to/key.pem ubuntu@<EC2_PUBLIC_IP>**_

* * * _**system updates**_
* * * _**sudo apt update && sudo apt upgrade -y**_
* * * _**sudo apt install -y openjdk-8-jdk ssh rsync wget nano**_

* * * _**check java**_

* * * _**java -version**_
* * * _**# Should output Java 1.8.x (compatible as per ubuntu version)**_

* * * _**create hadoop user**_
* * * _**sudo adduser hduser**_
* * * _**sudo usermod -aG sudo hduser**_
* * * _**su - hduser**_

* * * _**set up passwordless ssh**_
* * * _**ssh-keygen -t rsa -P ""       **_
* * * _**cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys**_
* * * _**chmod 600 ~/.ssh/authorized_keys**_
* * * _**ssh localhost       **_

* * * _**download hadoop**_

* * * _**A using wget**_
* * * _**wget https://downloads.apache.org/hadoop/common/hadoop-3.4.2/hadoop-3.4.2.tar.gz**_
* * * _**tar -xvzf hadoop-3.4.2.tar.gz**_
* * * _**mv hadoop-3.4.2 ~/hadoop**_

* * * _**# Download Hadoop 3.4.2**_
* * * _**wget https://downloads.apache.org/hadoop/common/hadoop-3.4.2/hadoop-3.4.2.tar.gz**_

* * * _**# Extract it**_
* * * _**tar -xvzf hadoop-3.4.2.tar.gz**_

* * * _**# Move to home directory**_
* * * _**mv hadoop-3.4.2 ~/hadoop**_

* * * _**B using Curl**_

* * * _**curl -O https://downloads.apache.org/hadoop/common/hadoop-3.4.2/hadoop-3.4.2.tar.gz**_
* * * _**tar -xvzf hadoop-3.4.2.tar.gz**_
* * * _**mv hadoop-3.4.2 ~/hadoop**_

* * * _**C using git/ hadoop source**_

* * * _**sudo apt install -y git maven**_
* * * _**git clone https://github.com/apache/hadoop.git**_
* * * _**cd hadoop**_
* * * _**git checkout branch-3.4**_
* * * _**mvn package -Pdist,native -DskipTests -Dtar**_
* * * _**# After build, the distribution tar will be in hadoop-dist/target/**_

* * * _**D using aria2c for faster parallel download**_

* * * _**sudo apt install -y aria2**_
* * * _**aria2c -x 16 -s 16 https://downloads.apache.org/hadoop/common/hadoop-3.4.2/hadoop-3.4.2.tar.gz**_
* * * _**tar -xvzf hadoop-3.4.2.tar.gz**_
* * * _**mv hadoop-3.4.2 ~/hadoop**_

* * * _**set enviournment variables**_

* * * _**~/.basrch**_

* * * _**export HADOOP_HOME=~/hadoop**_
* * * _**export HADOOP_INSTALL=$HADOOP_HOME**_
* * * _**export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin**_
* * * _**export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64**_

* * * _**source ~/.bashrc**_


* * * _**configure hadoop**_

* * * _**A core-site xml**_

* * * _**xml**_
* * * _**<configuration>**_
* * *   _**<property>**_
* * *     _**<name>fs.defaultFS</name>**_
* * *     _**<value>hdfs://localhost:9000</value>**_
* * *   _**</property>**_
* * * _**</configuration>**_

* * * _**B) hdfs-site.xml**_

* * * _**xml**_
* * * _**<configuration>**_
* * *   _**<property>**_
* * *     _**<name>dfs.replication</name>**_
* * *     _**<value>1</value>**_
* * *   _**</property>**_
* * *   _**<property>**_
* * *     _**<name>dfs.namenode.name.dir</name>**_
* * *     _**<value>file:///home/hduser/hadoopdata/hdfs/namenode</value>**_
* * *   _**</property>**_
* * *   _**<property>**_
* * *     _**<name>dfs.datanode.data.dir</name>**_
* * *     _**<value>file:///home/hduser/hadoopdata/hdfs/datanode</value>**_
* * *   _**</property>**_
* * * _**</configuration>**_

* * * _**C) mapred-site.xml**_

* * * _**cp mapred-site.xml.template mapred-site.xml**_
* * * _**nano mapred-site.xml**_

* * * _**add**_

* * * _**<configuration>**_
* * *   _**<property>**_
* * *     _**<name>mapreduce.framework.name</name>**_
* * *     _**<value>yarn</value>**_
* * *   _**</property>**_
* * * _**</configuration>**_

* * * _**D) yarn-site.xml**_

* * * _**xml**_
* * * _**<configuration>**_
* * *   _**<property>**_
* * *     _**<name>yarn.nodemanager.aux-services</name>**_
* * *     _**<value>mapreduce_shuffle</value>**_
* * *   _**</property>**_
* * * _**</configuration>**_

* * * _**format hdfs**_

* * * _**hdfs namenode -format**_

* * * _**start hadoop**_

* * * _**start-dfs.sh**_
* * * _**start-yarn.sh**_
* * * _**jps**_

* * * _**must see **_

* * * _**NameNode**_
* * * _**DataNode**_
* * * _**SecondaryNameNode**_
* * * _**ResourceManager**_
* * * _**NodeManager**_
* * * _**Jps**_

* * * _**test hadoop**_

* * * _**hdfs dfs -mkdir /user**_
* * * _**hdfs dfs -mkdir /user/hduser**_
* * * _**hdfs dfs -ls /**_

* * * _**access hadoop web-ui's**_

* * * _**hdfs dfs -mkdir /user**_
* * * _**hdfs dfs -mkdir /user/hduser**_
* * * _**hdfs dfs -ls /**_

* * * _**hdfs file system commands**_

* * * _**# Create directories in HDFS**_
* * * _**hdfs dfs -mkdir /user**_
* * * _**hdfs dfs -mkdir /user/hduser**_

* * * _**# List root directory**_
* * * _**hdfs dfs -ls /**_

* * * _**# Copy a local file to HDFS**_
* * * _**echo "Hello Hadoop" > hello.txt**_
* * * _**hdfs dfs -put hello.txt /user/hduser/**_

* * * _**# List files in HDFS**_
* * * _**hdfs dfs -ls /user/hduser**_

* * * _**# Read file from HDFS**_
* * * _**hdfs dfs -cat /user/hduser/hello.txt**_


* * *         

















* ***
* * 
* ***
