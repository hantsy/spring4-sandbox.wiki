#Spring JCache support

Spring 4 provides seamless JCache integration.


##Enable Caching 

In this example, use EhCache as JCache specification provider.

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
	JCacheCacheManager cacheManager = new JCacheCacheManager();
	cacheManager.setCacheManager(new JCacheManager(
			new JCacheCachingProvider(), ehcache(), null, null));
	return cacheManager;
}

private net.sf.ehcache.CacheManager ehcache() {
	return new net.sf.ehcache.CacheManager();
}

@Override
@Bean
public KeyGenerator keyGenerator() {
	return new SimpleKeyGenerator();
}
</pre>

Do not forget to add the **ehcache-core**, **jcache**, **cache-api** dependencies in your Maven pom.xml file.

<pre>
&lt;dependency>
	&lt;groupId>net.sf.ehcache&lt;/groupId>
	&lt;artifactId>ehcache-core&lt;/artifactId>
&lt;/dependency>

&lt;dependency>
	&lt;groupId>org.ehcache&lt;/groupId>
	&lt;artifactId>jcache&lt;/artifactId>

&lt;/dependency>
&lt;dependency>
	&lt;groupId>javax.cache&lt;/groupId>
	&lt;artifactId>cache-api&lt;/artifactId>
&lt;/dependency>
</pre>

## Use JCache API

Like Spring core, JCache APIs provides a series of annotations for cache operations.

<pre>
@Repository
public class JpaConferenceRepositoryImpl implements ConferenceRepository {
	private static final Logger log = LoggerFactory
			.getLogger(JpaConferenceRepositoryImpl.class);

	@PersistenceContext
	private EntityManager entityManager;

	@Override
	@CacheResult(cacheName = "conference")
	public Conference findById(Long id) {
		return (Conference) entityManager.find(Conference.class, id);

	}

	@Override
	@CachePut(cacheName = "conference" )
	public Conference save(final Conference conference) {
		if (conference.isNew()) {
			entityManager.persist(conference);
			entityManager.flush();
			return conference;
		} else {
			Conference conf = entityManager.merge(conference);
			entityManager.flush();
			return conf;
		}
	}

	
	@Override
	@CacheRemove(cacheName = "conference" )
	public void delete(final Long id) {
		entityManager.remove(entityManager.find(Conference.class, id));
		entityManager.flush();
	}
	
	@Override
	@CacheRemove(cacheName = "conference" )
	public void delete(final Conference conf) {
		entityManager.remove(entityManager.merge(conf));
		entityManager.flush();
	}

	@Override
	@CacheRemoveAll(cacheName = "conference")
	public void deleteAll() {
		List&lt;Conference> all = entityManager.createQuery("from Conference",
				Conference.class).getResultList();
		for (Conference c : all) {
			delete(c);
		}
		entityManager.flush();
	}

	@Override
	@CacheResult(cacheName = "conference")
	public Conference findBySlug(String slug) {
		List&lt;Conference> all = entityManager
				.createQuery("from Conference where slug=:slug",
						Conference.class).setParameter("slug", slug)
				.getResultList();
		if (!all.isEmpty()) {
			return all.get(0); 
		}

		return null;
	}
}
</pre>

**Spring JCache support can reuse the Spring Caching configuration, but use JCache APIs in codes.**.

##Code sample

Check out the sample codes.

[https://github.com/hantsy/spring-sandbox4](https://github.com/hantsy/spring-sandbox4) 

And explore the *spring-jcache* folder.
