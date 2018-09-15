spark<Dataframe 直接写入hive表>
2017年09月15日 14:35:47 Gpwner 阅读数：2927 标签： spark  更多
个人分类： spark
版权声明：本文为博主原创文章，未经博主允许不得转载。	https://blog.csdn.net/Gpwner/article/details/77991362
import org.apache.spark.rdd.RDD
import org.apache.spark.sql.hive.HiveContext
import org.apache.spark.sql.{DataFrame, SQLContext, SaveMode}
import org.apache.spark.{SparkConf, SparkContext}

object Main {
  def main(args: Array[String]): Unit = {
    val conf = new SparkConf().setAppName("datacopy")
    /*.setMaster("local")*/
    val sc = new SparkContext(conf)
    val sqlContext = new HiveContext(sc)

    val url = "jdbc:mysql://192.168.20.29:3306/vboxDB?useUnicode=true&characterEncoding=utf-8&useSSL=false"
    val reader = sqlContext.read.format("jdbc")
    var options = Map[String, String]()
    options += ("url" -> url)
    options += ("driver" -> "com.mysql.jdbc.Driver")
    options += ("user" -> "root")
    options += ("password" -> "new.1234")
    options += ("dbtable" -> "play_name")
    reader.options(options)
    var originalDF: DataFrame = reader.load()
    originalDF.show()
    //写入hive
    originalDF.write.mode(SaveMode.Overwrite).saveAsTable("vboxdb.play_name")

  }

}