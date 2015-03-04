#Spring Caching with Pivotal GemFire

[Spring Data Gemfire](http://projects.spring.io/spring-data-gemfire/) project provides a CacheManager implementation for [Pivotal Gemfire](https://pivotal.io/big-data/pivotal-gemfire).


## Get Gemfire

Firstly, you have to get a trial copy from [Pivotal Gemfire](https://pivotal.io/big-data/pivotal-gemfire). 

Install it into your system, and make sure it is running.

##Enable Caching 

Add `@EnableCaching(mode=AdviceMode.ASPECTJ)` annotation on the configuration class if you are using Java based configuration.

<pre>
@Configuration
...
@EnableCaching(mode=AdviceMode.ASPECTJ)
public class JpaConfig {...}
</pre>

Then, specify the Gemfire specific `CacheManager`.

<pre>
@Bean
CacheFactoryBean cacheFactoryBean() {
	return new CacheFactoryBean();
}

@Bean
LocalRegionFactoryBean&lt;String, Conference> localRegionFactory(final GemFireCache cache) {
	return new LocalRegionFactoryBean&lt;String, Conference>() {{
		setCache(cache);
		setName("conference");
	}};
}

@Override
@Bean
public CacheManager cacheManager() {
	GemfireCacheManager _cacheManager= new GemfireCacheManager();
	try {
		_cacheManager.setCache(cacheFactoryBean().getObject());
		Set&lt;Region&lt;?,?>> regions=new HashSet&lt;>();
		regions.add(localRegionFactory(cacheFactoryBean().getObject()).getObject());
		_cacheManager.setRegions(regions);
	} catch (Exception e) {
		// TODO Auto-generated catch block
		e.printStackTrace();
	}
	
	return _cacheManager;
}

@Override
@Bean
public KeyGenerator keyGenerator() {
	return new SimpleKeyGenerator();
}
</pre>

Do not forget to add the **spring-data-gemfire** dependency in your Maven pom.xml file.

<pre>
&lt;dependency>
	&lt;groupId>org.springframework.data&lt;/groupId>
	&lt;artifactId>spring-data-gemfire&lt;/artifactId>
&lt;/dependency>
</pre>


##Code sample

Check out the sample codes.

[https://github.com/hantsy/spring-sandbox4](https://github.com/hantsy/spring-sandbox4) 

And explore the *spring-cache-gemfire* folder.
