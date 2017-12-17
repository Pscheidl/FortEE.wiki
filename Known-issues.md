## GlassFish 4

Failsafe interceptor may not be automatically enabled and requires manual registration in beans.xml. This **does not apply to Payara**, as Payara team has [fixed this issue](https://github.com/payara/Payara/issues/1532).

```xml
    <interceptors>
        <class>com.github.pscheidl.fortee.failsafe.FailsafeInterceptor</class>
    </interceptors>
``` 
This is a general issue with Glassfish 4 where interceptors are not automatically enabled by @Priority annotation and is not FortEE specific.