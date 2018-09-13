# Introduction

*NOTE: This guide is a WIP and this alpha version of QMethod requires significantly more involvement that has been laid out here to fully deploy.

This article is based upon [this guide](https://devcenter.heroku.com/articles/mean-apps-restful-api#create-a-restful-api-server-with-node-js-and-express) and the following method is only applicable to deploloyment on Heroku. 

In the final version of QMethod, there may be a less hands on approach to deploying/initialising a QMethod Heroku App entirely through the browser. 

# Prerequisites

First you will need to install `git`, `heroku-cli` and the MongoDB Compass application onto your local machine. Heroku provides an installation package that does this for you. Please follow the following guides on how to do so:

https://devcenter.heroku.com/articles/heroku-cli#download-and-install

https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

# Instructions to deploy QMethod App to Heroku

## Creating Git Directory

Open a new command line and `cd` into a directory to temporarily hold the files for your QMethod app.

*ALPHA: The following link is only accurate for alpha version

```
cd <path/to/your/directory>
git clone -b deploy-test https://github.com/CITS3200GroupD/QMethod.git
``` 

## Setting up Heroku CLI


## Setting up your database

We will be hosting the data from our survey on a seperate remote host. This can be done either through MongoDB Atlas or mLab.

### Mongo Atlas

## Back to Heroku

*ALPHA: 

`heroku config:set PROD_MONGODB=mongodb://<info from above>`

heroku addons:create mongolab

# Custom Domain Names

https://devcenter.heroku.com/articles/custom-domains

By default, a Heroku app is available at its Heroku domain, which has the form [name of app].herokuapp.com. For example, an app named serene-example-4269 is hosted at serene-example-4269.herokuapp.com.

To make your app available at a non-Heroku domain (for example, www.yourcustomdomain.com), you add a custom domain to it.

You can add custom domains to any Heroku app for free (however the domain name itself will have to be paid for). For security purposes, you must verify your Heroku account to add domains to apps.

Heroku does not provide a domain registration service (for registering a custom domain name) or a DNS provider service (for hosting the DNS servers that point your custom domain name to your app).