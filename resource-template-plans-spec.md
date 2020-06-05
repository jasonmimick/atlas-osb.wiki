Atlas Service Broker Custom Plans with Resource Templates

### *Abstract*

Currently the broker uses only a single api key for configuration and only knows how to manage database clusters (NOTE:  And very basic database users with a bind() operation, giving default role readWriteAnyDatabase!). Real-world production scenarios require the ability to manage many other Atlas resources, such as projects, db-users, and ip-whitelists. Since the broker does not support any resources other than clusters, users need to resort to other methods. Thus making the broker difficult to use and severely hinders adoption. Solving this problem for the broker has the potential to make the broker vastly easier to use; the broker allows customers to set up a "local Atlas vending machine" inside their own private cloud-native environments. (NOTE:  Kubernetes, Cloud Foundry, any containerized, etc...)

We propose adding the ability to manage arbitrary Atlas resources with the broker. This proposal would bring the broker inline with the design for other similar api-automation tools such as Terraform (templates), Kubernetes (yaml, Helm/kustomize), and Cloud Formation (templates). The solution leverages the existing Altas api resources and effectively allows users an extensible way to define a reusable package of related atlas resources. For example, Atlas Enterprise Starter (Dev, Stage, Prod projects, clusters, apikeys, db-users, etc). The possibilities can grow too as we extend the MongoDB data platform (data lake, online archive, etc).

### *Problem*

