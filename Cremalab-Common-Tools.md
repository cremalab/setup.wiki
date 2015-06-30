# Common Tools at Cremalab [WIP]

## Ruby, Rails, Rake, Bundler, and Foreman

**Rails** is an MVC framework for **Ruby**. It includes some helper commands for creating a new project and adding new pieces to it (Models, Views, or Controllers), grouped under the `rails` command. It can also run a development server with `rails server`, or the shorthand `rails s`.

The key configuration file for a Rails project is `config/database.yml`, which is typically _not_ included in repositories. Rails uses a library called ActiveRecord for object-relational mapping, and this file is key to its operation. It defines development, testing, and production database connections for the project.

**Rake** is a Ruby task runner, typically used with Rails. It handles scripted database creation, migration (application of changes to the database) and other set-up tasks. Once the database is correctly configured, `rake db:setup` and `rake db:migrate` will usually take care of creating the database and initial set-up. If database seeds are provided to add required data to the database, `rake db:seed` will add those. This is not always necessary.

Another notable use of Rake is to run tests. `rake test:all` will, as one may expect, run all of a Rails project's tests. [More on testing in Rails](http://guides.rubyonrails.org/testing.html).

**Bundler** is a Ruby program that manages project dependencies, which are defined in a project's **Gemfile**. `bundle install` is a typical first command to run after cloning a Rails project, to ensure that its required gems are present at the necessary versions. `bundle exec` followed by a Ruby command (including `rails`) will run that command in the context of the current bundle, which avoids Gem version conflicts. Consider running any `rake` or `rails` commands in this document with `bundle exec` to prevent problems.

**Foreman** runs applications as defined in a `Procfile`, which you will usually find at the root of the project. Heroku also uses the Procfile, making it convenient to use Foreman to run the development environment, since it uses the same file that defines the production deployment's processes. It is common for the Procfile to define, at a minimum, a web processes, which is the main Rails application, and a worker process, which handles background jobs like sending email or processing jobs off a queue.

Foreman uses a `.env` file to set environment variables for the processes it manages. This is typically not included in repository. This may be used to define things like database credentials or 3rd party API keys. Often this information is in the project's Wiki.

Two common Foreman commands are `foreman start`, which launches the processes defined in the Procfile, and `foreman run`, which runs a command after applying the environment in `.env`.

See: [Heroku docks on Procfiles and Foreman](https://devcenter.heroku.com/articles/procfile)

Putting all this together, in order to run those rake tasks above with the correct environment applied and using the current project's bundled Gems, one would use `foreman run bundle exec rake db:setup` and `foreman run bundle exec rake db:migrate`. Leaving out `foreman run` will likely result in failure due to missing environment variables, and skipping `bundle exec` may (_may_) cause errors related to incorrect Gem versions.  After setting up the database with those commands, `foreman start` would launch the application.

## Services, boot2docker, docker, docker-compose

Rails applications almost always require some external services. These may include things like databases, in-memory stores, remote disk storage (_e.g._ Amazon S3), and a variety of SaaS offerings (analytics, bug reporting, emailers, _et c._)

3rd party services will usually require only the correct credentials to function. These are often hardcoded or provided in the `.env` fileâ€”in the latter case, the values required are often in the GitHub Wiki for the project.

Services that are more integral to the application, like databases, may require a local instance of the service to function properly. The two most common such services at the time of this writing are **Postgresql**, a relation database, and **Redis**, an in-memory datastore that also provides pub/sub functionality and optionally persists data to disk from time-to-time.

These can be run locally directly on one's development machine, but that means (almost) necessarily using a single shared service for all local development projects, and possibly maintaining local DB configuration outside of project repositories. This is a recipe for "works on my machine" and "I can't get this project to connect to my database, but other projects are working".

Enter **Docker**. Docker is a system for managing Linux containers, which you can think of like VMs but lighter-weight and or like Chroot environments but with better separation. As a bonus, there are many official pre-built container images for various services, including Postgresql and Redis, which work just fine with most Rails projects with minimal configuration effort.

We develop on OSX, however, which means Docker won't work on its own. Hence **boot2docker**. Boot2docker creates a Linux virtual machine (in VirtualBox) and starts a Docker server in it. Set a few environment variables _et voilà_, the `docker` command line tool and `docker-compose` multi-container deployment tool work as usual.

This means we can use a simple `docker-compose.yml` file a few lines long to locally deploy the services required for a given project with a single command (`docker-compose up`) in seconds. It's a simple, quick, *reproducable* way to prepare to run a project locally.

Instructions for getting going from `git clone` through `foreman start`, including the commands to start any required services with `docker-compose`, *should* be included in a project's `README.md`.

## Useful greps

From the root of a Rails project
* `grep -R 'ENV\[' * | sort | uniq` will give you a list of ENV vars the application uses, and eliminates some (**not** all) duplicate entries. Not all of them will be relevant, especially in 3rd party code.
* `grep -R 'task :' lib/tasks` provides a (probably?) complete list of custom rake tasks for the application.