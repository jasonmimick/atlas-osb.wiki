The broker is typically deployed with a single MongoDB Atlas programatic apikey. This apikey is associated with an Atlas project. If you need to manage Atlas clusters which span more than one Atlas project then you have the following options:

1. Register multiple broker instances. This is a lightweight way to support multiple projects. Simple create an Atlas broker instance in your environment named for and along with an apikey for each project.

2. Customize the plans offered by your broker instance. See [Adding apikeys to plans](#add-apikey-to-plan).

Specific platform considerations documented - VMware Tanzu (credhub, VCAP_SERVICES) and Kubernetes (secrets, servicebinding)

## Adding apikeys to plans

Follow these steps to add a new Atlas project & apikey:

(Follow 

If you haven't yet deployed a Cloud Foundry app running the actual broker or created an actual cf service-broker yet, see the [Getting started](https://github.com/jasonmimick/atlas-osb/wiki/Getting-started-with-the-Atlas-Service-Broker-on-Cloud-Foundry) guide for installation of the broker. 

*crib notes*
```bash
cf push atlas-broker --docker-image quay.io/mongodb/mongodb-atlas-service-broker:latest --no-start
cf set-env atlas-broker BROKER_HOST 0.0.0.0
cf set-env atlas-broker BROKER_PORT 8080
cf create-service-broker atlas-broker 'PUBLICKEY@PROJECTID' 'PRIVATEKEY' http://atlas-broker.apps.CF_DOMAIN
```

1. Create atlas project & apikey at cloud.mongodb.com

2. Create credhub service instance which contains a JSON document which describes the Atlas projects and apikey you wish to use with a given instance of the Atlas Service Broker.

Copy the following sample JSON into a file, and save the file. For example, `my-custom-atlas-plans.json`

```json
{
  "broker": {                           
    "public_key": "admin",
    "api_key": "admin"
  },
  "5ea6d37fff972e2d63e7e520": {         
    "public_key": "123456",
    "api_key": "xxxxxxx-4444-4444-bbdd-bbbbbbbbbbbb",
    "display_name": "test"              
  },
  "<ATLAS_PROJECT_ID>": {
    "public_key": "<ATLAS_PUBLIC_APIKEY>"
    "private_key": "<ATLAS_PRIVATE_APIKEY>"
    "display_name": "Blue Team Dev"     
  }
}
```

The `broker` key holds the HTTP Digest auth credentials for the broker, but these will not work for Atlas api calls. Instead for each Atlas project id in the credhub service instance the broker will create a special plan for each Atlas cluster size allowed (through the whitelist file). 

3. Then, you can refer to this file when creating an instance of the CredHub service. This example creates a CredHub service with the `credhub` `default` plan called `atlas-credhub`. The contents of this credential are read from the file created in step 2a. 

```bash
cf create-service credhub default atlas-credhub -c ./my-custom-atlas-plans.json
```

4. Bind this credhub service instance to the broker

```
cf bind-service atlas-broker atlas-credhub

5. When you call create-service, pass the plan name

```
cf create-service my-atlas M10-atlas-project-1-key
```

6. Broker will parse out the project name from <plan>=<instance-size>-<cred-hub/project-name>, to look up the right credentials in VCAP_SERVICES - the key in the VCAP_SERVICE env var will be the same as the plan name, which is the special format convention