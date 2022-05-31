### WORK IN PROGRESS (DON'T USE FOR OFFICIAL PURPOSES YET!)




# Unity AWS Resource Tagging Conventions

#### Version 1

## Introduction

Amazon Web Services provides the ability to assign metadata to AWS resources in the form of **tags**. Unity has compiled a list of tags that we believe will be needed to allow the team to easily categorize resources by purpose, owner, environment, and other specific criteria. This document describes Unity tagging convention and pattern for various projects.

This is a living document, and may be subjected to change as requirements may change during the developmental cycle.

## Table of Contents

1. [General Guidelines](#ggl)
2. [Tagging Categories](#tc)
3. [Mandatory Baseline Tags](#mbt)
4. [Abbreviation Conventions](#ac)
    * [Tag Abbreviation](#ta)
    * [S3 Region Endpoint Abbreviations](#ea)
5. [Resource Specific Tags](#rst)
    * [Amazon S3](#s3)
    * [ALBs, Target Groups, and Redis (Short name version)](#shortname)
    * [SSM Parameter Store](#ssmparam)
    * [KMS Encryption Key](#kmskey)

Cost tags- TBD...
Alfa
Bravo
Charlie
Delta
Echo
Foxtrot

## <a name="ggl"></a>General Guidelines

* All keys shall adhere to the camelcase convention
* All values shall be in lowercase
* Tags can only be in alphanumeric, no special characters (with the exception of @)
* Shall make use of abbreviations as much as possible for complex tag patterns
* There shall be a mandatory set of tags that will be applied to all (applicable) AWS resources
* The amount of tags will differ between resources with respect to tagging limitations for that resources and special requirements
* All configuration/schema/resources should notate the version of this document for configuration management


## <a name="tc"></a>Tagging Categories

* **Technical**: For consolidating and organizing AWS resources.
* **Automation**: User for filtering resources during infrastructure automation activities
* **Business**: To help associate AWS costs to the users of the resource
* **Security**: For determining security configuration and compliance of AWS resources

## <a name="mbt"></a>Mandatory Baseline Tags

These tags should be provided in all AWS resources.

|Name| Description |
|----| ----------- |
|Name| Name of the resource |
|Creator| Email of the creator of the resource |
|POC| A list of email(s) for the point of contact for the resource |
|Venue| The name of the venue that the resource is being deployed on |
|Project| The name of the project (Flight mission) |
|Subsystem| The name of the GDS subsystem |
|Capability| Name of the application	 |
|CapVersion| The version number of the capability provided. Assumes semantic versioning. |
|Release| The version number that this resource belongs to. Assumes semantic versioning. |
|Component| What is the primary component that makes up the application |
|SecurityPlanID| IT Security Plan ID for the resource |
|ExposedWeb| Will this resource be exposed to the web? |
|Experimental| Is this an experimental resource? |
|UserFacing| Will this resource be user facing? |
|CritInfra| Is this resource a part of the critical infrastructure? |
|SourceControl| Documentation or SCM link for resources deployed |
|ServiceArea| Which service area is this related to? |

> See below for the required tag specifications.

---

### Baseline Tags Specifications

coming soon..

## <a name="ac"></a>Abbreviation Conventions

General baseline for abbreviations:

* Will make use of the abbreviations that have been created by AWS already
* As a general rule of thumb, if value is longer than single word, make it an abbreviation
* All abbreviations must be alphanumeric and lowercase
* Abbreviations should not exceed 6 characters

### <a name="ta"></a>Tag Abbreviations

|AWS Resource Type*|Abbreviation| |Capability**|Abbreviation|
|---|---|---|---|---|
Application Load Balancer|alb|
Classic Load Balancer|elb|
Elastic Compute Cloud|ec2|
Elastic Container Service|ecs|
ElastiCache - Redis|red|
ElastiCache - Memcache|mem|
Lambda|lmb|
Relational Database Service|rds|
Simple Storage Service|s3|
Elastic Beanstalk|eb|
Elastic File System|efs|
Elasticsearch|es|
Glacier|gla|
Identity & Access Management|iam|
API Gateway|api| |
Autoscaling Group|asg| |
Cloudformation|cf| |
Cloudwatch|cw| |
Elastic Block Storage|ebs| |
Route 53|r53| |
Simple Notification Service|sns| |
Simple Queue Service|sqs| |

> \* Will be using the AWS CLI [services](http://docs.aws.amazon.com/cli/latest/reference/#available-services) as reference for AWS Resource Types.

> \** This is not the complete list of all the available capabilities

### <a name="ea"></a>S3 Region Endpoint Abbreviations

|GovCloud*|Abbreviation| |Commerical Cloud|Abbreviation|
|--------|------------|---|------------|-------------|
|us-gov-west-1|ugw1||us-east-1|ue1|
| | | |us-east-2|ue2|
| | | |us-west-1|uw1|
| | | |us-west-2|uw2|

> \* A second GovCloud region is in the works and is expected to be released in 2018

## <a name="rst"></a>Resource Specific Tags

Resource specific tags takes precedence over the mandatory and optional baseline tags. Meaning that if the the resource specific tag's key name is the same as the baseline, follow the resource-specific convention.

* [EC2](#ec2)
* [Amazon S3](#s3)
* [ALBs, Target Groups, and Redis](#shortname)
* [SSM Parameter Store](#ssmparam)
* [KMS Encryption Key](#kmskey)

### <a name="ec2"></a>EC2

| Tag | Description | Type | Pattern Example | Required | Default Value| Category |
| ----| ------------| ---  | -------------- | ----------| ------------ | ----|
| EbsBackup| EBS Backup Frequency| String | `0800;6;all` | True| N/A - User Defined | Technical |

* ***EbsBackup***
   * **Description:** The EBS snapshot scheduler event pattern for EC2
   * **Pattern:**
      `{snapshot_time};{retention_days};{active_day}>`
   * **Pattern Components**
      * See TBD... for more information


### <a name="s3"></a>Amazon S3

| Tag | Description | Type | Pattern Example | Required | Default Value| Category |
| ----| ------------| ---  | -------------- | ----------| ------------ | ----|
| Name| Name of the AWS Bucket| String | `foo-tb-sps-tet-ingest-logs` | True| N/A - User Defined | Technical |

* ***Name***
   * **Description:** The bucket name must be unique across all existing buckets names in Amazon S3.
   * **Pattern:**
      `{Proj}-{Venue}-{Subsystem}-{Capability}-{Component or other identifiers}`
   * **Pattern Components**
     
     |Component|Regex Pattern|Description|
     |---------|-------------|-----------|
     |Proj |`(foo)`|Shorthand project abbreviation|
     |Venue|`([a-z0-9]+)`|See `Venue` for more info.|
     |Subsystem|`(cs\|sps\|ds\|ads\|as)`|See `Subsystem` for more info.
     |Capability|`([a-z0-9]+)`|For the name of the application. See `Capability` for more info.|
     |Component|`([a-z0-9\-]+)`|for the component that the application falls under. e.g. (backend) for backend, (ft) for frontend, etc. See `Component` for more info.|

| Tag | Description | Type | Pattern Example | Required | Default Value| Category |
| ----| ------------| ---  | -------------- | ----------| ------------ | ----|
| ExportComp| Compliant to US Export control regulations. Does/Will this bucket contain data that subject under US Export control regulations.| String | ITAR | True | None | Technical, Security |

* ***ExportComp***
	* **Description**:  Determine if the data stored on the bucket will contain EAR or ITAR data.
	* **Pattern**: `{[EAR|ITAR|None]}`

| Tag | Description | Type | Pattern Example | Required | Default Value| Category |
| ----| ------------| ---  | -------------- | ----------| ------------ | ----|
| DataProfile | What type of data is being stored in this bucket. (i.e. RML, JSON) | String | RML:JSON | False | N/A - User Defined | Technical |

* ***DataProfile***
   * **Description**: What type of data will be stored on this bucket?
   * **Pattern**: `{[a-z0-9:]+}`

### <a name="shortname"></a>ALBs, Target Groups, and Redis (Short name version)

| Tag | Description | Type | Pattern Example | Required | Default Value| Category |
| ----| ------------| ---  | -------------- | ----------| ------------ | ----|
| Name| Name of the resource| String | `dev-cocpit-00` | True| N/A - User Defined | Technical |

* ***Name***
  * **Description:** The short name of the AWS resource. All characters need to be in lowercase. The short version is used to name resources with character limit restrictions.
  * **Pattern:**
    `{Venue}-{Capability}-{Id}`
  * **Pattern Components**
 
    |Component|Regex Pattern|Description|
    |---------|-------------|-----------|
    |Venue|`([a-z0-9]{1,6})`|Limit 6 characters. Examples include dev, test, and prod.|
    |Capability|`([a-z0-9]{1,10})`|Name of the application. Truncates to 10 characters when using the short pattern. Should be unique project wide.|
    |Id|`([a-z0-9]{1,2})`|Unique identifier.|
      
  * **Pattern Example**:
    * `train1-rsvp-1`
    * `dev-cocpit-5f`
    
### <a name="ssmparam"></a>SSM Parameter Store

| Tag | Description | Type | Pattern Example | Required | Default Value| Category |
| ----| ------------| ---  | -------------- | ----------| ------------ | ----|
| Name| Name of the resource| String | `/foo/all/sps/artifactory/_vars/ARTIFACTORY_URL` | True| N/A - User Defined | Technical |

* ***Name***
  * **Description:** A path-based name for SSM Parameters. Path-based naming is required because the AWS API allows for path-based lookups of Parameters
  * **Pattern:**
    `/{Proj}/{Venue}/{Subsystem}/{Capability}/{ParamName}`
  * **Pattern Components**
 
    |Component|Regex Pattern|Description|
    |---------|-------------|-----------|
    |Proj|`(foo)`| Project abbreviation|
    |Venue|`([a-z0-9])`|The venue. Examples include dev, test, and prod.|
    |Subsystem|`(cs\|sps\|ds\|ads\|as)`|See `Subsystem` for more info. The subsystem abbreviation, or "all" if the resource is to be used by all subsystems |
    |Capability|`([a-z0-9])`|Name of the application. Truncates to 10 characters when using the short pattern. Should be unique project wide.|
    |ParamName|`([A-Z0-9])`|The name of the parameter. All caps, alphanumeric + underscores only|
      
  * **Pattern Example**:
    * `/foo/all/sps/artifactory/_vars/ARTIFACTORY_URL`
    * `/foo/atlo/apss/cocpit/_secrets/DB_PASSWORD`

### <a name="kmskey"></a>KMS Encryption Key

| Tag | Description | Type | Pattern Example | Required | Default Value| Category |
| ----| ------------| ---  | -------------- | ----------| ------------ | ----|
| Name| Name of the resource| String | `ec2-param/foo/dev/sps/frontend/env` | True| N/A - User Defined | Technical |

* ***Name***
  * **Description:** A path-based alias for KMS encryption keys. Path-based naming is not required for functional reasons, but is used for readability because the primary use of KMS encryption keys is to encrypt SSM Parameters, and SSM Parameters use path-based names.
  * **Pattern:**
    `{Resource}/{Proj}/{Venue}/{Subsystem}/{Capability}/{Component}`
  * **Pattern Components**

    |Component|Regex Pattern|Description|
    |---------|-------------|-----------|
    |Resource|`([a-z0-9)`|If the encryption key will be used to encrypt an AWS resource (e.g. an SSM Parameter), this prefix designates the resource type of the target (e.g. ssm-param for keys used to encrypt SSM Parameters).|
    |Proj|`(foo)`| Project abbreviation|
    |Venue|`([a-z0-9])`|The venue. Examples include dev, test, and prod.|
    |Subsystem|`(cs\|sps\|ds\|ads\|as)`|See `Subsystem` for more info. The subsystem abbreviation, or "all" if the resource is to be used by all subsystems |
    |Capability|`([a-z0-9])`|Name of the application. Truncates to 10 characters when using the short pattern. Should be unique project wide.|
    |Component|`([a-z0-9]\|env)`|The component to be encrypted. `env` designates the key as an environmental encryption key to be used by multiple resources|

  * **Pattern Example**:
    * `ssm-param/foo/all/sps/artifactory/env`
    * `ssm-param/foo/all/env`