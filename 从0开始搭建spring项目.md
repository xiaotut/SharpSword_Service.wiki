**Git、小乌龟、如何上传本地项目，如何关联远程仓库在前端项目中的wiki已经介绍：**

https://github.com/xiaotut/SharpSword_Web/wiki/%E9%A1%B9%E7%9B%AE%E4%BB%8E0%E6%90%AD%E5%BB%BA%E7%9A%84%E8%BF%87%E7%A8%8B

# 一、安装JDK和Idea。

1、前往官网下载免费版idea：https://www.jetbrains.com.cn/idea/  安装时一直next。

2、下载Jdk。官网：https://www.oracle.com/java/technologies/downloads/#jdk20-windows。
现在好安装后，默认就会设置系统变量，然后打开cmd输入java -version出现版本号说明成功。

3、在Idea上配置jdk：https://www.quanxiaoha.com/idea/idea-set-jdk.html

# 二、下载并配置maven。

1、前往maven官网：https://maven.apache.org/download.cgi

![image](https://github.com/xiaotut/SharpSword_Service/assets/95958320/d1614fa9-fe52-4455-b327-f01db4d25960)
下载好后直接解压缩

2、配置MAVEN：

https://blog.csdn.net/hyt_struggle/article/details/125792826

https://blog.csdn.net/qq_51447496/article/details/128057628

# 三、创建Spring项目（通过Maven创建）。

1、新建一个文件夹，然后右键->new->Model

![image](https://github.com/xiaotut/SharpSword_Service/assets/95958320/b7222f2d-8e59-408f-bff9-91ed645fd837)

然后填写一些设置，我的设置如下：

![image](https://github.com/xiaotut/SharpSword_Service/assets/95958320/083eab0a-7468-42ef-8a22-315fbaa5735e)

2、文件创建好后，就会生成一个pom.xml文件。然后在文件中加入spring-boot父项目和web开发依赖：

![image](https://github.com/xiaotut/SharpSword_Service/assets/95958320/b3b94bd6-2eb2-4ef2-980d-c15e6f2ae40b)

`<parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.0.5</version>
    </parent>
`

`
    <!--下面是依赖-->
    <dependencies>
        <!--web场景开发启动器-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
`

写完后点击小M标志，刷新一下。

3、创建启动类

![image](https://github.com/xiaotut/SharpSword_Service/assets/95958320/310d3347-1064-4c99-abc6-39375a3775b7)




