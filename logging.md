#Configure Logging in Spring

In the logging world, there are some options.

* JDK logging which is provided in the JDK distribution.
* [Apache Commons logging](http://commons.apache.org/logging/)
* [Apache Log4j](http://logging.apache.org/log4j)
* [Logback](http://logback.qos.ch/)

When you are using some third party dependencies in your project, and you maybe want to see some logging info of those, but unfortunately, if they used different logging system, it will confuse you.

**[SLF4J](http://www.slf4j.org)** is a simple abstraction which provides advanced APIs for those logging system. Logback itself provides an implementation of slf4j API, and slf4j project provides some bridges for others which make you free from the logging specified APIs and use the general APIs provided in slf4j, and keep your logging configuration. Thus when you switch from one to another logging system, what you need to do is only the convert your configuration file and no need to change the codes. 

And more magically, when you are using slf4j in your project, you can mix different logging systems and use your preferred logging for all. For example, for some historic reason, Spring core used Commons logging, but obviously log4j is more popular in these days. Through the bridge library provided by slf4j, you can configure your project logging in log4j, and also configure the Spring core Commons logging level in the same log4j configuration. 

## Log4j

Add the log4j and slf4j related dependencies in your POM file.

<pre>
&lt;dependency>
	&lt;groupId>log4j&lt;/groupId>
	&lt;artifactId>log4j&lt;/artifactId>
&lt;/dependency>
&lt;dependency>
	&lt;groupId>org.slf4j&lt;/groupId>
	&lt;artifactId>slf4j-api&lt;/artifactId>
&lt;/dependency>
&lt;dependency>
	&lt;groupId>org.slf4j&lt;/groupId>
	&lt;artifactId>jcl-over-slf4j&lt;/artifactId>
&lt;/dependency>
&lt;dependency>
	&lt;groupId>org.slf4j&lt;/groupId>
	&lt;artifactId>slf4j-log4j12&lt;/artifactId>
&lt;/dependency>
</pre>

`slf4j-log4j12` provides an implementation of `slf4j-api`, and `jcl-over-slf4j` provides an bridge from commons logging to slf4j APIs which hand over the logging process. You can exclude the commons logging dependency from `spring-core` artifact in the project.

<pre>
&lt;dependency>
	&lt;groupId>org.springframework&lt;/groupId>
	&lt;artifactId>spring-core&lt;/artifactId>
	&lt;version>${spring.version}&lt;/version>
	&lt;exclusions>
		&lt;exclusion>
		&lt;groupId>commons-logging&lt;/groupId>
		&lt;artifactId>commons-logging&lt;/artifactId>
		&lt;/exclusion>
	&lt;/exclusions>
&lt;/dependency>
</pre>

If you are using the latest Spring IO Platform BOM, it have excluded the commons logging.

The log4j configuration example.

<pre>
og4j.rootLogger=INFO, R, stdout

log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout

# Print the date in ISO 8601 format
log4j.appender.stdout.layout.ConversionPattern=%d [%t] %-5p %c - %m%n

log4j.appender.R=org.apache.log4j.RollingFileAppender
log4j.appender.R.File=application.log

log4j.appender.R.MaxFileSize=100KB
# Keep one backup file
log4j.appender.R.MaxBackupIndex=1

log4j.appender.R.layout=org.apache.log4j.PatternLayout
log4j.appender.R.layout.ConversionPattern=%p %t %c - %m%n

log4j.logger.com.hantsylabs=debug
</pre>

Log4j also provides configuration in XML form, please go to the official website for more details.

##Logback

Alternatively, you can use logback instead of log4j.

Replace the lo4j dependency with logback.

<pre>
&lt;dependency>
	&lt;groupId>log4j&lt;/groupId>
	&lt;artifactId>log4j&lt;/artifactId>
&lt;/dependency>
&lt;dependency>
	&lt;groupId>org.slf4j&lt;/groupId>
	&lt;artifactId>slf4j-api&lt;/artifactId>
&lt;/dependency>
&lt;dependency>
	&lt;groupId>org.slf4j&lt;/groupId>
	&lt;artifactId>jcl-over-slf4j&lt;/artifactId>
&lt;/dependency>
&lt;dependency>
	&lt;groupId>ch.qos.logback&lt;/groupId>
	&lt;artifactId>logback-classic&lt;/artifactId>
&lt;/dependency>
</pre>

logback Configuration file.

<pre>
&lt;?xml version="1.0" encoding="UTF-8"?>
&lt;configuration>
	&lt;appender name="FILE" class="ch.qos.logback.core.FileAppender">
		&lt;file>application.log&lt;/file>

		&lt;encoder>
			&lt;pattern>%date %level [%thread] %logger{10} [%file:%line] %msg%n
			&lt;/pattern>
		&lt;/encoder>
	&lt;/appender>

	&lt;appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		&lt;encoder>
			&lt;pattern>%date %level [%thread] %class:%line %msg%n&lt;/pattern>
		&lt;/encoder>
	&lt;/appender>

	&lt;root level="debug">
		&lt;appender-ref ref="FILE" />
		&lt;appender-ref ref="STDOUT" />
	&lt;/root>
	&lt;logger name="com.hantsylabs.example.spring">
		&lt;appender-ref ref="FILE" />
		&lt;appender-ref ref="STDOUT" />
	&lt;/logger>
&lt;/configuration>
</pre>

##MongoLog4jAppender

Spring Data Mongo provides a `MongoLog4jAppender` which allows you store your logging info in the MongoDB, and you could do some analysis on it in future.

Add an additional dependency to the log4j solution.

<pre>
&lt;dependency>
	&lt;groupId>org.springframework.data&lt;/groupId>
	&lt;artifactId>spring-data-mongodb-log4j&lt;/artifactId>
&lt;/dependency>
</pre> 

And configure the `MongoLog4jAppender` in the log4j configuration.

<pre>
log4j.rootLogger=warn, M, stdout

log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout

# Print the date in ISO 8601 format
log4j.appender.stdout.layout.ConversionPattern=%d [%t] %-5p %c - %m%n


log4j.appender.M=org.springframework.data.mongodb.log4j.MongoLog4jAppender
log4j.appender.M.layout=org.apache.log4j.PatternLayout
log4j.appender.M.layout.ConversionPattern=%d %p [%c] - <%m>%n
log4j.appender.M.host = localhost
log4j.appender.M.port = 27017
log4j.appender.M.database = logs
log4j.appender.M.collectionPattern = %c
log4j.appender.M.applicationId = et-adplat-mongos
log4j.appender.M.warnOrHigherWriteConcern = FSYNC_SAFE

log4j.logger.com.hantsylabs=debug
</pre>

If the MongoDB is runging, after run the test codes, the logging info will be stored in the MongoDB.

Open Mongo shell.

<pre>
mongo
</pre>

After you enter the mongo shell interface, try to switch the database which is use for persisting the logging.

<pre>
>use logs;
</pre>

Show all collections.

<pre>
>show collections
</pre>

Query the collection which name is same as the logging host class name.

<pre>
> db.getCollection("com.hantsylabs.example.spring4.logging.LoggingTest").find().
pretty()
</pre>

You will see some info like the following.

<pre>
{
        "_id" : ObjectId("53ca5ea8ecd6fa21712f9027"),
        "applicationId" : "et-adplat-mongos",
        "name" : "com.hantsylabs.example.spring4.logging.LoggingTest",
        "level" : "DEBUG",
        "timestamp" : ISODate("2014-07-19T12:03:51.549Z"),
        "properties" : {
                "applicationId" : "et-adplat-mongos"
        },
        "message" : "==================before class========================="
}
{
        "_id" : ObjectId("53ca5eaaecd6fa21712f9028"),
        "applicationId" : "et-adplat-mongos",
//more are omitted
</pre>

##Example codes 

The codes is hosted on my github.com account, check out and play it yourself.

<pre>
git clone https://github.com/hantsy/spring4-sandbox
</pre>

And it includes 3 Maven profiles, which are for `log4j`, `logback` and `MongoLog4jAppender` respectively.
