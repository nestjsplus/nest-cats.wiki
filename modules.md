### Modules Chapter

With this chapter, if you want to follow along, check out the `modules-start` branch and go the [following along](#following-along) section.

If you just want a final version of the project as of the _end_ of the chapter, check out the `modules-end` branch, and proceed to the [Upon completion](#upon-completion) section.

#### Following along

I recommend creating the module with the CLI.

If you started out on the `modules-start` branch, run the CLI command as shown in the [Feature modules section](). Because we've been following good naming conventions (putting our cats-related code in the `src/cats` folder, Nest will do the smart thing and put our new cats module right there).

As shown in the docs, use the CLI as follows to generate the module:
`nest g mo cats`

What it won't do, since we are creating the module _after_ we already have created a service and controller class in the previous chapter, is register the metadata for these classes in the module*. We'll need to do that manually. Here, you can make sure the `src/cats/cats.module.ts` file looks like the code shown [in the docs, here](https://docs.nestjs.com/modules#feature-modules).

Also, since we have moved the `CatsController` and `CatsService` out of the `AppModule` and into their own `CatsModule`, we need to make adjustments to the `AppModule`. Make sure it looks like the code shown [in the docs, here](https://docs.nestjs.com/modules#feature-modules).

\* For future reference, if you *first* create a module, then add services, controllers, etc., Nest will automatically "wire them together" with the appropriate ES6 imports and Nest Module imports.

The rest of the chapter illustrates a number of points, but does not contribute code to "cats mainlne".

#### Upon Completion

We've mainly just added some module structure in this chapter.  You can now test the app with the same REST API requests we used earlier (see below).  As before, make sure the app is running with `npm run start` or `npm run start:dev` (recommended).

##### HTTPie routes for testing

Use the following HTTPie queries to verify that the app still functions now that we've organized the cats-related features into their own module.

_Create a cat_
`http POST :3000/cats name=Fred age:=3 breed='Alley Cat'`

_Get cats_
`http GET :3000/cats`

#### Advanced Features

This chapter explores some advanced features, particularly _Dynamic Modules_. We'll cover those in greater detail in a subsequent chapter/guide section.

#### What's next

Next up is the [Middleware]() chapter.
