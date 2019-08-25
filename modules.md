### Modules Chapter

With this chapter, if you want to follow along, check out the `modules-start` branch and go to the [following along](#following-along) section.

If you just want a final version of the project as of the _end_ of the chapter, check out the `modules-end` branch, and proceed to the [Upon completion](#upon-completion) section.

#### Following along

The main point of the chapter is to learn to create modules. I recommend creating the `cats` module with the CLI, as described [here in the docs](https://docs.nestjs.com/modules#feature-modules) to get a feeling for how it works. Here's how.

#### Feature modules

If you started out on the `modules-start` branch, run the CLI command as shown in the [Feature modules section](https://docs.nestjs.com/modules#feature-modules). Because we've been following good naming conventions (putting our cats-related code in the `src/cats` folder), Nest will _do the smart thing and put our new cats module right in that folder!_

As shown in the docs, use the CLI as follows to generate the module:
`nest g mo cats`

What this CLI method _won't_ do, since we are creating the `Cats` module _after_ we already have created service and controller classes (in the previous chapter), is register the metadata for these _already-existing_ classes in the module\*. We'll need to do that manually. To do that, make sure the `src/cats/cats.module.ts` file looks like the code shown [in the docs, here](https://docs.nestjs.com/modules#feature-modules).

\*For future reference, if you _first_ create a module, then add services, controllers, etc., Nest will automatically "wire them together" with the appropriate ES6 imports and Nest Module imports.

On the other hand, note that the CLI method _did_, in fact, import the brand new `Cats` module into the root module (`AppModule`) in `src/app.module.ts`. :heart_eyes:

The rest of the chapter illustrates a number of points, but does not contribute code to "nest cats mainlne". You should read through those sections, and then return here when you're done.

#### Upon Completion

We've mainly just added some module structure in this chapter. You can now test the app with the same REST API requests we used earlier (see below). As before, make sure the app is running with `npm run start` or `npm run start:dev` (recommended).

##### HTTPie routes for testing

Use the following HTTPie queries to verify that the app still functions now that we've organized the cats-related features into their own module.

_Create a cat_

`http POST :3000/cats name=Fred age:=3 breed='Alley Cat'`

_Get cats_

`http GET :3000/cats`

#### Advanced Features

This chapter explores some advanced features, particularly _Dynamic Modules_. We'll cover those in greater detail in a subsequent chapter/guide section.

#### What's next

Next up is the [Middleware](middleware) chapter.
