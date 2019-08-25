### Interceptors Chapter

With this chapter, if you want to follow along, check out the `interceptors-start` branch and go to the [following along](#following-along) section.

If you just want a final version of the project as of the _end_ of the chapter, check out the `interceptors-end` branch, and proceed to the [Upon completion](#upon-completion) section.

#### Following along

Refer to the comments below, corresponding to chapter sections, to guide you through the code changes for _nest cats_ as you proceed through the docs chapter.

Read through the _Interceptors_ chapter until you get to the _Aspect interception_ section, then return here.

#### Aspect interception section - creating a logging interceptor

When you get to the [Aspect interception section of the docs](https://docs.nestjs.com/interceptors#aspect-interception), go ahead and create the `logging.interceptor.ts` file as described. As usual, we'll first create `src/common/interceptors`, and place the file in that folder. Your folder structure should now look like:

```
nest-cats
└───src
    └───cats
    │   └───dto
    │   └───interfaces
    └───common
        └───filters
        └───guards
        └───interceptors
        └───middleware
        └───pipes
```

#### Binding interceptors section

Now, go ahead and bind the interceptor to the controller scope as shown at the top of [the _Binding interceptors_ section](https://docs.nestjs.com/interceptors#binding-interceptors). Don't forget to import `UseInterceptors` from `@nestjs/common`, and your custom `LoggingInterceptor` from `src/common/interceptors`.

##### HTTPie requests to test the logging interceptor

Run any of the requests to see the logging interceptor at work (check console output):

_Create a cat_

`http POST :3000/cats name=Fred age:=3 breed='Alley Cat'`

_Query cats_

`http GET :3000/cats`

##### Response Mapping section

When you get to the [Response mapping section of the docs](https://docs.nestjs.com/interceptors#response-mapping), go ahead and create the `src/common/interceptors/transform.interceptor.ts` file as described.

Then bind that to the `CatsController` (this step is not directly shown in the docs). Your `src/cats/cats.controller.ts` file should look like this:

```typescript
...
import { TransformInterceptor } from '../common/interceptors/transform.interceptor';

@Controller('cats')
@UseInterceptors(LoggingInterceptor, TransformInterceptor)
export class CatsController {
...
```

##### HTTPie requests to test the response mapping interceptor

You can test with the standard create and query requests:

_Create a cat_

`http POST :3000/cats name=Fred age:=3 breed='Alley Cat'`

_Query cats_

`http GET :3000/cats`

Notice that with the _create_ request, you now get an empty JSON object (`{}`) body response (previously, we returned a 201 HTTP response, and an empty body). This is because our interceptor is wrapping _every_ response, after it is created, in a literal object. We might want to modify `TransformInterceptor` to avoid this side-effect (this code change is _not_ shown in the docs):

```typescript
...
export class TransformInterceptor<T>
  implements NestInterceptor<T, Response<T>> {
  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ): Observable<Response<T>> {
    return next.handle().pipe(map(data => (data ? { data } : undefined)));
  }
}
...
```

#### Appendix

In the future, we plan to cover exception mapping, stream overriding, and more RxJS operators here.

#### Upon completion

We're done. We've tested our interceptors as we went along.

#### What's next

Next up is the [Custom decorators](custom-decorators) chapter.
