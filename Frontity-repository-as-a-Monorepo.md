## Frontity repository as a Monorepo

The [official repository of Frontity](https://github.com/frontity/frontity) **is a monorepo** (also called monorepo multipackage or monorepository) managed by [`lerna`](https://github.com/lerna/lerna). This means it contains several NPM packages that can be published individually but are managed as a group.

`lerna` allows you to apply several commands to the packages in the repo. The most interesting one is [`bootstrap`](https://github.com/lerna/lerna/tree/main/commands/bootstrap#readme) which installs all of their dependencies and links any cross-dependencies.

This `lerna bootstrap` command is executed when the command `npm install` is executed from the root.

### Bootstrapping the Monorepo

Doing `npm install` from the root of the project  installs the dependencies defined at [`package.json`](https://github.com/frontity/frontity/blob/dev/package.json). But it also **bootstraps the Monorepo **, which does (among other things):

- `npm install` all dependencies of each package defined at [`lerna.json`](https://github.com/frontity/frontity/blob/dev/lerna.json) (`packages` folder, `projects` folder, ...).
- Symlink together all `lerna` `packages` that are dependencies of each other.

This process means:

- You don't need to do `npm install` individually on any of the inside folders. *The installation of dependencies in all packages of the repo are handled _globally_ by the `npm install` done from the root of `frontity`*.
- The dependencies are installed in a way that are linked to the proper portion of code in the repo. This means that _local changes in the code of a package will be reflected in the project using that package_.

After the `npm install`, **you can use [any project in the `projects` folder](https://github.com/frontity/frontity/wiki/Repository-Structure#the-projects-folder) to check the behaviour of a package (of the [`packages` folder](https://github.com/frontity/frontity/wiki/Repository-Structure#the-packages-folder)) used in the project**, because they will use the linked version of each dependency. If the package you want to check is not a dependency of the example project _you'll have to add it_ to be able to properly check it.





