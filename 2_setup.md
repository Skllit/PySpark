1. databricks
2. jupyter

Anaconda,jdk,apachespark, winutils 

copy the winutils and  paste in spark/bin installed location

environment setup

sparkhome- spark  bin path
hadoop home- spark bin path
javahome- jdk path

system variable
sparkhome- winutils path

anaconda promt-
conda create --name name
conda activate name

conda install -c conda-forge findspark
pip install jupyter notebook

jupyter notebook

import findspark
findspark.init()
findsoark.find()
import pyspark

---------------------------------------------------------------------------------------
Data brick --

login/create account

1. new --> cluster-->name-->create
2. new -->notebook-->name-->connect with the cluster
3. new -->create table-->add or create 