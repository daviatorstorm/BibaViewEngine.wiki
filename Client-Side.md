Here is another main structure element of BVE. Behold the CLIENT SIDE!

Nothing else matters if you want to create just a little application with a few routes and some static content in there. But if you want to create a big application that will analyze data, do some CRUD operation etc. you need something powerful then just content pages. You need "Client Side" development. So the article for these cases. Lets start from basics

First of all you must to know what TypeScript is and how to work with it. BVE Client Side is oriented on it and you still can use JS in Client Side. So lets create some controllers. Create a `AppController.ts` file in project root with the code above

```
@Controller('*')
class AppController extends ViewController {
   constructor(element) {
      super(element);
      console.log('In AppController );
   }
}
```

### How it works

When the "app/start" request has made by the engine in Client Side - the very first controller is tried to be activated if exists. In our case controller exists. And the main controller is marked with "*" mark

How it will help me? - you ask.

Simple.

You have few routes as "/" and "/about". You can also activate it on that routes. Create a `MainController.ts` and lets consider the code above. 

```
@Controller('')
class MainController extends ViewController {
   constructor(element) {
      super(element);
      console.log('In MainController');
   }
}
```

Its look pretty same as a controller we created before. But the difference is in `@Controller('')` here. As `AppController` is marked as the first one and executes on the application start, the `MainController` is marked with empty string mark. This mean that it will be activated on the route "/". And that it

You can create another controller with mark "about" to make sure that you understand everything right. That is the power of Client Side.

Although, controller constructor takes some additional arguments

`constructor(element: HTMLElement, router: BibaRouter)`

# HttpClient

If you want to make any request to server you can use `HttpClient`. It is global

`HttpClient`
* `request<T>(url: string, method: HttpMethod, options?: any): Promise<T | any>`

```
enum HttpMethod { 
   GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD, TRACE, CONNECT 
}
```