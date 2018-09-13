# Introduction

*NOTE: This guide is a WIP and this alpha version of QMethod requires significantly more involvement that has been laid out here to fully deploy.

This article is based upon [this guide](https://devcenter.heroku.com/articles/mean-apps-restful-api#create-a-restful-api-server-with-node-js-and-express) and the following method is only applicable to deploloyment on Heroku. 

In the final version of QMethod, there may be a less hands on approach to deploying/initialising a QMethod Heroku App entirely through the browser. 

# Prerequisites

First you will need to create a Heroku account, install `git`, `heroku-cli` and the MongoDB Compass application onto your local machine. Heroku provides an installation package that does this for you. Please follow the following guides on how to do so:

[Signup for Heroku](https://signup.heroku.com/)

[Download and install Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

[Download and install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

[Download and install MongoDB Compass](https://www.mongodb.com/download-center#compass)

# Instructions to deploy QMethod App to Heroku

## Creating Git Directory

Open a new command line window (or terminal) and `cd` into a directory to temporarily hold the files for your QMethod app. Then run `git clone -b deploy-test https://github.com/CITS3200GroupD/QMethod.git`

*ALPHA: The following link is only accurate for alpha version

```
cd <path/to/your/directory>
git clone -b deploy-test https://github.com/CITS3200GroupD/QMethod.git
Cloning into 'QMethod'...
remote: Counting objects: 2302, done.
remote: Compressing objects: 100% (427/427), done.
remote: Total 2302 (delta 324), reused 177 (delta 32), pack-reused 1828
Receiving objects: 100% (2302/2302), 2.11 MiB | 1.19 MiB/s, done.
Resolving deltas: 100% (890/890), done.
Checking out files: 100% (76/76), done.
```

Now `cd QMethod` into the newly created QMethod folder for the next step.

```
path/to/dir> cd QMethod
path/to/dir/QMethod>
```

## Setting up Heroku CLI


If you have not already, [sign up for a heroku account](https://signup.heroku.com/) and [install the heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install). Then, in the samw command line interface window you are already in, enter `heroku --version` to verify that you have `heroku-cli` installed.

```
heroku --version
heroku/7.0.0 (darwin-x64) node-v8.0.0
```

Next, enter `heroku login` and you will be prompted for your heroku account details.

```
heroku login
Enter your Heroku credentials.
Email: adam@example.com
Password (typing will be hidden):
Authentication successful.
```
(The CLI saves your email address and an API token to ~/.netrc for future use. For more information, see Heroku CLI Authentication.)

Now ensuring that your terminal window is open in the same path as the directory holding the QMethod source files, run `heroku create <APP NAME>`. (Replace APP NAME with the desired name of your application (will appera in url)). 

You can use `git remote -v` to verify that this has been completed successfully.

```
heroku create qmethod-test1app
Creating app... done, ⬢ thawing-inlet-61413
https://thawing-inlet-61413.herokuapp.com/ | https://git.heroku.com/qmethod-test1app.git
git remote -v
heroku  https://git.heroku.com/qmethod-test1app.git (fetch)
heroku  https://git.heroku.com/qmethod-test1app.git (push)
```
We are now almost done with the setup for Heroku, and all we have to do is call `git push heroku deploy-test:master` to setup the front-end application. *ALPHA: This command is different for the release version.

If you do so you notice that the application will install and load as expected at first glance, however this will result in an error as we have yet to configure the remote mongoDB Database.

Thus before we push the files to Heroku we should create a remote database and link this to our heroku application.

## Setting up your database

We will be hosting the data from our survey on a seperate remote host. This can be done either through MongoDB Atlas or mLab.

### Mongo Atlas



## Back to Heroku

Now that our database has been fully setup, including a compass client for monitoring and viewing raw database data, we can now link our application to the mongoDB database.

*ALPHA: 

`heroku config:set PROD_MONGODB=mongodb://<info from above>`

heroku addons:create mongolab

# Custom Domain Names

https://devcenter.heroku.com/articles/custom-domains

By default, a Heroku app is available at its Heroku domain, which has the form [name of app].herokuapp.com. For example, an app named serene-example-4269 is hosted at serene-example-4269.herokuapp.com.

To make your app available at a non-Heroku domain (for example, www.yourcustomdomain.com), you add a custom domain to it.

You can add custom domains to any Heroku app for free (however the domain name itself will have to be paid for). For security purposes, you must verify your Heroku account to add domains to apps.

Heroku does not provide a domain registration service (for registering a custom domain name) or a DNS provider service (for hosting the DNS servers that point your custom domain name to your app).