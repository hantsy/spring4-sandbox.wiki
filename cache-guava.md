#Spring Caching with Google Guava

In Spring core, it also provides Guava Cache support.

##Enable Caching 

Add `@EnableCaching(mode=AdviceMode.ASPECTJ)` annotation on the configuration class if you are using Java based configuration.

<pre>
@Configuration
...
@EnableCaching(mode=AdviceMode.ASPECTJ)
public class JpaConfig {...}
</pre>

Then, specify a `CacheManager` provider in your configuration. There is a `GuavaCacheManager` provided by Spring.

<pre>
@Override
@Bean
public CacheManager cacheManager() {
	return new GuavaCacheManager();
}

@Override
@Bean
public KeyGenerator keyGenerator() {
	return new SimpleKeyGenerator();
}
</pre>

Do not forget to add the **guava** dependency in your Maven pom.xml file.

<pre>
&lt;dependency>
	&lt;groupId>com.google.guava&lt;/groupId>
	&lt;artifactId>guava&lt;/artifactId>
&lt;/dependency>
</pre>


##Code sample

Check out the sample codes.

[https://github.com/hantsy/spring-sandbox4](https://github.com/hantsy/spring-sandbox4) 

And explore the *spring-cache-guava* folder.
