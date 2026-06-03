1. Data frame- 2d mutable datastructure (rows and column)

add csv/json file to path inn table

df=spark.read.csv('/path')
df=spark.read.csv('path', header=True)
df=spark.read.csv('path',header=True,inferSchema=True)
df=spark.read.format("csv/json").options(header=True,inferSchema=True).load('path')
df=spark.read.json("path",multiline=True) --multiline for multiline json data
df.printScheme()
df.show()

---------------------------------------------------------------------------------------
2. Select - select specific column,multiple column,by index and nested

df=spark.read.csv("path",header,inferscheme)
df.select("col name","col name").show()
df.select(df.colname,df,colname).show()
df.select(df.columns[1:5]).show() -- index version

---------------------------------------------------------------------------------------

3. WithColumn(),withColumnRenamed()- transformation function,change value,convert datatype,create column,update column and so on...

df=spark.read.csv(path,header,inferSchema)
df.withColumn("newcol",df.colname*10)  --new column

from pyspark.sql.functions import lit
df.withColumn("newcol",lit("value")) --- fills the new column with value in everyrow

from pyspark.sql.function import col
df.withColumn("colname",col("salary").cast("Integer")).show --update scheme

df. withColumnRenamed("colname","newcolname").show()

---------------------------------------------------------------------------------------

4. filter - create new df by filtering based on conditions can use sql

df.filter(df.colname =='condition').show()
df.filter(df.colname !='condition').show()
df.filter(df.colname =='condition')&(df.colname=='condition').show()
df.filter(df.colname =='condition')|(df.colname=='condition').show()
df.filter(df.colname.startswith("M")).show()
df.filter(df.colname.endswith("l")).show()
df.filter(df.colname.like("%Ml%")).show()


---------------------------------------------------------------------------------------

5. Distinct & Drop Duplicate - remove duplicate,drop rows ,distinct-all columns,dropdup-one or more

df1=df.distinct()

df.dropDuplicate(['colname','colname'])
df.show()

---------------------------------------------------------------------------------------

6. Sort and Orderby - sorting

df.sort("colname").show()
df.orderBy("colname").show()
df.sor("cn","cn").show()
df.sort(df.cn.desc()).show
df.sort(df.cn.asc()).show

---------------------------------------------------------------------------------------
7. groupBy - can apply aggregate on group agg-count,mean,max,min,avg,sum




---------------------------------------------------------------------------------------
