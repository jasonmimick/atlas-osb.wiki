Create atlas project & apikey
Create credhub service instance with apikey with the SAME name as the Atlas project
Add a "plan" in whitelist file for each instance_type you want to offer in that project. Call this plan "<Instance_Name>-<CredHub-Service-Instance>
Bind this credhub service instance to the broker
When you call create-service, pass the plan name
Broker will parse out the project name from <plan>=<instance-size>-<cred-hub/project-name>, to look up the right credentials in VCAP_SERVICES - the key in the VCAP_SERVICE env var will be the same as the plan name, which is the special format convention