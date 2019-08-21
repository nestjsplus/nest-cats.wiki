#### Authentication Chapter.

Unlike some of the other documentation chapters, [the Authentication chapter of the docs](https://docs.nestjs.com/techniques/authentication) is meant to stand on its own as a full end-to-end implementation. We're going to tie it in with the _Nest Cats_ app we've been building. To do that, we need to make a couple of slight modifications to the code presented in [the Authentication chapter](https://docs.nestjs.com/techniques/authentication), but what we're doing remains highly faithful to the concepts and code documented in the chapter.

One challenge with this is that we don't have a **real** front end. So be prepared, when we get to _actually_ logging in, for rolling up your sleeves a bit to get the testing to work properly. Don't worry, we can get through this! I just want you to know that the water there is slightly turbulent :)

So, proceed along with the chapter until you get to the [Login route](https://docs.nestjs.com/techniques/authentication#login-route) section, then return here.

Our folder structure should now look like this:

```
nest-cats
└───src
    └───auth
    └───cats
    │   └───dto
    │   └───interfaces
    └───common
    |   └───decorators
    |   └───filters
    |   └───guards
    |   └───helpers
    |   └───interceptors
    |   └───middleware
    |   └───pipes
    └───users
```

##### Login route

Now paste the code for the login route from [the docs, here](https://docs.nestjs.com/techniques/authentication#login-route) into `src/app.controller.ts`

Now continue with the steps in the next two sections of the docs: [JWT functionality section](https://docs.nestjs.com/techniques/authentication#jwt-functionality) and [Implementing Passport JWT](https://docs.nestjs.com/techniques/authentication#implementing-passport-jwt).

When you get to the end of the [Implementing Passport JWT](https://docs.nestjs.com/techniques/authentication#implementing-passport-jwt), you can test the login functionality with HTTPie:

##### HTTPie requests to test login functionality

_login attempt_
`http POST :3000/api/login username=john password=changeme`

This should return an access_token with a JWT as the value. Hooray! We're making great progress!

##### Implement protected route and JWT strategy guards section

When you get to [Implement protected route and JWT strategy guards](https://docs.nestjs.com/techniques/authentication#implement-protected-route-and-jwt-strategy-guards), return here as we'll implement these features on our `CatsController` instead of in the `AppController` as shown in the docs.

Open up `src/cats/cats.controller.ts` and:

1. Add this line to the imports
   `import { AuthGuard } from '@nestjs/passport';`
2. Add the JWT auth guard to the `create()` route. It should look like the following. We haven't quite tied together our `@Roles()` guard yet, so we'll leave that commented out for the moment.

```typescript
...
  @Post()
  @UseGuards(AuthGuard('jwt'))
  // @Roles('admin')
  @UsePipes(ValidationPipe)
  async create(@Body() createCatDto: CreateCatDto) {
    console.log('running create()');
    this.catsService.create(createCatDto);
  }
...
```

##### Testing authentication

Let's make one minor adjustment to the JWT settings to make life a little easier while testing. The docs show setting the expiration at `60s` to demonstrate automatic handling of expired tokens. You can experiment with this to see how it works as described in the documentation. Once you're happy with that, I recommend you change it to `60m` so that it doesn't time out while we're testing our integrated app here.

Change `src/auth/auth.module.ts` to look like this:

```typescript
import { Module } from '@nestjs/common';
import { AuthService } from './auth.service';
import { LocalStrategy } from './local.strategy';
import { JwtStrategy } from './jwt.strategy';
import { UsersModule } from '../users/users.module';
import { PassportModule } from '@nestjs/passport';
import { JwtModule } from '@nestjs/jwt';
import { jwtConstants } from './constants';

@Module({
  imports: [
    UsersModule,
    PassportModule,
    JwtModule.register({
      secret: jwtConstants.secret,
      signOptions: { expiresIn: '60m' },
    }),
  ],
  providers: [AuthService, LocalStrategy, JwtStrategy],
  exports: [AuthService],
})
export class AuthModule {}
```

##### HTTPie routes for testing

_Logging in (getting a valid JWT)_
With HTTPie, you can run:
`http POST :3000/api/login username=john password=changeme`

You'll need to capture the JWT, which is returned as the value of the `access_token` property of the response to the above request.

_Adding a cat (accessing a protected route)_
**Note: I had some difficulty with HTTPie sending a bearer token**, though perhaps you'll have better luck here than I did. Instead, I'm using [Curl](https://github.com/curl/curl) below. Even this is admittedly a bit tricky (mainly, dealing with long, wrapped strings on a command line), and you may want to explore other options, like [Postman](https://www.getpostman.com/). Postman makes it very easy to copy and paste a bearer token, and do other advanced things with your request. See [how to use Postman for this step, below](#using-postman-to-access-protected-routes) if you're interested.

##### Using Curl to access protected routes

In the line below, substitute your access_token from the login query for `<your-token-here>`. You may want to do this in a text editor, depending on what OS you're using and whether it handles wrapping a long line properly. The access token **does not** have any line breaks, so make sure it is all on one line. Again, you may consider [using Postman](#using-postman-to-access-protected-routes) or another similar tool that handles bearer tokens well for this part of the test.

curl -X POST http://localhost:3000/cats \
-d '{"name": "Fred", "age": 3, "breed": "alley cat"}' \
-H "Content-Type: application/json" \
-H "Authorization: Bearer `<your-token-here>`"

##### Using Postman to access protected routes

Postman lets you easily append a Bearer token to a request. We want to issue a `POST /cats` request with a body containing the new cat. Here are the steps you want to take with Postman:

1. Create a new `POST` request
2. Set the URL to `localhost:3000/cats`
3. Create a **raw** Body object, pasting in the following new cat JSON object:

```json
{ "name": "Fred", "age": 5, "breed": "Alley Cat" }
```

4. Select JSON(application/json) as the type of body. (This adds a `Content-Type: application/json`) header. You can do this manually, or by selecting the Body type as shown in the screen shot below.
   <img>
5. Add the `JWT` (copied from the `access_token` when you did the `POST /api/login` request above). In Postman, go to the Authorization tab, select `Bearer Token` for type, and paste the token in the Token field, as shown in the screen shot below.
   <img>
6. Run the request by clicking on the `Send` button. Also, save the request, which you can run again. If the JWT expires, you can simply run the login route again, as described above, and paste the new token in using the Authorization tab.

##### Adding roles

We're almost done. We're not yet utilizing `Roles` to implement authorization. Let's say we want to limit the _create cat_ function (`POST /cats`) to only users with the `admin` role. We need to do several things to implement this:

1. Uncomment the `@Roles('admin')` guard on the `create` method. It should now look like this

```typescript
```

2. Assign roles to users. In our simplified in-memory implementation, we'll make this change directly to our mock user data in the `UsersService`. In real life, you'll manage this through your Users store. The concepts should be similar, but for ease-of-testing, we'll just modify `UsersService`. Go ahead and open `src/users/users.service.ts` and replace the code with the following:

```typescript
import { Injectable } from '@nestjs/common';

export type User = any;

@Injectable()
export class UsersService {
  private readonly users: User[];

  constructor() {
    this.users = [
      {
        userId: 1,
        username: 'john',
        password: 'changeme',
        roles: ['admin'],
      },
      {
        userId: 2,
        username: 'chris',
        password: 'secret',
        roles: ['user'],
      },
      {
        userId: 3,
        username: 'maria',
        password: 'guess',
        roles: ['user'],
      },
    ];
  }

  async findOne(username: string): Promise<User | undefined> {
    return this.users.find(user => user.username === username);
  }
}
```

##### Testing roles

To test roles, you can try logging in again with each of the different users, capturing the JWT, and attempting to add a cat using their associated token. Only user `'john'` should be able to add a cat. Other users should fail with a `403` error. If you've left the tracing code from the [Cats Enhancements chapter]() in place, you'll also see that the `RolesGuard` correctly reports that these users (e.g., `chris` and `maria`), do not have the required role:

```bash
>> [M:]LoggerMiddleware Request...
>>>> [G:]RolesGuard hasRole: false
>>>>>>>>>> [E:]HttpExceptionFilter Returning HTTP Status Code 403 from /cats
```
