Welcome to the homeWorkJooq wiki!

# Recall the problematic:
### How the fluent API is implemented? (e.g., design patterns)

I have researched on the different Jook websites, for answer this problematic, I going to explain how Jooq implements the design pattern.

the use of this method is in fact known as an anti-pattern. Use the generic typing is a bad idea.

![](https://github.com/jbrulez/homeWorkJooq/blob/master/typage%20genric.png)

Now you can type safely assign anything from the wrapper to any type:

![](https://github.com/jbrulez/homeWorkJooq/blob/master/typage.png)

The API is rather simple. The on() method wraps an Object or a Class. The call() methods then call a method on that object using reflection (but without requiring exact signatures, without requiring the method to be public, and without throwing any checked exceptions). And without the need for casting, you can then call get() to assign the result to any arbitrary reference type.

This is probably OK with a reflection library like jOOR, because the whole library is not really type safe. It can’t be, because it’s reflection.

But the “dirty” feeling remains. The feeling of giving the call-site a promise with respect to the resulting type, a promise that cannot be kept, and that will result in ClassCastException – a thing of the past that junior developers who have started after Java 5 and generics hardly know.

### But the JDK libraries also do that…
Yes, they do. But very seldomly, and only if the generic type parameter is really irrelevant. For instance, when getting a Collection.emptyList(), whose implementation looks like this:

![](https://github.com/jbrulez/homeWorkJooq/blob/master/methode3.png)

It’s true that the EMPTY_LIST is cast unsafely from List to List<T>, but from a semantic perspective, this is a safe cast. You cannot modify this List reference, and because it’s empty, there is no method in List<T> that will ever give you an instance of T or T[] that does not correspond to your target type. So, all of these are valid:

![](https://github.com/jbrulez/homeWorkJooq/blob/master/methode4.png)

So, as always (or mostly), the JDK library designers have taken great care not to make any false promises about the generic type that you might get. This means that you will often get an Object type where you know that another type would be more suitable.

But even if YOU know this, the compiler won’t. Erasure comes at a price and the price is paid when your wrapper or collection is empty. There is no way of knowing the contained type of such an expression, so don’t pretend you do. In other words:

## Do not use the just-to-avoid-casting generic method anti pattern