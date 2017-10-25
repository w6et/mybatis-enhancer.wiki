### 项目来由：
1. 表结构变了，java改完，还要改一堆xml映射文件，麻烦！！
2. jpa是不用改映射文件，但是好多人又hold不住！！

那有没有一种方式，我改了java文件就欧了，不用改xml映射件了？？尤其是项目初期，数据模型、表结构变数比较大，改映射文件要死人的！！
然后找到了[abel533/Mapper](https://github.com/abel533/Mapper)项目，表结构有变更时，不用改一堆mapper文件，但是[abel533/Mapper](https://github.com/abel533/Mapper)有个问题，就是简单的crud提供了，复杂sql咋玩？？
### 有2种方式：
* 基于[abel533/Mapper](https://github.com/abel533/Mapper)扩展Mapper接口，开源项目你懂得，文档一般，大家不一定玩的转；
* 基于原生Mybatis，写自己的mapper.xml，问题就来了，本来是想用abel533/Mapper来省掉在mapper.xml一堆字段配置的，这不是又回老路子了么？？

有没有什么好的方式，两者结合一下呢，xml映射文件也可以include到“动态”生成的配置呢？？
由上：
改了一下mybatis的源码，原理就是mybatis在加载xml映射文件时，把[abel533/Mapper](https://github.com/abel533/Mapper)动态生成的东西作为“变量”注入进去，让映射文件能include到

### 怎么用：
1. 配置参考[abel533/Mapper](https://github.com/abel533/Mapper)
2. mybatis的pom依赖：artifactId由mybatis改成>mybatis-enhancer，最好代码下载写来，jar不在公网的maven仓库上（可自行上传到自家公司的仓库里）

### xml映射文件怎么include？？ 都有哪些变量可以include？？
话不多说，直接上代码：
```xml
<sql id="sql_cause">
	<trim prefix="where" prefixOverrides="and | or">
		<include refid="base_query_params" />
	</trim>
</sql>
<select id="findByParams" resultMap="BaseResultMap" parameterType="java.util.Map" >
	<include refid="select_column_list" />
	from system_setting
	<include refid="sql_cause" />
	<include refid="sql_restraint" />
</select>
<select id="countByParams" resultType="java.lang.Integer" parameterType="java.util.Map" >
	select count(*) from system_setting
	<include refid="sql_cause" />
</select>
```
注意：abel533/Mapper已经内置了大部分crud的方法，这个mapper.xml文件只是告诉大家怎么扩展，怎么让mybaits的mapper.xml映射文件也用上abel533/Mapper的利器

大家可能比较好奇？？ <font color="red">base_query_params</font>、<font color="red">select_column_list</font>、 <font color="red">sql_cause</font>、 <font color="red">sql_restraint</font>从哪儿来的，这个就是扩展了mybatis，动态生成的，内置的变量还有：
```xml
####resultMap
	<resultMap id="BaseResultMap" type="com.yao.heart.common.domain.Application">
	  <id column="id" property="id"/>
	  <result column="app_name" property="appName"/>
	  <result column="archived" property="archived"/>
	</resultMap>

####base_column_list
	id,app_name AS appName,archived

####base_query_params
  <if test="id != null">AND id = #{id,javaType=java.lang.Integer}</if>
  <if test="appName != null and appName != '' ">AND app_name = #{appName,javaType=java.lang.String}</if>
  <if test="archived != null">AND archived = #{archived,javaType=java.lang.Boolean}</if>

####select_count
	SELECT COUNT(id) 
	
####select_column_list
	SELECT id,app_name,archived

####update_column_list
	<set>
	  <if test="appName != null and appName != '' ">app_name = #{appName,javaType=java.lang.String},</if>
	  <if test="archived != null">archived = #{archived,javaType=java.lang.Boolean},</if>
	</set>

####sql_restraint	
<sql id="sql_restraint"><if test="orderBy != null">order by ${orderBy}</if><choose><when test="limit != null and limit gt 0 ">limit<choose><when test="offset != null and offset gt 0 ">#{offset},#{limit}</when><otherwise>0,#{limit}</otherwise></choose></when><otherwise>limit 0,100</otherwise></choose></sql>
```

备注：
1，为什么base_query_params不用`<where>`包一下？？
  因为有时候会写一些复杂的sql，放在外面，交给使用方自己去包一下更易于扩展。如上面mapper.xml那样用法。