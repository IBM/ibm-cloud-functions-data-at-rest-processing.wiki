# Short Name

Run Serverless Functions on data at rest with Stock Market data

# Short Description

Data at rest processing by running Serverless Cron jobs

# Offering Type

Cloud

# Author

Anthony Amanse

# Code

* https://github.com/IBM/ibm-cloud-functions-data-at-rest-processing

# Demo

* (to be uploaded)

# Video

# Summary

Serverless brings a lot of benefits for developers and their customer's needs. It gives developers more time to spend on programming their application and once that is done, they wouldn't worry about managing a server to put their app on. And with serverless, they don't have to worry about costing them when their app isn't being used; they'll only pay for what they use.

This code pattern demonstrates one of the many use cases of serverless computing. The serverless function is being used for data at rest processing. The front-end only communicates with the database. The user enters the stock's tickers that they want to follow and this is stored in a Cloudant database. Serverless functions are run on a time-based scheduled (cron jobs). A serverless function calls an [external API](https://iextrading.com/developer/) to get market prices of the stocks and news about them that the user followed. 2 more serverless fucntions are invoked from that function. A function that notifies the user of the changes on the market prices on the stocks with the option to choose a threshold. The user is notified via Slack or an SMS which is using Twilio API. The other function feeds the news to Watson Natural Language Understanding to get sentiments and emotions found in the news articles. The results are stored in the Cloudant database so that the user can see it in the front-end.

# Description

The application demonstrates an IBM Cloud Functions (based on Apache OpenWhisk) that does Cron Jobs with data at rest in a Cloudant database. The use case demonstrates how actions work with data services and execute logic at specific times in the Cron job configuration.

One function, or action, is triggered by an event (in this use case, Cron triggers). This action gets data from the database and gets the news and stock market data of the companies from an external API (IEX API). The action invokes 2 more functions. One function passes the news to Watson Natural Language Understanding to get its sentiments and emotions found in the article. The other function notifies the user of the recent change of price in either SMS (Twilio) and/or Slack.

When the reader has completed this Code Pattern, they will understand how to:

* Create and Deploy Cloud Functions
* Trigger Cloud Functions using Cron in Alarm Trigger
* Use Watson NLU in a Cloud Function
* Process data at rest using serverless

![](https://github.com/AnthonyAmanse/ibm-cloud-functions-data-at-rest-processing/raw/master/docs/architecture.png)

## Flow

1. The user enters the Stock ticker he wants to follow.
2. The Alarm Trigger is set on a time-based schedule using cron. It will invoke the action `get-stocks-data` on that time set.
3. The `get-stocks-data` action gets the Stock tickers in the Cloudant and use an external API to get market prices and news about the company.
4. The `get-stocks-data` invokes 2 more actions: the `notify` and `send-to-nlu` actions.
5. The `notify` action sends notification about market changes to the user via SMS or Slack notification.
6. The `send-to-nlu` action sends the news to Watson Natural Language Understanding to get its sentiments and emotions.
7. The sentiments and emotions are stored in the database so it can be viewed by the user.

# Included components

* [IBM Cloud Functions](https://console.ng.bluemix.net/openwhisk) (powered by Apache OpenWhisk): Execute code on demand in a highly scalable, serverless environment.
* [Cloudant](https://console.ng.bluemix.net/catalog/services/cloudant-nosql-db): A fully managed data layer designed for modern web and mobile applications that leverages a flexible JSON schema.
* [Watson Natural Language Understanding](https://www.ibm.com/watson/services/natural-language-understanding/): An IBM Cloud service that can analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.
* [Twilio](https://console.bluemix.net/catalog/services/twilio-programmable-sms): Integrate voice, messaging, and VoIP into your web and mobile apps.

## Featured technologies

* [Serverless](https://www.ibm.com/cloud-computing/bluemix/openwhisk): An event-action platform that allows you to execute code in response to an event.
* [Node.js](https://nodejs.org/): An open-source JavaScript run-time environment for executing server-side JavaScript code.

# Announcement

Based on my personal experience with serverless, the time saved in not configuring an application’s back-end infrastructure is always beneficial to developers. I get to spend more time focusing on the code rather than managing the infrastructure. A serverless computing platform, despite the name, is actually still using servers to execute your functions. But you don’t have to worry about paying for idle time, because your functions are run only by events or run directly through REST APIs.

One drawback I see in serverless is a cold start for functions. You experience this cold start the first time you run your function or when your function wasn’t run for a long time. Although can remedy this situation by using a cron job to warm up your serverless functions, there are times when you might want to consider using a server for your application.

I created a code pattern titled [“Run serverless functions with image recognition”](https://developer.ibm.com/patterns/run-serverless-functions-with-image-recognition/) that uses a Cloudant database on IBM Cloud and triggers an action (a Cloud Function) based on changes in the database to classify images that are uploaded. It uses a serverless image recognition web app to showcase the serverless implementation. Try it out to see what a serverless implementation looks like for a web app that classify images as soon as you upload them in a database.

Another code pattern titled ["Run Serverless Functions on data at rest with Stock Market data"](https://developer.ibm.com/patterns/run-serverless-on-data-at-rest/) that uses a time-based schedule to execute the serverless functions. This can be called cron jobs. Having serverless cron jobs can be useful to process data at rest like some data in a Cloudant database. The application stores the stocks the user wants to follow in the database. The serverless function is configured to run everyday at a specific time although the user can change this. It's also using Watson Natural Language Understanding to gain sentiments and emotions on the news articles about the stocks the user followed. Also try it out to see how you can implement your own cron jobs using serverless functions.

# Links

* [Apache OpenWhisk](http://openwhisk.incubator.apache.org/): Open source cloud platform that executes functions in response to events at any scale.
* [Node.js Cloudant](https://github.com/cloudant/nodejs-cloudant): Official Cloudant library for Node.js.
* [Watson APIs Node.js SDK](https://github.com/watson-developer-cloud/node-sdk): Node.js client library to use the Watson APIs.
