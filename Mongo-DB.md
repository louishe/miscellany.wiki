    createCollection()：创建集合
    db.COLLECTION.drop()：删除集合
    db.COLLECTION_NAME.insert(document)：插入文档
    db.COLLECTION_NAME.update(SELECTION_CRITERIA,UPDATED_DATA)：更新文档
    db.COLLECTION_NAME.save({_id:ObjectId(),NEW_DATA})：替换已存在的文档
    db.COLLECTION_NAME.remove(DELECTION_CRITERIA)：删除文档

# 1. Document之间的关系.
    1)嵌套
    2)引用

    两个documents, user and address:
    {
      "name": "Tom Hanks",
      "contact": "987654321",
      "dob": "01-01-1991"
     }#user文档

    {
      "building": "22 A, Indiana Apt",
      "pincode": 123456,
      "city": "chengdu",
      "state": "sichuan"
    }#address文档

    嵌套--user嵌套address:
    {
      "name": "Tom Hanks",
      "contact": "987654321",
      "dob": "01-01-1991",
      "address":
      [{
        "building": "22 A, Indiana Apt",
        "pincode": 123456,
        "city": "chengdu",
        "state": "sichuan"
       },
       {
         "building": "170 A, Acropolis Apt",
         "pincode": 456789,
         "city": "beijing",
         "state": "beijing"
       }]
    }#这就是嵌入式的关系

    引用--user引用address:
    {
      "contact": "987654321",
      "dob": "01-01-1991",
      "name": "Tom Benzamin",
      "address_ids": [
        ObjectId("52ffc4a5d85242602e000000")    #对应address文档的id字段
      ]
    }#这就是引用式关系

# 2. document update.
    db.COLLECTION_NAME.update(SELECTION_CRITERIA,UPDATED_DATA) --multi:true
    db.COLLECTION_NAME.save({_id:ObjectId(),NEW_DATE})
    db.COLLECTION_NAME.remove(DELETION_CRITERIA)
//update document user_id = 02 to set the e-mail field with group@qq.com

    db.shiyanlou.update({"user_id":"02","e-mail":"test@qq.com"},{$set:{"e-mail":"group@qq.com"}}); --update one document.
     db.shiyanlou.update({"user_id":"02","e-mail":"test@qq.com"},{$set:{"e-mail":"group@qq.com"}},{multi:true}) --update multi documents.
    db.shiyanlou.save({'_id':ObjectId('57185786eb523ac496c2ed6e'},{name:'louis',e-mail:'louis.he@missionsky.com',date:'2017'}); --update object id 57185786eb523ac496c2ed6e

###3. Type Operation

    双精度型-1
    字符串-2
    对象-3
    数组-4
    二进制数据-5
    对象ID-7
    布尔类型-8
    数据-9
    空-10
    正则表达式-11
    JS代码-13
    符号-14
    有作用域的JS代码-15
    32位整型数-16
    时间戳-17
    64位整型数-18
    Min key-255
    Max key-127

    db.shiyanlou.find({"name":{$type:2}})--find out all data that name is string
    排序：sort
    db.COLLECTION_NAME.find().sort({KEY:1|-1})
    索引：ensureIndex
    db.COLLECTION_NAME.ensureIndex({KEY:1|-1}) --1代表升序，-1代表降序
    --optional:
    ensureIndex()的可选参数：

    参数  	        类型	      描述
    background	        Boolean	    建立索引要不要阻塞其他数据库操作，默认为false
    unique	        Boolean	    建立的索引是否唯一，默认false
    name	        string	    索引的名称，若未指定，系统自动生成
    dropDups	        Boolean	    建立唯一索引时，是否删除重复记录，默认flase
    sparse	        Boolean	    对文档不存在的字段数据不启用索引，默认false
    expireAfterSeconds	integer	    设置集合的生存时间，单位为秒
    v	                index version	索引的版本号
    weights	        document	索引权重值，范围为1到99999
    default-language	string	    默认为英语
    language_override	string	    默认值为 language
    

### 4.聚合
    主要用于处理数据(诸如统计平均值,求和等)，并返回计算后的数据结果。有点类似sql语句中的 count(*).


    db.COLLECTION_NAME.aggregate({$match:{x:1},{limit:NUM},$group:{_id:$age}})
    --optional:
      $match:查询，跟find一样；
      $limit：限制显示结果数量；
      $skip：忽略结果数量；
      $sort：排序；
      $group：按照给定表达式组合结果

### 5.管道
    
    管道在Unix和Linux中一般用于将当前命令的输出结果作为下一个命令的参数。
    MongoDB的聚合管道将MongoDB文档在一个管道处理完毕后将结果传递给下一个管道处理。管道操作是可以重复的。
    表达式：处理输入文档并输出。表达式是无状态的，只能用于计算当前聚合管道的文档，不能处理其它的文档。
    这里我们介绍一下聚合框架中常用的几个操作：
    $project：修改输入文档的结构。可以用来重命名、增加或删除域，也可以用于创建计算结果以及嵌套文档。
    $match：用于过滤数据，只输出符合条件的文档。$match使用MongoDB的标准查询操作。
    $limit：用来限制MongoDB聚合管道返回的文档数。
    $skip：在聚合管道中跳过指定数量的文档，并返回余下的文档。
    $unwind：将文档中的某一个数组类型字段拆分成多条，每条包含数组中的一个值。
    $group：将集合中的文档分组，可用于统计结果。
    $sort：将输入文档排序后输出。
    $geoNear：输出接近某一地理位置的有序文档。