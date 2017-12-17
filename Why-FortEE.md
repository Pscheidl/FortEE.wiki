Main goal of FortEE is to make it easy to create "fortified points" in code, where methods either return a desired value or they do not. Nothing else.

FortEE makes sure any Throwable will not get past methods guarded by it's interceptors, unless explicitly specified. With FortEE, erroneous states are
* Safely catched and handled in a separate channel with a unified logic
* Converted into an empty Optional.

FortEE provides a startup-time safety of annotated methods having the right Optional return type.

## Checked and unchecked exceptions
Non-trivial projects often consist of multiple application layers. Such layers may be more or less mutually dependent. As layers call each other, exceptional and erroneous states appear. In Java world, these are represented by [Throwable](https://docs.oracle.com/javase/7/docs/api/java/lang/Throwable.html) interface. There are two basic subtypes of Throwables, unchecked [Errors](https://docs.oracle.com/javase/7/docs/api/java/lang/Error.html) and checked [Exceptions](https://docs.oracle.com/javase/7/docs/api/java/lang/Exception.html). 

FortEE does not only prevent unchecked exceptions (subclasses of Error) from interrupting other layers of an application, it works with silently thrown checked exceptions. By default, it is required for every checked exception thrown to be declared in "throws" block of a method, forcing callers to handle the potential exceptional state or pass the exception on. However, there is a way in Java to silently fire checked exceptions, evading javac's compile-time checks. One of the popular ways to do it is to use [ExceptionUtils](https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/exception/ExceptionUtils.html#rethrow-java.lang.Throwable-) from the Apache Commons Lang 3 library.

Such behavior can be seen in one of FortEE's [test beans](https://github.com/Pscheidl/FortEE/blob/master/src/test/java/com/github/pscheidl/fortee/failsafe/beans/SemiGuardedBean.java), where checked IOException is silently thrown without any need to introduce a "throws" block.

The malicious code looks like this.
```java
    public Optional<String> convertSilentException() {
        return ExceptionUtils.rethrow(new IOException());
    }
```

However, standard way to throw checked exceptions is as follows.
```java
    public Optional<String> convertSilentException() throws IOException {
        throw new IOException();
    }
```

But there is no guarantee a library used or another developer's code does not involve unchecked or silently fired exceptions. For this reason, **FortEE catches any instance of any subclass of Throwable** and does not limit itself to unchecked exceptions.