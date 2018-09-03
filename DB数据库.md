### DBManager.java:

* [1.创建数据库](#1)
* [2.创建表](#2)
* 3.数据的增加
    * [3.1.增加单条数据](#3.1)
    * [3.1.增加集合数据](#3.2)
* 4.数据的删除
    * [4.1.删除表中所有的对象](#6.1)
    * [4.2.删除第position个对象](#6.2)
    * [4.3.删除指定对象](#6.3)
    * [4.4.删除对象集合](#6.4)
* 5.数据的修改
    * [5.1.修改单个对象](#5.1)
    * [5.2.修改单个对象的指定列](#5.2)
    * [5.3.替换单个对象](#5.3)
* 6.数据的查询
    * [6.1.查询所有数据](#4.1)
    * [6.2.单个查询](#4.2)
    * [6.2.根据key,values查询](#4.3)


<h4 id="1">1.创建数据库</h4> 

``` java 
   //建议在程序启动的时候创建(MyAppLication中创建)
   DBManager.initDB();
   或者
   //参数1：数据库名称   参数2.数据库存储路径  参数3：更新数据库监听，不想监听就传null
   DBManager.initDB(@NonNull String dbName, @NonNull String dbPath, DbManager.DbUpgradeListener listener);
 
```
<h4 id="2">2.创建表</h4> 

``` java
@Table(name = "APP_TABLE")//表名
public class DownloadInfo implements Serializable {
    /**
     * isId = true 代表该字段是这张表的主键，类型也可以是String (赋值为false就不是主键了)
     * autoGen = true 代表主键自增长，如果不是自增长，那就赋值false
     */
    @Column(name = "_ID",property = "NOT NULL",isId = true, autoGen = true)
    private int _id;
    @Column(name = "APPID",property = "NOT NULL")
    private int downAppID;
    @Column(name = "APPICON",property = "NOT NULL")
    private String downAppIcon; 
    @Column(name = "APPNAME",property = "NOT NULL")
    private String downAppName; 
    @Column(name = "APPAPKURL",property = "NOT NULL")
    private String downApkUrl;
    @Column(name = "APPSIZE",property = "NOT NULL")
    private long downAppSize;
    @Column(name = "APPPACKAGE",property = "NOT NULL")
    private String downAppPackage;
    @Column(name = "DOWNSTATE")
    private int downAppState;
    @Column(name = "APPSCORE")
    private float downAppScore=5;
    @Column(name = "APPLABEL")
    private String downAppLabel;
}
``` 
<h4 id="3.1">3.1.增加单条数据</h4>

``` java 
    /**
     * 
     * @param  data 添加的数据 User
     * @param  clazz 增加的类型 User.class/String.class
     * @return 返回所有对象
     */
   DBManager.insert(@NonNull T data,@NonNull Class<T> clazz)
   或者
   DBManager.save(@NonNull T data,@NonNull Class<T> clazz) 
``` 
<h4 id="3.2">3.2.增加集合数据</h4>

``` java 
     /**
     * 增加集合
     * @param list 增加的集合 List<User>/List<String>
     * @param  clazz 增加的数据类型 User.class/String.class
     * @return 返回所有对象
     */
   DBManager.insert(@NonNull List<T> list,@NonNull Class<T> clazz) 
``` 
<h4 id="4.1">4.1.查询所有数据</h4>

``` java 
    /**
     * 查询所有
     * @param clazz 查询的类型
     * @return 返回所有对象
     */
    DBManager.queryAll(Class<T> clazz)
```
<h4 id="4.2">4.2.单个查询</h4>

``` java 
    /**
     * 单个查询
     * @param clazz 查询的类型
     * @param index 查询第几条数据
     * @return 对象
     */
    DBManager.queryClazz(Class<T> clazz, int index)
```
<h4 id="4.3">4.3.根据key,values查询</h4>

``` java 
    /**
     * 根据key，values查询
     * @param clazz 查询的实体类类型
     * @param key appUrl
     * @return
     */
    DBManager.queryClazzKeyValue(Class<T> clazz,String key,String values) 
```

<h4 id="5.1">5.1.修改单个对象</h4>

``` java 
    /**
     * 修改单个对象
     * @param data 修改的数据
     * @param clazz 修改数据的类型
     * @return 返回所有数据column
     */
    DBManager.update(T data,Class<T> clazz) 
``` 
<h4 id="5.2">5.2.修改单个对象的指定列</h4>

``` java 
    /**
     * 修改单个对象的指定列
     * @param data
     * @param column
     * @param clazz
     * @return
     */
    DBManager.updateColumn(T data,String column,Class<T> clazz)
``` 
<h4 id="5.3">5.3.替换单个对象</h4>

``` java 
    /**
     * 替换单个对象
     * @param data 修改的数据
     * @param clazz 修改数据的类型
     * @return 返回所有数据column
     */
    DBManager.replace(T data,String column,Class<T> clazz)
``` 

<h4 id="6.1">6.1.删除表中所有的对象</h4>

``` java 
    /**
     * 删除表中所有的clazz对象
     * @TODO 【慎用】
     * @param clazz 删除的数据类型
     * @return 返回所有对象
     */
    DBManager.deleteAll(Class<T> clazz)
``` 
<h4 id="6.2">6.2.删除第position个对象</h4>

``` java 
    /**
     * //删除第position个对象
     * @param clazz 删除的类型，
     * @param position 第几个对象
     * @return 返回所有对象
     */
    DBManager.deleteById(Class<T> clazz,int position)
``` 

<h4 id="6.3">6.3.删除指定对象</h4>

``` java 
    /**
     * //删除指定对象
     * @param clazz 删除的类型，
     * @param  t 指定的对象
     * @return 返回所有对象
     */
    DBManager.deleteEntity(Class<T> clazz,T t)
``` 
<h4 id="6.4">6.4.删除对象集合</h4>

``` java 
    /**
     * 删除对象集合
     * @param clazz 删除的类型，
     * @param list 对象集合
     * @return 返回所有对象
     */
    DBManager.deleteById(List<T> list,Class<T> clazz)
``` 
