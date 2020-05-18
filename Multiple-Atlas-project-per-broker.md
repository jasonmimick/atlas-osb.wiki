The broker is typically deployed with a single MongoDB Atlas programatic apikey. This apikey is associated with an Atlas project. If you need to manage Atlas clusters which span more than one Atlas project then you have the following options:

1. Register multiple broker instances. This is a lightweight way to support multiple projects. Simple create an Atlas broker instance in your environment named for and along with an apikey for each project.

2. Customize the plans offered by your broker instance. See [Adding apikeys to plans](#add-apikey-to-plan).

Specific platform considerations documented - VMware Tanzu (credhub, VCAP_SERVICES) and Kubernetes (secrets, servicebinding)

## Adding apikeys to plans

Follow these steps to add a new Atlas project & apikey:

(Follow the [Getting started](https://github.com/jasonmimick/atlas-osb/wiki/Getting-started-with-the-Atlas-Service-Broker-on-Cloud-Foundry) guide for installation of the broker.

1. Create atlas project & apikey at cloud.mongodb.com

2. Create credhub service instance with apikey with the SAME name as the Atlas project

```
cf create-service atlas-project-1-key credhub
```

3. Add a "plan" in whitelist file for each instance_type you want to offer in that project. Call this plan "<Instance_Name>-<CredHub-Service-Instance>

TODO/ sample file

4. Bind this credhub service instance to the broker

```
cf bind-service mongodb-atlas atlas-project-1-key

5. When you call create-service, pass the plan name

```
cf create-service my-atlas M10-atlas-project-1-key
```

6. Broker will parse out the project name from <plan>=<instance-size>-<cred-hub/project-name>, to look up the right credentials in VCAP_SERVICES - the key in the VCAP_SERVICE env var will be the same as the plan name, which is the special format convention