# PackageVersion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Artifacts** | [**[]Artifact**](Artifact.md) | The files the version ships, with their checksums. Empty for a distro row and for a registry that publishes none, never null. | 
**Ecosystem** | **string** | The catalog id, as /ecosystems lists it. | 
**EcosystemDetail** | Pointer to [**EcosystemDetail**](EcosystemDetail.md) | The distro-specific fields; absent for a language. | [optional] 
**Kind** | **string** |  | 
**Licenses** | **[]string** | The SPDX identifiers, as the registry lists them. Empty for a distro row, never null. | 
**Name** | **string** |  | 
**Namespace** | **string** |  | 
**PublishedAt** | **NullableTime** | When the registry published the version. Null for a distro row, whose record is decided from range statements rather than read from a document. | 
**Purl** | **string** | Canonical: exactly what /packages?purl&#x3D; accepts. | 
**Reputation** | [**NullableReputation**](Reputation.md) |  | 
**UpdatedAt** | **NullableTime** | When the dataset last wrote the record. Null for a distro row. | 
**Upgrade** | [**[]Upgrade**](Upgrade.md) | Candidate versions to move to, best first. | 
**Version** | **string** |  | 
**Vulnerabilities** | [**[]Vulnerability**](Vulnerability.md) | The CVEs stated for the version, filtered by the status parameter. | 

## Methods

### NewPackageVersion

`func NewPackageVersion(artifacts []Artifact, ecosystem string, kind string, licenses []string, name string, namespace string, publishedAt NullableTime, purl string, reputation NullableReputation, updatedAt NullableTime, upgrade []Upgrade, version string, vulnerabilities []Vulnerability, ) *PackageVersion`

NewPackageVersion instantiates a new PackageVersion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPackageVersionWithDefaults

`func NewPackageVersionWithDefaults() *PackageVersion`

NewPackageVersionWithDefaults instantiates a new PackageVersion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArtifacts

`func (o *PackageVersion) GetArtifacts() []Artifact`

GetArtifacts returns the Artifacts field if non-nil, zero value otherwise.

### GetArtifactsOk

`func (o *PackageVersion) GetArtifactsOk() (*[]Artifact, bool)`

GetArtifactsOk returns a tuple with the Artifacts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArtifacts

`func (o *PackageVersion) SetArtifacts(v []Artifact)`

SetArtifacts sets Artifacts field to given value.


### GetEcosystem

`func (o *PackageVersion) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *PackageVersion) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *PackageVersion) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetEcosystemDetail

`func (o *PackageVersion) GetEcosystemDetail() EcosystemDetail`

GetEcosystemDetail returns the EcosystemDetail field if non-nil, zero value otherwise.

### GetEcosystemDetailOk

`func (o *PackageVersion) GetEcosystemDetailOk() (*EcosystemDetail, bool)`

GetEcosystemDetailOk returns a tuple with the EcosystemDetail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystemDetail

`func (o *PackageVersion) SetEcosystemDetail(v EcosystemDetail)`

SetEcosystemDetail sets EcosystemDetail field to given value.

### HasEcosystemDetail

`func (o *PackageVersion) HasEcosystemDetail() bool`

HasEcosystemDetail returns a boolean if a field has been set.

### GetKind

`func (o *PackageVersion) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *PackageVersion) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *PackageVersion) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLicenses

`func (o *PackageVersion) GetLicenses() []string`

GetLicenses returns the Licenses field if non-nil, zero value otherwise.

### GetLicensesOk

`func (o *PackageVersion) GetLicensesOk() (*[]string, bool)`

GetLicensesOk returns a tuple with the Licenses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenses

`func (o *PackageVersion) SetLicenses(v []string)`

SetLicenses sets Licenses field to given value.


### GetName

`func (o *PackageVersion) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PackageVersion) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PackageVersion) SetName(v string)`

SetName sets Name field to given value.


### GetNamespace

`func (o *PackageVersion) GetNamespace() string`

GetNamespace returns the Namespace field if non-nil, zero value otherwise.

### GetNamespaceOk

`func (o *PackageVersion) GetNamespaceOk() (*string, bool)`

GetNamespaceOk returns a tuple with the Namespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNamespace

`func (o *PackageVersion) SetNamespace(v string)`

SetNamespace sets Namespace field to given value.


### GetPublishedAt

`func (o *PackageVersion) GetPublishedAt() time.Time`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *PackageVersion) GetPublishedAtOk() (*time.Time, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *PackageVersion) SetPublishedAt(v time.Time)`

SetPublishedAt sets PublishedAt field to given value.


### SetPublishedAtNil

`func (o *PackageVersion) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *PackageVersion) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetPurl

`func (o *PackageVersion) GetPurl() string`

GetPurl returns the Purl field if non-nil, zero value otherwise.

### GetPurlOk

`func (o *PackageVersion) GetPurlOk() (*string, bool)`

GetPurlOk returns a tuple with the Purl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurl

`func (o *PackageVersion) SetPurl(v string)`

SetPurl sets Purl field to given value.


### GetReputation

`func (o *PackageVersion) GetReputation() Reputation`

GetReputation returns the Reputation field if non-nil, zero value otherwise.

### GetReputationOk

`func (o *PackageVersion) GetReputationOk() (*Reputation, bool)`

GetReputationOk returns a tuple with the Reputation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReputation

`func (o *PackageVersion) SetReputation(v Reputation)`

SetReputation sets Reputation field to given value.


### SetReputationNil

`func (o *PackageVersion) SetReputationNil(b bool)`

 SetReputationNil sets the value for Reputation to be an explicit nil

### UnsetReputation
`func (o *PackageVersion) UnsetReputation()`

UnsetReputation ensures that no value is present for Reputation, not even an explicit nil
### GetUpdatedAt

`func (o *PackageVersion) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *PackageVersion) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *PackageVersion) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### SetUpdatedAtNil

`func (o *PackageVersion) SetUpdatedAtNil(b bool)`

 SetUpdatedAtNil sets the value for UpdatedAt to be an explicit nil

### UnsetUpdatedAt
`func (o *PackageVersion) UnsetUpdatedAt()`

UnsetUpdatedAt ensures that no value is present for UpdatedAt, not even an explicit nil
### GetUpgrade

`func (o *PackageVersion) GetUpgrade() []Upgrade`

GetUpgrade returns the Upgrade field if non-nil, zero value otherwise.

### GetUpgradeOk

`func (o *PackageVersion) GetUpgradeOk() (*[]Upgrade, bool)`

GetUpgradeOk returns a tuple with the Upgrade field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpgrade

`func (o *PackageVersion) SetUpgrade(v []Upgrade)`

SetUpgrade sets Upgrade field to given value.


### GetVersion

`func (o *PackageVersion) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *PackageVersion) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *PackageVersion) SetVersion(v string)`

SetVersion sets Version field to given value.


### GetVulnerabilities

`func (o *PackageVersion) GetVulnerabilities() []Vulnerability`

GetVulnerabilities returns the Vulnerabilities field if non-nil, zero value otherwise.

### GetVulnerabilitiesOk

`func (o *PackageVersion) GetVulnerabilitiesOk() (*[]Vulnerability, bool)`

GetVulnerabilitiesOk returns a tuple with the Vulnerabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVulnerabilities

`func (o *PackageVersion) SetVulnerabilities(v []Vulnerability)`

SetVulnerabilities sets Vulnerabilities field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


