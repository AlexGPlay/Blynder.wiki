The services are a Bean that is no more than a custom annotation, it doesn't give any functionality over the Bean one, the objective of having its own annotation is to be able to make the service layer more visually.

## How to use
To use you simply have to use it on your class as if you were creating a controller or a custom bean.

```java
@Service
public class FooService{
...
}
```