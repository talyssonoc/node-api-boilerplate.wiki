As stated in [[Folder structure]], the boilerplate follows an architecture inspired by DDD and Clean Architecture. It implies in some patterns and methodologies having to be followed to ensure separation of concerns and make the codebase more maintainable, I'll list of them here and suggest some links in the end with further info of patterns and practices that work well with this architecture.

## Separation of concerns

Separation of concerns is ensured in this codebase in two ways:

1) Separating the source code in [[layers | Folder structure]], each layer with a different responsibility that should be followed;
2) Each layer is also separated by actual _concerns_. When we talk about concerns in software development it's not about functionality, like `controllers` or `models`, but about _concepts_ or _contexts_, like `users`, `logging`, `persistence` and so on.

All the patterns below have direct relation with separation of concerns.

## Operations and use cases

The classes that represent the use cases of your application are called [_operations_](/talyssonoc/node-api-boilerplate/blob/master/src/app/Operation.js) in the codebase, and they should be on the `app` layer. They are instances of [`EventEmitter`](https://nodejs.org/api/events.html), so they emit events for each of the possible outputs of the operation, like `SUCCESS`, `ERROR`, `VALIDATION_ERROR` and the like.

The operations should have no idea about the existence of the `infra` and `interfaces` layer, it should just be a class that receives its dependencies through the constructor (we use [[dependency injection | Dependency injection container]] for that) and have a method that executes the operation emitting events for its outputs. Implementing it like this makes it way easier to test and enabled you to use then in any entry point, just instantiating it in the entry point passing the required data and handling the events. You can see an example of that in the [`UsersController`](/talyssonoc/node-api-boilerplate/blob/master/src/interfaces/http/user/UsersController.js#L32-L44), that uses the [`CreateUser`](/talyssonoc/node-api-boilerplate/blob/master/src/app/user/CreateUser.js) operation, it just takes the data from the requests and handle it to the `CreateUser` instance.

## Repository pattern

Inside the use cases you should also not touch the database directly, it's not the responsibility of the application layer to know how to work with data persistence. So we implement [repositories](https://martinfowler.com/eaaCatalog/repository.html) that handle the persistence internally and inject them on the operations instances.

__Attention for this point__: the repositories __interfaces__ (as in OOP interfaces, __not__ the `interfaces` layer) belongs to the `domain` layer, and their __implementations__ (that effectively talk to the database) belongs to the `infra` layer, but since we don't have interfaces in JavaScript we just implement them on the `infra` layer and inject it with the name of the imaginary interface. An example of that is the `UsersRepository`, we use it in the operations like [`usersRepository`](/talyssonoc/node-api-boilerplate/blob/master/src/app/user/CreateUser.js#L5), but what we are really [__injecting__](/talyssonoc/node-api-boilerplate/blob/master/src/container.js#L44) is the [`SequelizeUsersRepository`](/talyssonoc/node-api-boilerplate/blob/master/src/infra/user/SequelizeUsersRepository.js) that communicates internally with the SQL database. The important point here is that: __The operation doesn't know how the repository works internally, it just knows the `UsersRepository` methods and the parameters it expects__.

The repository implementations should also return something that the `domain` and the `app` layers can have access, so that's why we use mappers for that, that receives stuff from the database and convert it to objects from the `domain` layer. An example of that is the [`SequelizeUserMapper`](/talyssonoc/node-api-boilerplate/blob/master/src/infra/user/SequelizeUserMapper.js), that knows how to convert an record from the `users` table of the database to an instance of the [`User`](/talyssonoc/node-api-boilerplate/blob/master/src/domain/user/User.js) domain class and _vice versa_.

Separating the persistence from the `app` layer like this make it easier to test the `app` layer with different simulated responses from the database, including errors.

## Further info

You can know more about the subjects that we talked about here in the following links:

- [Architecture the Lost Years](https://www.youtube.com/watch?v=WpkDN78P884)
- [Domain-driven design](https://domainlanguage.com/ddd/)
- [FourLayerArchitecture](http://wiki.c2.com/?FourLayerArchitecture)
- [Clean architecture](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html)