The broker is typically deployed with a single MongoDB Atlas programatic apikey. This apikey is associated with an Atlas project. If you need to manage Atlas clusters which span more than one Atlas project then you have the following options:

1. Register multiple broker instances. This is a lightweight way to support multiple projects. Simple create an Atlas broker instance in your environment named for and along with an apikey for each project.

2. Customize the plans offered by your broker instance. See [Adding apikeys to plans](#add-apikey-to-plan).

Specific platform considerations documented - VMware Tanzu (credhub, VCAP_SERVICES) and Kubernetes (secrets, servicebinding)

## Adding apikeys to plans

Follow these steps to add a new Atlas project & apikey:

1. Create atlas project & apikey
2. Create credhub service instance with apikey with the SAME name as the Atlas project
3. Add a "plan" in whitelist file for each instance_type you want to offer in that project. Call this plan "<Instance_Name>-<CredHub-Service-Instance>
4. Bind this credhub service instance to the broker
5. When you call create-service, pass the plan name
6. Broker will parse out the project name from <plan>=<instance-size>-<cred-hub/project-name>, to look up the right credentials in VCAP_SERVICES - the key in the VCAP_SERVICE env var will be the same as the plan name, which is the special format convention