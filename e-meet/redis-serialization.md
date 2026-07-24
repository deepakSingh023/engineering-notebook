### Redis Serialization issue


## Problem

when i use redis to store the state for example - room data or the users socket and instance mapping i face a redis serialization problem.

now whats the problem first of all when we use redis and do not configure a custom redis config then it gives ClassCastException or a SerializationException at runtime.

## Reason

This happens because when you don't declare a custom RedisConfig bean Spring Boot initializes a fallback RedisTemplate<Object, Object> that uses JdkSerializationRedisSerializer

The Default Jdk Serialization Process

Java takes the data and convet into machine readable binary byte stream and pushes the raw bytes into the redis.


# What happens After

If your Java class does not explicitly implement the marker interface java.io.Serializable, the JDK serializer throws an error immediately before even talking to Redis

To make sure that the server reading the data uses the exact same class blueprint as the server that wrote it, Java stamps a hidden version number on the binary stream. This number is called the serialVersionUID

If you do not explicitly write a specific serialVersionUID number inside your class file, the Java compiler calculates one automatically at runtime. It runs an internal mathematical hash function over the structure of your Java file.

So if you are running two dfferent instances of the same backend with different code for example you might have added a new variable then it will break as the instance runnign old code have set different serialVersionUID whiel the curretn codegeenrate a different one.


# Prevention
Its better to use your custom GenericJackson2JsonRedisSerializer configuration, you converted the storage system from a binary blueprint matching system into pure, universal text strings.

# What problem I faced 

First time using the redis i was not ware about this property of the redis and default jdk serializer i didnt knew about the underlying implication of it and faced SerializationException at runtime which i faced first time ever.

## How I debugged it

Started reading the stack trace.

Found SerializationException.

Checked Spring Redis configuration.

Discovered RedisTemplate was using JDK serialization.

Configured GenericJackson2JsonRedisSerializer.

Issue resolved.

# Conclusion

I prefer using Json to store data in the redis rather than raw binary data its clean and easier to access and update.