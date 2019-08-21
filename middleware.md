### Middleware Chapter

With this chapter, if you want to follow along, check out the `middleware-start` branch and go to the [following along](#following-along) section.

If you just want a final version of the project as of the _end_ of the chapter, check out the `middleware-end` branch, and proceed to the [Upon completion](#upon-completion) section.

#### Following along

**Before adding any code**

To follow a standard folder structure, I recommend you create a top level folder under `src` called `common`. This convention allows you to collect up non-module-specific code that is used across the app. Within `common`, we will create a `middleware` folder, and later, other "common" code. Our folder structure will now look like this:

```
nest-cats
└───src
    └───cats
    │   └───dto
    │   └───interfaces
    └───common
        └───middleware
```

#### Create middleware

Start by adding the class-based middleware. Create `src/common/middleware/logger.middleware.ts` as shown [in the docs, here](https://docs.nestjs.com/middleware).

#### Apply middleware

Next, apply middleware for the entire `CatsController` class to our `GET cats` route, using the example [in the docs, here](https://docs.nestjs.com/middleware#middleware-consumer).

#### Upon completion

You now have middleware defined for the `CatsController` routes. You can either proceed using your code, or if you've run into any issues, you can checkout the `middleware-end` branch to get caught up with the code as of the end of this chapter.

You should now be able to test the app with some REST requests.

##### HTTPie routes for testing middleware

_Create a cat_

> http POST :3000/cats \\
> name=Fred \\
> age:=3 \\
> breed='Alley Cat'

_Get cats_

`http GET :3000/cats`

#### What's next

Next up is the [Exception filters]() chapter.
