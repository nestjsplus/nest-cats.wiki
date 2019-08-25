#### Custom decorators chapter

With this chapter, if you want to follow along, check out the `custom-decorators-start` branch and go to the [following along](#following-along) section.

If you just want a final version of the project as of the _end_ of the chapter, check out the `custom-decorators-end` branch, and proceed to the [upon completion](#upon-completion) section.

#### Following along

Refer to the comments below, corresponding to chapter sections, to guide you through the code changes for _nest cats_ as you proceed through the docs chapter.

Read through the _Custom decorators_ chapter until you get to the _Passing data_ section, then return here.

#### Passing data section

When you get to the [Passing data section of the docs](https://docs.nestjs.com/custom-decorators#passing-data), go ahead and create the `user.decorator.ts` file as described. Place this file in `src/common/decorators`.

As with the roles.guard in the Guards chapter, we can create the custom decorator from this chapter, but seeing it in action depends on creating some state on the `request` object that we haven't really dealt with yet. We've created the decorator in anticipation of using it later in our fully integrated auth example.

#### Upon completion

We're done. As mentioned, we can't see the results of our custom user decorator yet.

#### What's next

Next up is the [Cats Enhancements](cats-enhancements) chapter.
