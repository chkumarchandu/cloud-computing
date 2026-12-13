# Hadoop Single Node Cluster and WordCount

Install Hadoop in pseudo-distributed mode on Ubuntu and run the WordCount MapReduce program.

**Requirements:** Ubuntu, Java 8 or 11, Hadoop 3.x (commands below use 3.3.6; change the version if yours differs).

## Procedure

### Step 1: Install Java and SSH

```bash
sudo apt update
sudo apt install openjdk-11-jdk ssh pdsh -y
java -version
```

Hadoop 3.x works with Java 8 or 11. Newer Java versions can cause errors.

### Step 2: Set up passwordless SSH

```bash
ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
ssh localhost        # should log in without a password
exit
```

### Step 3: Download and extract Hadoop

```bash
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.3.6/hadoop-3.3.6.tar.gz
tar -xzf hadoop-3.3.6.tar.gz
sudo mv hadoop-3.3.6 /usr/local/hadoop
```

### Step 4: Set environment variables

Open `nano ~/.bashrc` and add these lines at the end:

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

Then apply and verify:

```bash
source ~/.bashrc
hadoop version
```

### Step 5: Tell Hadoop where Java is

Edit `$HADOOP_HOME/etc/hadoop/hadoop-env.sh` and set:

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
```

### Step 6: Configure the four XML files

All files are in `$HADOOP_HOME/etc/hadoop/`. Put the properties inside the `<configuration>` tags.

**`core-site.xml`** (default file system address)

```xml
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```

**`hdfs-site.xml`** (replication of 1, since there is a single node)

```xml
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
</configuration>
```

**`mapred-site.xml`** (run MapReduce on YARN)

```xml
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
  <property>
    <name>mapreduce.application.classpath</name>
    <value>$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/*:$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/lib/*</value>
  </property>
</configuration>
```

**`yarn-site.xml`** (enable the shuffle service)

```xml
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
</configuration>
```

### Step 7: Format the NameNode (only once)

```bash
hdfs namenode -format
```

This initialises HDFS. Run it only the first time, because running it again wipes HDFS data.

### Step 8: Start Hadoop

```bash
start-dfs.sh
start-yarn.sh
jps
```

`jps` should list: `NameNode`, `DataNode`, `SecondaryNameNode`, `ResourceManager`, `NodeManager`.

Web UIs:

- NameNode: http://localhost:9870
- YARN ResourceManager: http://localhost:8088

### Step 9: Run WordCount

```bash
# 1. Create an input file
echo "hello world hello hadoop big data hadoop hello" > input.txt

# 2. Create HDFS directories and upload the file
hdfs dfs -mkdir -p /user/$USER/input
hdfs dfs -put input.txt /user/$USER/input

# 3. Run the built-in WordCount example
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.6.jar \
  wordcount /user/$USER/input /user/$USER/output

# 4. View the result
hdfs dfs -ls /user/$USER/output
hdfs dfs -cat /user/$USER/output/part-r-00000
```

Expected output:

```
big     1
data    1
hadoop  2
hello   3
world   1
```

The output directory must not already exist. To rerun, delete it first:

```bash
hdfs dfs -rm -r /user/$USER/output
```

### Step 10: Stop Hadoop

```bash
stop-yarn.sh
stop-dfs.sh
```

## How WordCount Works

For the input `hello world` / `hello hadoop`:

1. **Map:** each word becomes a pair: `(hello,1) (world,1) (hello,1) (hadoop,1)`
2. **Shuffle and sort:** equal words are grouped: `hadoop -> [1]`, `hello -> [1,1]`, `world -> [1]`
3. **Reduce:** the values are summed: `hadoop 1`, `hello 2`, `world 1`

## Common Errors

| Error | Fix |
|---|---|
| `JAVA_HOME is not set` | Set it in `hadoop-env.sh` and `~/.bashrc` |
| `Permission denied (publickey)` on start | Passwordless SSH to localhost is not working, redo Step 2 |
| NameNode or DataNode missing in `jps` | NameNode was re-formatted after data existed (cluster ID mismatch), or an XML file has a typo |
| `Output directory already exists` | Delete the output folder or use a new name |
| `Connection refused` on port 9000 | NameNode is not running, check logs in `$HADOOP_HOME/logs/` |
| Java version errors | Use Java 8 or 11 |

## Viva Questions

1. **What is Hadoop?** An open-source framework for storing and processing big data across clusters using HDFS and MapReduce.
2. **What is HDFS?** A distributed file system that splits files into blocks and stores them across machines.
3. **NameNode vs DataNode?** The NameNode keeps metadata (which file is in which blocks). DataNodes store the actual blocks.
4. **Default block size?** 128 MB.
5. **What is replication?** Keeping copies of each block on different nodes for fault tolerance. Default is 3, and 1 on a single node.
6. **Explain MapReduce.** Map turns data into key-value pairs, shuffle and sort groups equal keys, and reduce combines each group's values.
7. **What does YARN do?** Manages cluster resources and schedules jobs.
8. **Modes of Hadoop?** Standalone, pseudo-distributed, and fully distributed.
9. **Why format the NameNode?** To initialise the HDFS file system metadata.
10. **What does `jps` show?** The running Java processes, so you can see which Hadoop daemons are up.
11. **What is the Secondary NameNode?** It periodically merges the edit log with the file-system image. It is not a backup.
12. **NameNode web UI port?** 9870 in Hadoop 3.x (50070 in 2.x).
13. **What does `part-r-00000` mean?** `r` means the output came from a reducer, and `00000` is the reducer number.
