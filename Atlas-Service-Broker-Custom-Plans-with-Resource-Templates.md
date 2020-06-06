# Abstract

Real-world production scenarios require the ability to manage many types of MongoDB Atlas resources, such as projects, db-users, and ip-whitelists along with multiple Atlas credentials (apikeys). 

Since the broker does not support any resources other than clusters, very basic db-user, and only a single apikey, users need to resort to other methods. This makes the broker difficult to use and severely hinders adoption. Removing these limitations opens up a wide variety of use-cases.

We propose adding the ability to manage arbitrary Atlas resources with the broker. This design brings the broker inline with other similar api-automation tools such as Terraform (templates), Kubernetes (yaml, Helm/kustomize), and Cloud Formation (templates). 

The solution leverages the existing Altas api resources and allows users to define a reusable packages of related Atlas resources. Cluster administrators can define their own "marketplace" services and plans consisting of any set of Atlas resources. By 
"marketplace", we specifically mean the open service broker [catalog](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#catalog-management).

For example, consider an "Atlas Enterprise Starter" Package comprised of projects for Dev, Stage, and Prod, along with database clusters, apikeys, db-users, etc. This solution provides a simple way to define such a package in a standards-based and widely-adopted format comprised of json or yaml files and templates. 

# Problem

The Atlas Service Broker (broker) implements the [osbapi](https://github.com/openservicebrokerapi)  and builds a catalog consisting of a set of "services" each with “plans”. There is a service for each Atlas cloud provider (aws, gcp, azure) and then for each of those a plan for each Atlas cluster size (M10, M20, …).  

The broker also only supports a single api key, meaning users are limited to using the broker with existing Atlas projects (and database users, an ip whitelists, etc…).

Customers have requested the broker provide functionality to manage the additional Atlas resources required to actually deploy and manage production applications using Atlas data services. This means, when users request a "cluster" what they really want is some set of Atlas resources - for example, a project, with 1 replica set, with 1 db-user limited to, say, `readWrite` on the `myapp.mydb` namespace. 

# Solution

## Multiple API Key Support

1. The broker will accept a json/yaml object containing authentication credentials. The format for this will be:

```yaml
bindingName: 'Main-Creds'
broker:
  username: 'admin'
  password: 'admin' 
projects:
- public_key: '12345@abcdef'
  api_key: '12345'
  display_name: 'the first key'
  name: 'first-key’
- public_key: '12345@abcdef'
  api_key: '12345'
  display_name: 'the 2nd key'         // name defaults to "the-2nd-key’
orgs:
- public_key: '12345@abcdef'
  api_key: '12345'
  display_name: 'the org 1 key'
```

2. The broker allow:

* Reading keys as a string from the `BROKER_APIKEYS` environment variable 
* Reading path from the `BROKER_APIKEYS` environment variable and then loading from file
* Reading from Cloud Foundry VCAP_SERVICES to support CredHub integration
* Support reading from Kubernetes Secrets
* Future: vault support

1. The broker will allow selection of appropriate apikey during service provisioning based on the [plan metadata](#bookmark=id.95b2px8bzos8) or the --key command line parameter

* Service.Plan names map to template (see below)
* --key = <name> and then lookup in all the projects/orgs for that name

4. Multiple apikey support can be turned off and on.

* An environment flag BROKER_ENABLE_AUTOPLANSFROMPROJECTS
* Default to FALSE
* Requires restart to detect change, so we can turn off that feature (the feature to generate the plans) - if this isn't enabled then allow passing project parameter or just use the default key in the credhub json (edited) 

## Multiple Atlas Resource Support

Providing support for all the myriad of combinations of Atlas resources and arbitrary validation logic is not possible with the current broker "service"/”plan” design. We propose an additional way to define new “services” and “plans” which represent arbitrary Atlas resource objects (object graphs) by leveraging the declarative design of the Atlas API and JSON templates.

For example, a very simple plan to support

* 1 project

* 1 3-node replica set

* 1 ip whitelist

* 1 db user

Would look like the following. Note child objects have references to parent objects; e.g.a Plan refers to it's Service and a Cluster references it's Project.

### Reference Sample Basic Full Example

```yaml
version: v1beta
kind: Service
name: 'My Atlas Service'
description: 'My first Atlas service'
---
version: v1beta
kind: Plan
name: 'My Atlas Plan 1'
description: 'The first plan, called "Plan 1"'
service: [ 'My Atlas Service' ]
---
version: v1beta
kind: Project
name: 'Hello-Atlas-Broker'
plan: 'My Atlas Plan 1'
---
version: v1beta
kind: Cluster
name: 'My Cluster'
project: 'Hello-Atlas-Broker'
clusterType: "REPLICASET",
diskSizeGB: 100,
groupId: {{ .Project.id }},
labels: [],
mongoDBMajorVersion": "4.2",
name: {{ .Cluster.Name }},
numShards: 1,
providerSettings:
  providerName: "AWS",
  instanceSizeName: "M40",
  regionName: "US_EAST_1"
---
version: v1beta
kind: DatabaseUser
name: 'app-db-user'
database: 'appdb'
project: 'Hello-Atlas-Broker'
roles:
- collection: 'collection-1'
  db: 'appdb'
  action: 'readWrite'
---
version: v1beta
kind: IPWhitelist
name: 'sample-ip-whitelist'
ipAddress: 10.10.1.12
project: 'Hello-Atlas-Broker'
```

### Template Requirements:

#### MVP/Beta

* Support json object "values" file and merge into go-template ${var} style replacement

* Support ability to reference runtime-generated properties from parent resources.

For example, a template can create a project and a cluster. Since the Atlas api calls need the groupId from the new project we can use some template syntax to refer, like some function, e.g. ${parent.id} where parent is a reference from any child object to its parent.

* Build a set of common templates as samples and provide JSON schema docs for these. This may allow integration with other 3rd party automation tools.

* Check how to fold bind into this - make sure we connect to the right default database

The broker needs to:

* Reading json template files mounted into the broker runtime at deployment-time
* **TODO** UPDATE THIS - WE"RE USING THE TYPES FROM GO CLIENT, so that defined the json/yaml schema for each resource Json-template are "extended" Atlas resource objects. Extended here, means for all the child resources (“links”) we can embed the data needed to POST each of the child objects into a new “data” node. See sample below. Use go-template “${variable_names}”
* Allow reading apikeys and group/org ids from the "CredHub" multi-apikey support.
* Add metadata to the json template to map into new "services" with “plans” - One plan is like a full project json with the child cluster and ipwhitelist.

#### Template discovery:

The broker should support reading templates directly from Linux environment variables. 

* The broker will scan through all the defined env vars for the prefix "ATLAS_BROKER_TEMPLATE_*". Then attempt to parse the value of the variable as a template.
* Support the above, but instead reading the path to a file mounted into the broker container.
* Support a default directory to load templates from "ATLAS_BROKER_TEMPLATEDIR"
* Support uri-format paths, e.g. [http://my-stuff/my-atlas-template.json](http://my-stuff/my-atlas-template.json) or github
* Include loaded templates with INFO level and also full json payload logging to broker logs (to help debugging).

    * Always reload templates on startup (restart to deploy new templates)



#### Other features:

* Support some kind of ability to define rules which should be applied whenever a user tries to manipulate an object. If we consider each resource as a full json document, then this could be supported with "document validation rules".

For example, 

Something like this, ability to put a function call in the template to call an api endpoint and then a json expression - just like doc validator, mql.

```
call(‘[/groups/byName/{clusterName}](https://docs.atlas.mongodb.com/reference/api/project-get-one-by-name/)’, { "clusterCount" : { “$lte” : 2 } )
```

#### Notes

* We can use user provided service for the cf broker deployment to mount the plans into the broker runtime. For k8s we can just mount configmap
* Need to set env var for finding templates, we should support github/http/s3 urls for the templates too - then customers can use central ci/cd very easy.

#### Open Questions

* Feasibility for code to crawl template and call each endpoint, handling errors. 

* Do we now need a "reconciliation loop" in the broker? - no; because the broker is not an “operator” we aren’t guaranteeing that the state of the object graph for a plan is fixed. But you should be able to run [update service instance](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#updating-a-service-instance)

* How to deal with osb bind call? Need to map the DB User and IP Whitelist resource (maybe others) to the bind [Credential](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#types-of-binding) concept

* Merge in "CredHub" and muti-apikey property files into template for Org Ids


### Atlas Service Broker Resource Template Specifications

The following types are supported for loading from multiple or a single yaml or json objects.

Note these types are derived from the following specifications:

* [Open Service Broker API](https://github.com/openservicebrokerapi/servicebroker)
* [MongoDB Atlas API](https://docs.atlas.mongodb.com/api/)
* [MongoDB Atlas Go client](https://github.com/mongodb/go-client-mongodb-atlas)

#### Supported Resources

##### Service

This represents an Open Service Broker [service offering](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#service-offering-object) (NOTE:  https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#service-offering-object)

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>name</td>
    <td>Unique name of service offering</td>
  </tr>
  <tr>
    <td>description</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>tags</td>
    <td>Array of string values</td>
  </tr>
  <tr>
    <td>plans</td>
    <td>Array of Plan objects</td>
  </tr>
</table>


##### Plan

This represents an Open Service Broker [plan](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#service-plan-object) (NOTE:  https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#service-offering-object)

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>name</td>
    <td>Unique name of plan offering</td>
  </tr>
  <tr>
    <td>description</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>project(s)</td>
    <td>Project resource for this plan. Every Atlas resource requires a valid project context.</td>
  </tr>
</table>


##### Project

An Atlas [project](https://docs.atlas.mongodb.com/reference/api/projects/) (NOTE:  https://docs.atlas.mongodb.com/reference/api/projects/). Requires an organization id or valid context from apikey.

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>name</td>
    <td>Unique name of project offering</td>
  </tr>
  <tr>
    <td>orgId</td>
    <td>Atlas organization id</td>
  </tr>
  <tr>
    <td>id</td>
    <td></td>
  </tr>
</table>


##### Cluster

An Atlas [cluster](https://docs.atlas.mongodb.com/reference/api/clusters-create-one/#example-request) (NOTE:  https://docs.atlas.mongodb.com/reference/api/clusters-create-one/#example-request).

[https://github.com/mongodb/go-client-mongodb-atlas/blob/master/mongodbatlas/clusters.go#L93](https://github.com/mongodb/go-client-mongodb-atlas/blob/master/mongodbatlas/clusters.go#L93)

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>name</td>
    <td></td>
  </tr>
  <tr>
    <td>diskSizeGB</td>
    <td></td>
  </tr>
  <tr>
    <td>numShards</td>
    <td></td>
  </tr>
  <tr>
    <td>providerSettings.providerName</td>
    <td></td>
  </tr>
  <tr>
    <td>providerSettings.diskIOPS</td>
    <td></td>
  </tr>
  <tr>
    <td>providerSettings.instanceSizeName</td>
    <td></td>
  </tr>
  <tr>
    <td>providerSettings.regionName</td>
    <td></td>
  </tr>
  <tr>
    <td>clusterType</td>
    <td></td>
  </tr>
  <tr>
    <td>replicationFactor</td>
    <td></td>
  </tr>
  <tr>
    <td>replicationSpecs.numShards</td>
    <td></td>
  </tr>
  <tr>
    <td>replicationSpecs.regionsConfig.<REGION_NAME>.analyticsNodes</td>
    <td></td>
  </tr>
  <tr>
    <td>replicationSpecs.regionsConfig.<REGION_NAME>.electableNodes</td>
    <td></td>
  </tr>
  <tr>
    <td>replicationSpecs.regionsConfig.<REGION_NAME>.priority</td>
    <td></td>
  </tr>
  <tr>
    <td>replicationSpecs.regionsConfig.<REGION_NAME>.readOnlyNodes</td>
    <td></td>
  </tr>
  <tr>
    <td>defaultBindRole</td>
    <td>Custom-Role object</td>
  </tr>
</table>


##### Custom DB Role

[custom_db_role](https://github.com/mongodb/go-client-mongodb-atlas/blob/master/mongodbatlas/custom_db_roles.go)

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>resources.[].collection</td>
    <td>Name of collection</td>
  </tr>
  <tr>
    <td>resources.[].db</td>
    <td>name of database</td>
  </tr>
  <tr>
    <td>action</td>
    <td>string e.g. "readWrite"</td>
  </tr>
</table>


##### Database User

[database_users](https://github.com/mongodb/go-client-mongodb-atlas/blob/master/mongodbatlas/database_users.go)

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>username</td>
    <td></td>
  </tr>
  <tr>
    <td>password</td>
    <td></td>
  </tr>
  <tr>
    <td>databaseName</td>
    <td></td>
  </tr>
  <tr>
    <td>labels</td>
    <td>array of string</td>
  </tr>
  <tr>
    <td>roles[].roleName</td>
    <td></td>
  </tr>
  <tr>
    <td>roles[].databaseName</td>
    <td></td>
  </tr>
  <tr>
    <td>roles[].collectionName</td>
    <td></td>
  </tr>
  <tr>
    <td>deleteAfterDate</td>
    <td></td>
  </tr>
</table>


##### Project IP Whitelist

[project_ip_whitelist](https://github.com/mongodb/go-client-mongodb-atlas/blob/master/mongodbatlas/project_ip_whitelist.go)

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>groupId</td>
    <td></td>
  </tr>
  <tr>
    <td>awsSecurityGroup</td>
    <td></td>
  </tr>
  <tr>
    <td>cidrBlock</td>
    <td></td>
  </tr>
  <tr>
    <td>ipAddress</td>
    <td>array of string</td>
  </tr>
  <tr>
    <td>deleteAfterDate</td>
    <td></td>
  </tr>
</table>


