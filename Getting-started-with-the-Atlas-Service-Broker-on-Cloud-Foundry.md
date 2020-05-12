# Getting started with the Atlas Service Broker on Cloud Foundry

1. Installing the service broker app

By default, the broker will only listen on localhost (127.0.0.1) and port 4000.
Use the `set-env` command to update this for Cloud Foundry defaults (port 8080).

```
 cf push mongodb-atlas --docker-image quay.io/mongodb/mongodb-atlas-service-broker:latest --no-start
 cf set-env mongodb-atlas BROKER_HOST 0.0.0.0
 cf set-env mongodb-atlas BROKER_PORT 8080
 cf start mongodb-atlas
```
2. Register the app as a real service broker

For this step, you need a MongoDB Atlas apikey. Create one at http://cloud.mongodb.com.
Create an apikey and then note the PUBLIC_KEY, PRIVATE_KEY. You will also need the PROJECT_ID of an Atlas project to host the clusters deployed by this registration of the broker.

Use these to register an instance of the broker to use these credentials. 

_NOTE_ You can have multiple brokers registered all pointing back to the same app deployed in step 1

```
 cf create-service-broker mongodb-atlas '<PUBLIC_KEY>@<PROJECT_ID>' '<PRIVATE_KEY>' http://mongodb-atlas.apps.berkeley.cf-app.com 
```

3. Enable service access.

Run the `cf service-access` command to inspect all the services now available through your Atlas broker. There are services mapping to each of the cloud providers (AWS, GCP, Azure) on which Atlas will deploy your MongoDB clusters. Here, we'll enable access to the Azure plans. Once done, you can inspect the available plans in the marketplace.

```
cf enable-service-access mongodb-atlas-azure
cf marketplace
Getting services from marketplace in org mongodb-testing / space jason as admin...
OK

service               plans                                          description                          broker
mongodb-atlas-azure   M10, M20, M30, M40, M50, M200, M60, M80, M90   Atlas cluster hosted on "AZURE"      mongodb-atlas
```
4. Create an Atlas cluster

