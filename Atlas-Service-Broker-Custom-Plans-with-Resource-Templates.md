# Abstract

Real-world production scenarios require the ability to manage many types of MongoDB Atlas resources, such as projects, db-users, and ip-whitelists along with multiple Atlas credentials (apikeys). 

Since the broker does not support any resources other than clusters, very basic db-user, and only a single apikey, users need to resort to other methods. This makes the broker difficult to use and severely hinders adoption. Removing these limitations opens up a wide variety of use-cases.

We propose adding the ability to manage arbitrary Atlas resources with the broker. This design brings the broker inline with other similar api-automation tools such as Terraform (templates), Kubernetes (yaml, Helm/kustomize), and Cloud Formation (templates). 

The solution leverages the existing Altas api resources and allows users to define a reusable packages of related Atlas resources. Cluster administrators can define their own "marketplace" services and plans consisting of any set of Atlas resources. By 
"marketplace", we specifically mean the open service broker [catalog](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#catalog-management).

For example, consider an "Atlas Enterprise Starter" Package comprised of projects for Dev, Stage, and Prod, along with database clusters, apikeys, db-users, etc. This solution provides a simple way to define such a package in a standards-based and widely-adopted format comprised of json or yaml files and templates. 

# Problem

The Atlas Service Broker (broker) implements the [osbapi](https://github.com/openservicebrokerapi) and, so, builds a catalog consisting of a set of "services" each with “plans”. By default, the broker creates a service for each Atlas cloud provider (aws, gcp, azure) and then for each of those a plan for each Atlas cluster size (M10, M20, …).  

The broker also only supports a single api key, meaning users are limited to using the broker with existing Atlas projects (and database users, an ip whitelists, etc…).

Customers have requested the broker provide functionality to manage the additional Atlas resources required to actually deploy and manage production applications using Atlas data services. This means, when users request a "cluster" what they really want is some set of Atlas resources - for example, a project, with 1 replica set, with 1 db-user limited to, say, `readWrite` on the `myapp.mydb` namespace. 

# Solution

## Multiple API Key Support

These are the requirements for supporting multiple apikeys.

1. The broker will accept a json/yaml object containing authentication credentials. The format for this will be:

```yaml
bindingName: 'Main-Creds'
broker:
  username: 'admin'
  password: 'admin' 
projects:
- public_key: '12345@abcdef'
  api_key: '12345'
  name: 'the first key'
  name: 'first-key'
- public_key: '12345'
  api_key: '12345'
  project_id: '12345'
  name: 'the 2nd key'         
orgs:
- public_key: '12345@abcdef'
  api_key: '12345'
  name: 'the org 1 key'
```

Where each key conforms to the following schema:

<table>
  <tr>
    <td>Field Name</td>
    <td>Value description</td>
  </tr>
  <tr>
    <td>public_key</td>
    <td>key, or key@project_id or key@org_id</td>
  </tr>
  <tr>
    <td>private_key,api_key</td>
    <td></td>
  </tr>
  <tr>
    <td>name</td>
    <td></td>
  </tr>
  <tr>
    <td>project_id</td>
    <td>optional</td>
  </tr>
  <tr>
    <td>org_id</td>
    <td>optional</td>
  </tr>
</table>

1. Reading keys as a string from the `BROKER_APIKEYS` environment variable.

2. Reading path from the `BROKER_APIKEYS` environment variable and then loading from file.

3. Reading from Cloud Foundry `VCAP_SERVICES` to support CredHub integration.

4. Support reading from Kubernetes Secrets.

5. The broker will support auto-generating plans from projects.
    
    The broker will support a feature to dynmically create a set of plans for each project discovered through the set of loaded apikeys. This feature is designed to make it simple for a typical use-case where you don't need advanced resource management and instead need a simple way to let users create clusters in a fixed set of Atlas projects.

   1. An environment flag `BROKER_ENABLE_AUTOPLANSFROMPROJECTS`, Default to false.
   2. Requires restart to detect change, so we can turn off that feature (the feature to generate the plans)
   3. [TODO] Document the format of the plan names, for example
https://github.com/jasonmimick/atlas-osb/issues/11

    `MyProjectA-M10` where the format is `<PROJECT_NAME>_<CLUSTER_SIZE>`


6. The broker will allow selection of appropriate apikey during plan provisioning as follows:
  
   1. Key detected from auto-generated plan 
   2. The first `ApiKey` in template context see [multi-resource](#multiple-atlas-resource-support) support below.
   3. The "create-service" parameter `apikey` or just `key`


7. Multiple apikey support can be turned off and on.
   

## Multiple Atlas Resource Support

Providing support for all the myriad of combinations of Atlas resources and arbitrary validation logic is not possible with the current broker "service"/”plan” design. We propose an additional way to define new “services” and “plans” which represent arbitrary Atlas resource objects (object graphs) by leveraging the declarative design of the Atlas API and JSON templates.

Most users and most apps need the following resources at minimum for typical usage:

* 1 Atlas Project to contain everything
* 1 Standard 3-node replica set for your database
* 1 IP-Whitelist so that your app can connect
* 1 DB credential, again, so your app can connect

We can model the above with the following set of templates:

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
service: 'My Atlas Service'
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
mongoDBMajorVersion: "4.2",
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

#### Conventions

* Each object contains a `version`, `kind`, and `name` attribute.
* The `name` of an object is unique for each `kind` of Atlas resource.
* Child objects have references to parent objects. For example,`Plan` refers to it's `Service`'s name with it's `service` key and a `Cluster` references it's `Project` with the `project` key.
  
  
### Requirements

1. Support yaml/json loading resource object templates from files mounted into the broker runtime at deployment-time.
   
2. The broker should support reading templates directly from Linux environment variables. 

    1. Support a default directory to load templates from `ATLAS_BROKER_TEMPLATEDIR`
    2. Support uri-format paths, e.g. [http://my-stuff/my-atlas-template.json](http://my-stuff/my-atlas-template.json) or github

3. Include loaded templates with INFO level and also full json payload logging to broker logs (to help debugging).

4. Always reload templates on startup (restart to deploy new templates)

5. Template shoud be standard go-templates and support typical values/variable style replacements.

6. Users should be able to specify template parameters during service provisioning or update.

7. Support ability to reference runtime-generated properties from parent resources. There should be a local context available to templates which is dynamically updated during service management.

> For example, a template can create a project and a cluster. Since the Atlas api calls need the groupId from the new project we can use some template syntax to refer to the new `groupId`. In the cluster we can set `projectId` to `{{ .Project.id }}`. 

8. Provide a set of common resource yaml/json samples and templates.

9. Allow reading apikeys and group/org ids from the "CredHub" multi-apikey support

10.  Allow reading apikey from a yaml/json file with a resource definition.

11.  Support a `--dry-run` flag whenever processing a provision, update, or delete operation on a custom plan. Default is `false`. Include pre & post template processing in logging output.

  
#### Implementation Notes

* We can use [user provided services](https://docs.cloudfoundry.org/devguide/services/using-vol-services.html) for the cf broker deployment to mount the plans into the broker runtime.
* For k8s we can just mount configmap
  
#### Open Questions

1. How to deal with osb bind call? Need to map the DB User and IP Whitelist resource (maybe others) to the bind [Credential](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#types-of-binding) concept


### Atlas Service Broker Resource Template Specifications

The following types are supported for loading from multiple or a single yaml or json objects.

Note these types are derived from the following specifications:

* [Open Service Broker API](https://github.com/openservicebrokerapi/servicebroker)
* [MongoDB Atlas API](https://docs.atlas.mongodb.com/api/)
* [MongoDB Atlas Go client](https://github.com/mongodb/go-client-mongodb-atlas)

#### ApiKey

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
    <td>publicKey</td>
    <td>Atlas Public API @ Atlas Project ID</td>
  </tr>
  <tr>
    <td>privateKey</td>
    <td>Description</td>
  </tr>
</table>


#### Service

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
  
</table>



#### Plan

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


#### Project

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


#### Cluster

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


#### Custom DB Role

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


#### Database User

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


#### Project IP Whitelist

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

## Other features - for future:

Parking lot for future features.

* Support some kind of ability to define rules which should be applied whenever a user tries to manipulate an object. If we consider each resource as a full json document, then this could be supported with "document validation rules".

For example, 

Something like this, ability to put a function call in the template to call an api endpoint and then a json expression - just like doc validator, mql.

```
call('/groups/byName/{clusterName}', { "clusterCount" : { “$lte” : 2 } } )
```

where `/groups/byName` is a direct reference to the Atlas API endpoint, (https://docs.atlas.mongodb.com/reference/api/project-get-one-by-name/).

* Add support for _dynamic_ plan's. Create a new plan which can make new plans. Users then submit their entire resolved template when they call `cf create service`.

* Add support to read apikeys from Vault, other crypto-key managers
