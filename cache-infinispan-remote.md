#Spring Caching with Infinispan(Remote standalone server)

Infinispan Spring Integration provides `SpringRemoteCacheManager` to connect remote infinispan server.

## Get JBoss Infinispan 

Download a copy of [JBoss Infinispan](http://infinispan.org/).

Install it into your local system, and make sure it is running.

##Enable Caching 

Add `@EnableCaching(mode=AdviceMode.ASPECTJ)` annotation on the configuration class if you are using Java based configuration.

<pre>
@Configuration
...
@EnableCaching(mode=AdviceMode.ASPECTJ)
public class JpaConfig {...}
</pre>

Then, specify a `CacheManager` provider in your configuration. There is a `SpringRemoteCacheManager` provided by Infinispan Spring integration.

<pre>
@Override
@Bean
public CacheManager cacheManager() {

	return new SpringRemoteCacheManager(
			new RemoteCacheManager(			
				new ConfigurationBuilder()
					.addServer()
					.host("localhost")
					.build()
				)
			);
}

@Override
@Bean
public KeyGenerator keyGenerator() {
	return new SimpleKeyGenerator();
}
</pre>

Do not forget to add the **infinispan-spring** dependency in your Maven pom.xml file.

<pre>
&lt;dependency>
	&lt;groupId>org.infinispan&lt;/groupId>
	&lt;artifactId>infinispan-spring&lt;/artifactId>
&lt;/dependency>
&lt;dependency>
	&lt;groupId>org.infinispan&lt;/groupId>
	&lt;artifactId>infinispan-client-hotrod&lt;/artifactId>
&lt;/dependency>
</pre>


##Code sample

Check out the sample codes.

[https://github.com/hantsy/spring-sandbox4](https://github.com/hantsy/spring-sandbox4) 

And explore the *spring-cache-infinispan-remote* folder.
