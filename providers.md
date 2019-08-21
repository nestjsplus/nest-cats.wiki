### Providers Chapter

With this chapter, if you want to follow along, check out the `providers-start` branch continue to the [following along](#following-along) section.

If you just want a final version of the project as of the _end_ of the chapter, check out the `providers-end` branch, and proceed to the [Upon completion](#upon-completion) section.

#### Following along

In this chapter, you should basically follow along with the chapter, editing and adding to the code from the `providers-start` branch.  This is a pretty straightforward chapter. There are a number of code fragments for illustration purposes, but only a few parts that contribute code to our "cats project mainline".  Note the comments below as you proceed through the chapter.

#### Services
In [the Services section of the docs](https://docs.nestjs.com/providers#services), create the `cats.service.ts` file in our newly organized `src/cats` folder (as described at the end of the *Controllers* chapter).

For the `Cat` interface, create a folder in `src/cats` called `interfaces`, and put the code in `src/cats/interfaces/cat.interface.ts`.

For the `CatsController`, rather than completely replacing the contents of the existing file with the code in this section of the docs, update **just** the `POST /cats` and `GET /cats` endpoints, leaving the other endpoints from the previous chapter intact.

#### Provider registration

In the [Provider registration section of the docs](https://docs.nestjs.com/providers#provider-registration), make the update to the `src/app.module.ts` file, as described.

#### Upon completion

You now have a functioning app that calls an injected service provider.  You can either proceed using your code, or if you've run into any issues, you can checkout the `providers-end` branch to get caught up with the code as of the end of this chapter.

You should now be able to test the app with some REST requests.  Make sure the app is running with either `npm run start` or `npm run start:dev`.  I recommend the latter, as it will watch for code changes and recompile automatically as you make changes.

##### HTTPie routes for testing service

If you've [installed HTTPie](), you can now test the routes by pasting the following commands at your OS command prompt.

*Create a cat*

> http POST :3000/cats \\
> name=Fred \\
> age:=3 \\
> breed='Alley Cat'

*Get cats*

`http GET :3000/cats`

#### What's next

Next up is the [Modules]() chapter.