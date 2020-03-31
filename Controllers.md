A controller is a bean that is used to map the different URLs that can be navigated.

## How to use
You can create your own controller by using the @Controller annotation.

```java
@Controller
public class FooController{
...
}
```
This will allow the application to be aware of the controller. Now you have to set up the paths that can be navigated, that is possible using the @Path annotation. 

### Using @Path and Response

The @Path annotation is used in a method, the method that has the annotation will be the one that handles petitions to that path.

```java
@Controller
public class FooController{

  @Path("/path")
  public void fooPath(){
    ...
  }

}
```

The next question is, how do I return the view? Well, there is an object called Response that holds that responsability. And how do you use that? There are two ways, you can create your own Response or you can request it in the methods params. Lets see how does it work.

```java
@Controller
public class FooController{

  @Path("/path/noParams")
  public void fooPath1(){
    Response response = new Response();
    ...
  }

  @Path("/path/params")
  public void fooPath1(Response response){
    ...
  }

}
```

At this point you have your Response object and you need to return the view in some way. There are different views that can be rendered, you can return an HTML file, Swing Component, JavaFX Scene or FXML file. And how do you return it? You have to tell it to the Response object.

```java
@Controller
public class FooController{

  @Path("/path/params")
  public void fooPath1(Response response){
    response.response("file.html");
  }

}
```

Using that example, the file.html from the resources of the project will be rendered when that path is called. That way works, but we have something to explain here. You can return that response in two ways. As in the example above asking for a response and setting the view in that response or returning it. The controllers are allowed to work with void return or with Response return.

```java
@Controller
public class FooController{

  @Path("/path/noParams")
  public Response fooPath1(){
    Response response = new Response();
    return response.response(new JPanel());
  }

  @Path("/path/params")
  public void fooPath1(Response response){
    response.response("file.html");
  }

}
```

Both of them work good, you can use whatever you prefer, all the Response methods return the Response instance so you can chain the methods or return the return of any method.