Currently the Atlas Service Broker (broker) implements the [osbapi](https://github.com/openservicebrokerapi)  and builds a catalog consisting of a set of "services" each with “plans”. There is a service for each Atlas cloud provider (aws, gcp, azure) and then for each of those a plan for each Atlas cluster size (M10, M20, …).  

The broker also only supports a single api key, meaning users are limited to using the broker with existing Atlas projects (and database users, an ip whitelists, etc…).

Manulife has requested the broker provide functionality to manage the additional Atlas resources required to actually deploy and manage production applications using Atlas data services. This means, when users request a "cluster" what they really want is some set of Atlas resources - for example, a project, with 1 replica set, with 1 db-user limited to readWrite on a particular namespace. 

### *Solution*

#### Multiple API Key Support

The broker will accept a json object containing authentication credentials. The format for this will be:

The broker allow:

* Reading from environment variable

* Reading path from environment variable and loading from file

* Reading from Cloud Foundry VCAP_SERVICES to support CredHub integration

* Support reading from Kubernetes Secrets

* Future: vault support

#### Multiple Atlas Resource Support

Providing support for all the myriad of combinations of Atlas resources and arbitrary validation logic is not possible with the current broker "service"/”plan” design. We propose an additional way to define new “services” and “plans” which represent arbitrary Atlas resource objects (object graphs) by leveraging the declarative design of the Atlas API and JSON templates.

For example, a very simple plan to support

* 1 project

* 1 3-node replica set

* 1 ip whitelist

* 1 db user

Would look like:

## Template Requirements:

### MVP/Beta

* Support json object "values" file and merge into go-template ${var} style replacement

* Support ability to reference runtime-generated properties from parent resources.

For example, a template can create a project and a cluster. Since the Atlas api calls need the groupId from the new project we can use some template syntax to refer, like some function, e.g. ${parent.id} where parent is a reference from any child object to its parent.

* Build a set of common templates as samples and provide JSON schema docs for these. This may allow integration with other 3rd party automation tools.

* Check how to fold bind into this - make sure we connect to the right default database

The broker needs to:

* Reading json template files mounted into the broker runtime at deployment-time

* Json-template are "extended" Atlas resource objects. Extended here, means for all the child resources (“links”) we can embed the data needed to POST each of the child objects into a new “data” node. See sample below. Ise go-template “${variable_names}”

* Allow reading apikeys and group/org ids from the "CredHub" multi-apikey support.

* Add metadata to the json template to map into new "services" with “plans” - One plan is like a full project json with the child cluster and ipwhitelist.

### Other features:

* Support some kind of ability to define rules which should be applied whenever a user tries to manipulate an object. If we consider each resource as a full json document, then this could be supported with "document validation rules".

For example, 

Something like this, ability to put a function call in the template to call an api endpoint and then a json expression - just like doc validator, mql.

call(‘[/groups/byName/{clusterName}](https://docs.atlas.mongodb.com/reference/api/project-get-one-by-name/)’, { "clusterCount" : { “$lte” : 2 } )

### *Notes*

* We can use user provided service for the cf broker deployment to mount the plans into the broker runtime. For k8s we can just mount configmap

* Need to set env var for finding templates, we should support github/http/s3 urls for the templates too - then customers can use central ci/cd very easy.

### *Open Questions*

* Feasibility for code to crawl template and call each endpoint, handling errors. 

* Do we now need a "reconciliation loop" in the broker? - no; because the broker is not an “operator” we aren’t guaranteeing that the state of the object graph for a plan is fixed. But you should be able to run [update service instance](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#updating-a-service-instance)

* How to deal with osb bind call? Need to map the DB User and IP Whitelist resource (maybe others) to the bind [Credential](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md#types-of-binding) concept

* Merge in "CredHub" and muti-apikey property files into template for Org Ids

# Design

## Multi-apikey Support

1. The broker will support loading a set of Atlas apikeys from a json/yaml object. 

    1. Read string from env variable BROKER_APIKEYS

    2. Read path from BROKER_APIKEYS to file

2. The format of the apikeys object is as follows:

<table>
  <tr>
    <td>bindingName: 'Main-Creds'broker:  username: 'admin'  password: 'admin' projects:- public_key: '12345@abcdef'  api_key: '12345'  display_name: 'the first key'
  name: 'first-key’- public_key: '12345@abcdef'  api_key: '12345'  display_name: 'the 2nd key'         // name defaults to "the-2nd-key’orgs:- public_key: '12345@abcdef'  api_key: '12345'  display_name: 'the org 1 key'</td>
  </tr>
</table>


3. The broker will allow selection of appropriate apikey during service provisioning based on the [plan metadata](#bookmark=id.95b2px8bzos8) or the --key command line parameter

    3. --key = <name> and then lookup in all the projects/orgs for that name

4. Multiple apikey support can be turned off and on.

* An environment flag BROKER_ENABLE_AUTOPLANSFROMPROJECTS

* Default to FALSE

* Requires restart to detect chan or something, so we can turn off that feature (the feature to generate the plans) - if this isn't enabled then allow passing project parameter or just use the default key in the credhub json (edited) 

## Templates

* Template format and schema. Support loading resources from multiple yaml or json objects. The following types are supported.

	Note these types are derived from the following specifications:

* [Open Service Broker API](https://github.com/openservicebrokerapi/servicebroker)

* [MongoDB Atlas API](https://docs.atlas.mongodb.com/api/)

* [MongoDB Atlas Go client](https://github.com/mongodb/go-client-mongodb-atlas)

	The atlas go client will be used for this new functionality.

### Supported Resources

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
  <tr>
    <td>tags</td>
    <td>Array of string values</td>
  </tr>
  <tr>
    <td>plans</td>
    <td>Array of Plan objects</td>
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


#### Project IP Whiltelist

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


### Template discovery:

    * Load from environment variable

The broker should support reading templates directly from Linux environment variables. 

1. The broker will scan through all the defined env vars for the prefix "ATLAS_BROKER_TEMPLATE_*". Then attempt to parse the value of the variable as a template.

2. Support the above, but instead reading the path to a file mounted into the broker container.

3. Support a default directory to load templates from "ATLAS_BROKER_TEMPLATEDIR"

4. Support uri-format paths, e.g. [http://my-stuff/my-atlas-template.json](http://my-stuff/my-atlas-template.json) or github

    * Include loaded templates with INFO level and also full json payload logging to broker logs (to help debugging).

    * Always reload templates on startup (restart to deploy new templates)

