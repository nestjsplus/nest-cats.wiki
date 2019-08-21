### Controller Chapter

At this point we've used the Nest CLI to generate what's referred to as the "Typescript Starter" template project.

Assuming you want to follow along step by step, if you followed along with the [First steps chapter of the docs](), you can set that folder aside, and switch over to your cloned copy of _Nest Cats_, and continue editing there. Check out the `controllers-start` branch, and continue at the [following along](#following-along) section on this page to begin coding.

If you just want a final version of the project code as of the _end_ of the chapter, check out the `controllers-end` branch, and proceed to the [Upon completion](#upon-completion) section.

#### Following along

As you read [the Controllers chapter of the docs](), feel free to try any of the code samples in the chapter. They generally build on each other. In terms of our _nest cats_ project, what we'll end up with, going into the next chapter, is the routes shown in the [Full resource sample section](https://docs.nestjs.com/controllers#full-resource-sample). That kind of bundles up all of the main concepts of the chapter.

You can add that code (from [Full resource sample section](https://docs.nestjs.com/controllers#full-resource-sample)) yourself, or skip ahead and simply check out the `controllers-end` branch which will reflect those changes.

Either way, continue with [Upon completion](#upon-completion) on this page now.

#### Upon completion

##### HTTPie test routes

Paste these on the command line to test the routes created in this chapter.

`http POST :3000/cats`

`http GET :3000/cats?limit=10`

`http GET :3000/cats/1`

`http PUT :3000/cats/1`

`http DELETE :3000/cats/1`

#### Controller Chapter Appendix

Some chapters will have an appendix to cover little "code branches" that are part of the official docs, but that diverge from the main codeline of _Nest Cats_. We may also, from time to time, cover a few topics in a bit more depth than they're covered in the main docs.

Checkout branch `controllers-end-appendix` to have your code ready to follow along with this appendix.

#### Wildcard Routes

The _Controllers chapter_ described wildcard routes. This `controllers-end-appendix` branch has such a route in `src/cats.controller.ts`. Test it by requesting `cats/abecd`, or feel free to try different combinations of wildcard matching in the route and request.

##### HTTPie query for wildcard route

`http GET :3000/cats/abecd`

#### Status Codes

The _Controllers chapter_ described customizing the HTTP status code. The `controllers-end-appendix` branch has such a route in `src/cats.controller.ts`. Test the route with the request below. Compare it to the response you get for `http POST :3000/cats` (which has default behavior). You may also want to try modifying the controller to return a 204, and note how that affects the response.

##### HTTPie route for status code route

`http POST :3000/cats/2`

#### HTTP Headers

The _Controllers chapter_ described customizing HTTP Headers. This branch has such a route in `src/cats.controller.ts`. Test the route with the request below. You can also try setting other arbitrary headers by modifying the `@Header()` decorator, for example:
`@Header('Vary', 'User-Agent')`

##### HTTPie route for http headers route

`http POST :3000/cats/3`

#### Route Order

The _Controllers chapter_ discusses the significance of route order. To see this in action, comment out the 'wildcard routes' route, and uncomment the second copy of it, labeled 'route order testing'. This effectively moves the wildcard route down below the first route that matches `GET /cats/:id`, which will match routes like `GET /cats/abecd`, mapping the string `'abecd'` to parameter `'id'`.

##### HTTPie route for route order test

Try this both before and after making the route order switch described above.

`http GET :3000/cats/abecd`

As described in the documentation, simply move the wildcard route up higher (revert the comment/uncomment change you just made) to resolve this.

#### Using `@Param()` decorator

The _Controllers chapter_ discusses use of the `@Param()` decorator. There are two flavors: the sample code for the chapter demonstrates picking out an individual parameter using code like `findOne(@Param('id') id: string)`. You can also get back an object containing **all** parameters by omitting the `'id'` token portion of the decorator. This branch has such a route in `src/cats.controller.ts`. Test it with the request below. Note that `params` is an object with properties corresponding to each parameter, as indicated by the tokens in the route's `@Get()` decorator.

##### HTTPie route for `@Param()` decorator

`http GET :3000/cats/params/1/2`

#### Library-specific approach

The _Controllers chapter_ points out the differences between **standard** and **library-specific** responses. This branch has examples of these in `src/cats.controller.ts`.
`POST /cats/exp` runs the Express-specific version of `POST /cats`.
`GET /cats/exp` runs the Express-specific version of (a route similar to) `GET /cats`.

##### HTTPie routes for library-specific approach

`http POST :3000/cats/exp`
`http GET :3000/cats/exp`

#### Other topics

##### Asynchronicity

We'll explore some details of async route handlers and routes returning observables in future chapters. You'll see in upcoming chapters that we begin to prepare for the asynchronous operations that typically happen in the service layer (e.g., database requests, network API calls, etc.) by making our route handlers asynchronous with the `async` keyword. The things to recognize now, even if you're not familiar with promises and async/await, are:

1. Routes that use the `async` keyword, if they return a value, should do so in a promise. In the next chapter, the `findAll()` route is such an example, and it looks like:

```typescript
  @Get()
  async findAll(): Promise<Cat[]> {
    return this.catsService.findAll();
  }
```

Note the `Promise<Cat[]>` syntax. This indicates that the route is asynchronous, and returns a Promise that, when resolved, is an array of elements of type `Cat`.

2. Nest automatically takes care of resolving the asynchronous result (the Promise), and returns the resolved value to the HTTP client.

As a result, the syntax shown above is **all you need to do** to call asynchronous services in Nest. This is considerably simpler than what you would typically do in a native Node/Express app.

##### Scopes

Scopes are a more advanced topic that deal with statefulness of your connections and services. As of now, I don't have any specific exercises to cover scopes, but hope to add some in the future.

##### DTO's

Data transfer objects (DTOs) seem like mostly overhead in this chapter. They seem like a somewhat complicated way to provide type safety. In the pipes chapter, we'll see how they can be combined with decorators, pipes and exception filters to perform powerful validations.

#### Bonus topics

##### Nest CLI and Good Code Structure

In _First steps_, you used the Nest CLI to scaffold a new app with something like `nest new cats-companion`. You can also use the CLI to **add** components to an **existing** project. Let's take a closer look.

Using the CLI to add components is handy because it:

1. generates a folder structure that organizes components in an orderly, standard fashion
2. generates test files for components
3. wires components together in a default way

For example, let's say you're a dog lover. Try this. At the OS command line (while in your project top level folder), run
`nest generate controller dogs`

You'll notice that this does the following:

1. creates the folder `src/dogs`
2. adds a template for a dogs controller in `src/dogs/dogs.controller.ts`
3. adds a template for a dogs unit test in `src/dogs/dogs.controller.spec.ts`
4. imports the generated `DogsController` class into the default app module (`src/app.module.ts`).
5. sets a route prefix of 'dogs' in the DogsController

Notice also that the controller class name - `DogsController` is made by title casing the name of the component you gave to the CLI ('dogs'), and appending 'Controller'.

We'll use the CLI in later chapters and see that it can simplify our lives by both generating boilerplate for us, as well as helping promote good file organization principals.

One take-away principal to notice now is that our dogs-related code is in its own folder. So going into the next chapter, the branch we'll start with will use this to organize the cats code a little better (notice the `cats` folder when you get there). We'll try to follow the best practice code organization promoted by the CLI and the official Nest examples as we move forward.

##### Nest CLI shorthand

Going forward, we'll use shorthand notation for the CLI. So `nest generate controller dogs` will become `nest g co dogs`. See [Nest CLI](https://docs.nestjs.com/cli/overview) for full documentation of the CLI.

#### What's next

Next up is the [Providers](providers) chapter.
