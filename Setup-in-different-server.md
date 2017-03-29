The process of deploying an app built with this boilerplate in a different service is pretty similar to the one with [[Heroku | Setup in Heroku]].

On your deploy script, you just need to make the service run `npm start` to start the server and run `NODE_ENV=production NODE_PATH=. sequelize db:migrate --url=$DATABASE_URL` to run the migrations after the build, where `$DATABASE_URL` is the environment variable with the URL for the database.

Here are the links for some services documentation of how to setup the commands to run a Node application:

- [AWS Elastic Beanstalk](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html#create_deploy_nodejs_express_update)
- [Microsoft Azure](https://docs.microsoft.com/azure/app-service-web/app-service-web-nodejs-get-started)
- [OpenShift](https://developers.openshift.com/languages/nodejs/getting-started.html)