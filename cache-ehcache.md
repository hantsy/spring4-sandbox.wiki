#Spring caching with EhCache

Alternatively, you can use Ehcache and use the Ehcache specific `CacheManager` as cache provider.

##Enable Caching 


Add `@EnableCaching(mode=AdviceMode.ASPECTJ)` annotation on the configuration class if you are using Java based configuration.

<pre>
@Configuration
...
@EnableCaching(mode=AdviceMode.ASPECTJ)
public class JpaConfig {...}
</pre>

Then, specify a `CacheManager` provider in your configuration. There is a `EhCacheCacheManager` provided by Spring.

<pre>
@Bean
public CacheManager cacheManager() {
	return new EhCacheCacheManager(ehcache().getObject());
}

@Bean
public EhCacheManagerFactoryBean ehcache() {
	EhCacheManagerFactoryBean ehcache = new EhCacheManagerFactoryBean();
	//ehcache.setConfigLocation(new ClassPathResource("ehcache.xml"));
	return ehcache;
}
</pre>

Do not forget to add the **ehcache** dependency in your Maven pom.xml file.

<pre>
&lt;dependency>
	&lt;groupId>net.sf.ehcache&lt;/groupId>
	&lt;artifactId>ehcache-core&lt;/artifactId>
&lt;/dependency>
</pre>


##Code sample

Check out the sample codes.

[https://github.com/hantsy/spring-sandbox4](https://github.com/hantsy/spring-sandbox4) 

And explore the *spring-cache-ehcache* folder.
