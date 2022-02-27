Welcome to the ssm- wiki!
1.浏览器406 网页报错内容
HTTP Status 406 – 不可接收
Type Status Report
描述 根据请求中接收到的主动协商头字段，目标资源没有用户代理可以接受的当前表示，而且服务器不愿意提供缺省表示。
Apache Tomcat/8.5.53：
![image](https://user-images.githubusercontent.com/82630782/155868689-142dad0f-d560-4d58-a8b0-6b4c6ea96c88.png)
由于<mc:annotation>* * 1. 1. 中未配置<bean class="com.alibaba.fastjson.support.spring.FastJsonHttpMessageConverter" >
                 <property name="supportedMediaTypes">
                     <list>
                         <value>application/json</value>
                         <value>text/jsp;charset=UTF-8</value>
                     </list>
                 </property>
                 <!--                <property name="features">
                                    <list>
                                        <value>WriteMapNullValue</value>
                                         <value>QuoteFieldNames</value>
                                    </list>
                                 </property>-->
             </bean>

问题解决来源：https://www.jianshu.com/p/3633cbe80000
2.未找到依赖的包：
![image](https://user-images.githubusercontent.com/82630782/155868736-80dfb320-7a1d-4e15-b174-d36e338dea4c.png)

需要将右边的包导入左边

3.由于jquery版本太低导致点击事件无法实现
![image](https://user-images.githubusercontent.com/82630782/155883215-58585c18-18bb-40f7-860d-87c8e2b40c26.png)
