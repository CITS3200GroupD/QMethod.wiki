# Introduction

*NOTE: This guide is a WIP and this alpha version of QMethod requires significantly more involvement that has been laid out here to fully deploy.

This article is based upon [this guide](https://devcenter.heroku.com/articles/mean-apps-restful-api#create-a-restful-api-server-with-node-js-and-express) and the following method is only applicable to deploloyment on Heroku. 

In the final version of QMethod, there may be a less hands on approach to deploying/initialising a QMethod Heroku App entirely through the browser. 

# Prerequisites

First you will need to create a Heroku account, install `git`, `heroku-cli` and the MongoDB Compass application onto your local machine. Heroku provides an installation package that does this for you. Please follow the following guides on how to do so:

[Signup for Heroku](https://signup.heroku.com/)

[Signup for MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

[Download and install MongoDB Compass](https://www.mongodb.com/download-center#compass)

# Instructions to deploy QMethod App to Heroku

First, click this button.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/CITS3200GroupD/QMethod/tree/deploy-test&env[MONGODB_URI]=blank)

Notice that the application will install and load as expected at first glance, however this will result in an error as we have yet to configure the remote mongoDB Database.

Thus before we push the files to Heroku we should create a remote database and link this to our heroku application.

## Setting up your database

We will be hosting the data from our survey on a seperate remote host. This can be done either through MongoDB Atlas or mLab.

### Mongo Atlas

First, go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) and sign up for a free account. MongoDB Atlas is a Database as a Service provider that provides encrypted remote mongoDB instances, which we will use to store the survey recipient data, with free and paid tiers of service. MongoDB Atlas clusters make use of the General Purpose SSD (gp2) EBS volumes, with [AES-256 encryption.](https://www.mongodb.com/blog/post/secure-your-mongodb-database-on-the-aws-cloud). All communication to and from the server is also encrypted from MOTM attacks through the use of TLS/SSL socket security.

![Creating a new account](https://i.imgur.com/6jC2pHD.png)

Next, select your server provider. It is recommended that you select the free AWS service tier (M0) with 512MB of storage. (This is in fact approximately enough for at least ~250,000 survey responses and thus should be sufficient even for live deployment.)

![Select Server Provider](https://i.imgur.com/McYtkmE.png)

Now, after your cluster has finished initialising, go to the Security > MongoDB Users Tab and add a new user.

![Add a new user](https://i.imgur.com/CrXmRly.png)

Enter a username (such as admin) and a password. This will be used by the application itself in a driver to access your database. Ensure that Read and Write access is checked. Please remember and copy down this password and save it for later, as you will need this information later.

![Fields](https://i.imgur.com/DsXqv84.png)

![Users](https://i.imgur.com/kouPsXd.png)

Now go to the Security > IP Whitelist tab, and add a new IP Address.

![IP WhiteList](https://i.imgur.com/y3Iezbp.png)

You will want to repeat this process twice, as you will need to allow access firstly from your own IP address, as well as any IP address (for now). This is because the free version of the Heroku application uses a dynamic IP address which changes from time to time, whilst paid tiers of Heroku allow for a fixed static IP, which we can later add to the whitelist (whilst removing the 0.0.0.0/10 entry) for better security later on.

![New IP](https://i.imgur.com/pJEcNua.png)

![IP Address List](https://i.imgur.com/RqwAi85.png)

Now, go back to the Clusters > Overview page and click connect.

![Connect](https://i.imgur.com/xWyh0Na.png)

First, we want to setup our MongoDB Compass application on our local machine, which will allow us to monitor, export and import raw database data. If you have not already installed Compass, please do so. 

![Compass](https://i.imgur.com/YISX3sN.png)

![Compass](https://i.imgur.com/mKFm80h.png)

Copy the string that is created and open mongoDB Compass application on your local machine. You will be prompted and then you will see the connect to server form. Input the password you saved from earlier when creating the admin database user and connect.

![Compass Input](https://i.imgur.com/kVaydQa.png)

For now the database will be empty, but the application will fill it with the relevant survey data.

![Database](https://i.imgur.com/WAJxJOW.png)

Go back to your web browser, to the clusters > overview page and connect once again.

![overview](https://i.imgur.com/xWyh0Na.png)

![driver](https://i.imgur.com/RPI6voK.png)

We will now need to generate the string for our application's mongoDB driver. 

![Driver2](https://i.imgur.com/EcCZ8NC.png)

Copy this string to your clipboard. We will now be going back to our Heroku CLI terminal window and inputting this to link our database to our heroku application.

## Back to Heroku

Now that our database has been fully setup, including a compass client for monitoring and viewing raw database data, we can now link our application to the mongoDB database.

*ALPHA:
 
`heroku config:set MONGODB_URI=mongodb://<link you copied from above>`

Now that the database has been linked, we can run `git push heroku deploy-test:master`. This will push the files to Heroku and deploy the application at the given URL. Open the URL in your browser. It may take some time to load as the server has to "wake up" first (free Heroku apps go to sleep after 30 minutes).

# Custom Domain Names

https://devcenter.heroku.com/articles/custom-domains

By default, a Heroku app is available at its Heroku domain, which has the form [name of app].herokuapp.com. For example, an app named serene-example-4269 is hosted at serene-example-4269.herokuapp.com.

To make your app available at a non-Heroku domain (for example, www.yourcustomdomain.com), you add a custom domain to it.

You can add custom domains to any Heroku app for free (however the domain name itself will have to be paid for). For security purposes, you must verify your Heroku account to add domains to apps.

Heroku does not provide a domain registration service (for registering a custom domain name) or a DNS provider service (for hosting the DNS servers that point your custom domain name to your app).

# Exporting Raw JSON data from Database

Compass allows you to export and import raw database information as a json. This may be useful to store data on your local machine instead of a remote instance.

![Export](https://i.imgur.com/f2fdLLi.png)