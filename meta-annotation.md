#Meta annotation

If you have used CDI, you could have been impressed by its stereotype feature. With a `@Stereotype` annotation, you can combine different concerns into one annotation and get both effectiveness when applied it in your classes.

In fact, in Spring world, this feature was existed for a long time, but it is not flexible as CDI.

Explorer the codes of the `@Controller`, `@Repository`, and `@Service`, you can find they are all derived from the `@Component` annotation which is use for declaring a Spring managed bean.

But unfortunately, besides these annotations, you can not combine different annotations freely as CDI. Thing has been changed when Spring 4 was born.
 
In Spring 4, you can combine different annotations into a new custom annotation freely. 

For example, Spring 4 introduces a new annotation `@RestController`, which is just a combination of `@Controller` and `@ResponseBody`.

You can create your annotation like this, eg.

<pre>
@Controller
@Scope("request")
public interface @Action{
}
</pre>

`@Action` annotation is a combination of `@Controller` and `@Scope`, you can apply it on your new Java class, which indicates it is a request scoped controller.

<pre>
@Action
public class MyAction{

}
</pre>

