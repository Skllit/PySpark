SPARK - general purpose In Memory Computation Engine

before 
data clean- pig
query- Hive
Ml - Mahout

Now
All in spark


hadoop provides - hdfs,res manager,mapreduce
spark - mapreduce

Spark does all computation in INMemory
so faster

Architecture

Distrubuted processing
works on cluster concept
parallel processing

1 master node - assignes the work
multiple worker nodes - does the work

spark context- entrypoint of the spark app


RDD - Resilient Distrubuted Dataset
resilient- fault tolerence
distributed- input is distributed
dataset- data we provide


2 operations
1. Transformation- map,flatmap
2. Action - max count collect

the transformation does not cause any expenses on ram
till the action when action is happening the transformation gets executed


Lazy Evauation
when we use transformation is executed it creates a DAG graph and when the action is executed the graph gets executed and then the action



DAG- directed Acyclic graph


