The factory/builder pattern
Basically, a factory is class that has a static method for building an object of a given type. The type of the factory is not of the same as the object it is building. For example, in Java you have (among others) the ProcessBuilder class that builds Process objects. This is particularly useful when the object you are trying to build is complex and you want to avoid your API’s users to know about and handle the boilerplate code needed for your API. This is paramount if it requires:

- a lot of skill
- a lot of configuration
- a lot of parameters
- to specify JNI libraries

Be warned, a factory will not resolve everything because your API is complex. A good refactoring would actually be much better, maybe mandatory, but I digress. So, the factory pattern is well suited in providing a fluent mechanism to build objects. Typically, we could use a minimal example:

![](https://github.com/jbrulez/homeWorkJooq/blob/master/foo.png)

In the JDK you can find the Calendar#getInstance() method that is similar to the previous example, among others

The Context JavaBean
This is a concept of mine which consists of creating a JavaBean, which does not respect the fundamentals of a JavaBean. The Foo class described previously is a typical example.

These objects are particularly useful when used as context when calling a method. In some cases I like to provide a contextual object to a method instead of having a long list of parameters for that method. This allows me to add parameters to a method by avoiding method chaining in its declaration. Let’s see an example:

![](https://github.com/jbrulez/homeWorkJooq/blob/master/someclass.png)

If I need more parameters I just need to update the contextual bean. In the case of a contextual object, I like to write a fluent API because I know those beans will never be serialized and only ever be used as helper objects.

jOOQ
If you take a look at the jOOQ library, you will discover a very good example of a fluent API. For writing an SQL query using jOOQ, you can write something like this:

![](https://github.com/jbrulez/homeWorkJooq/blob/master/jooq.png)

In this particular case, a fluent API shows one of its great potential by abstracting the Object language to be as fluent as the SQL grammar by:

facilitating the query writing;
avoiding typos.
Just let me explain the first bullet point. On the one hand, skilled SQL developers will use the API as fluent as if they were writing plain SQL text in their editor, and very quickly thanks to modern autocompletion provided by IDEs. On the other hand, newcomers to SQL (are there any?) will be helped to avoid mixing instructions, like putting a WHERE clause before the FROM one. Indeed, when they perform a select(…) operation, the API returns an object that doesn’t contain a where(…) method for example.

## Conclusion
To summarize there are cases of being fluent and cases of not being fluent. The worst time to create a fluent API is a JavaBean that need to be serialized, to a database for instance, because of the high risk of breaking compatibility between libraries relying on the fundamentals of Java. A better solution would be to create a contextual JavaBean.

Another great alternative is to use factories and builders using a fluent API to hide the more complex boilerplate of the class instantiation.

Fluent APIs are very beneficial when creating integrations between different languages such as Java and SQL, like jOOQ provides. But it also helps you to avoid errors, like typos, when writing code. Additionally, it provides you with a subtle mechanism to direct a user in how to use your API, by returning specific objects when a particular method is used. Think of the jOOQ API and its use of select, from, where clauses.

Source: http://zeroturnaround.com/rebellabs/a-fluent-api-or-not-a-fluent-api-that-is-the-question/

