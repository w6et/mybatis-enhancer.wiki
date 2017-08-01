项目来由：
1，其实比较倾向于jpa的映射方式，当时jpa约束比较多，比较依赖经验说，团队人多的话，比较难把控，mybatis相对来说比较灵活，但是一大波内容配置在xml，尤其是项目初期，数据模型、表结构变数比较大，改配置文件就成了一个比较头痛的事情，幸好有了[abel533/Mapper](https://github.com/abel533/Mapper)项目，由于基础sql是动态生成的，这样表结构有变更时，也不用改一堆mapper文件，但是[abel533/Mapper](https://github.com/abel533/Mapper)有个问题，就是它是在mybatis之上封装的，如果想扩展的话，有2种方式：
1，基于[abel533/Mapper](https://github.com/abel533/Mapper)就要定制自己的Mapper接口，写自己的sqlProvider，这个工作量也不小
2，基于原生Mybatis，写自己的mapper.xml，问题就在这儿了，本来我是想用abel533/Mapper来省掉在mapper.xml配一堆字段名的，但是用mybaits原生的mapper.xml，还是要写死一大堆column，这样又走回老路子了。

由上：
研究了一下mybatis的源码，调整了一下依赖关系，mybatis依赖abel533/Mapper，在mybatis加载mapper.xml文件时，获取生成的动态sql，然后注册到上下文里，相当于mapper.xml映射文件默认有了一些动态sql，有需要用到时，直接在mapper.xml映射文件里include就行了；

话不多说，直接上代码：
`<sql id="sql_cause">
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
`