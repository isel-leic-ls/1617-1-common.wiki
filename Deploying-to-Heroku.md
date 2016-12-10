# Deploying to Heroku:

1. Create an [Heroku](https://www.heroku.com) free account. Heroku is an example of a Platform-as-a-Service (PaaS) provider.

1. Follow the [Getting Started with Java on Heroku](https://devcenter.heroku.com/articles/getting-started-with-java#introduction) instructions, with the following differences:

  * On the "Introduction" step, there is no need to install Maven 3. We will be using a Gradle based build process instead.
  * On the "Prepare the app" step, use the [https://github.com/isel-leic-ls/1617-1-common](https://github.com/isel-leic-ls/1617-1-common.git) repository, instead of the [https://github.com/heroku/java-getting-started](https://github.com/heroku/java-getting-started).

  * On the "Deploy the app" step, 
    * Define an explicit name when creating the application on Heroku - e.g. `heroku create s1617-1-LI41N-G00`
    * The output of the `git push heroku master` command will be different, since we are using an alternative build process based on Gradle instead of on Maven.

 * On the "Define a Procfile" step, use the one already defined on the repository.

1. Commit your local changes and push to the `heroku` remote. Test the new application.


## Notes

* The used build process is based on Gradle and not on Maven.

* The Gradle build file uses the `application` plugin to create an _installation_.

* The `Procfile` is using a shell script created by application installation.
