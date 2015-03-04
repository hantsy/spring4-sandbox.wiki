#Spring Caching with HazelCast

[HazelCast](http://hazelcast.com/) is a popular distributed caching solution, it provides Spring integration and also provides a `CacheManager` implementation.

##Get HazelCast

HazelCast provides commercial and open source version, download an open source copy from the [community HazelCast website](http://hazelcast.org/).

Unzip it into your local system. And run it.

##Enable Caching 

Add `@EnableCaching(mode=AdviceMode.ASPECTJ)` annotation on the configuration class if you are using Java based configuration.

<pre>
@Configuration
...
@EnableCaching(mode=AdviceMode.ASPECTJ)
public class JpaConfig {...}
</pre>

Then, specify a `CacheManager` provider in your configuration.

<pre>
@Override
@Bean
public CacheManager cacheManager() {
	return new HazelcastCacheManager(hazelcastInstance());
}

@Bean
public HazelcastInstance hazelcastInstance() {
	ClientNetworkConfig networkConfig = new ClientNetworkConfig()
			.addAddress("localhost");
	ClientConfig clientConfig = new ClientConfig();
	clientConfig.setNetworkConfig(networkConfig);
	return HazelcastClient.newHazelcastClient(clientConfig);
}

@Override
@Bean
public KeyGenerator keyGenerator() {
	return new SimpleKeyGenerator();
}
</pre>

Do not forget to add the **hazelcast** dependency in your Maven pom.xml file.

<pre>
&lt;dependency>
    &lt;groupId>com.hazelcast&lt;/groupId>
    &lt;artifactId>hazelcast&lt;/artifactId>
&lt;/dependency>
</pre>


##Code sample

Check out the sample codes.

[https://github.com/hantsy/spring-sandbox4](https://github.com/hantsy/spring-sandbox4) 

And explore the *spring-cache-hazelcast* folder.
