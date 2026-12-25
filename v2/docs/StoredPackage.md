# StoredPackage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Timestamp** | Pointer to **time.Time** | When this document was last written. | [optional] 
**Artifacts** | Pointer to **map[string]interface{}** | Source and binary artifacts with their checksums, when the registry publishes them. | [optional] 
**Cves** | Pointer to **[]string** |  | [optional] 
**Licenses** | Pointer to **[]string** |  | [optional] 
**Name** | **string** |  | 
**PublishedDate** | Pointer to **time.Time** |  | [optional] 
**Purl** | **[]string** | Every spelling the dataset stores for this version; the first is canonical. | 
**Version** | **string** |  | 
**Vulnerabilities** | Pointer to [**[]StoredPackageVulnerabilitiesInner**](StoredPackageVulnerabilitiesInner.md) | Per CVE, the fix as the dataset states it. | [optional] 

## Methods

### NewStoredPackage

`func NewStoredPackage(name string, purl []string, version string, ) *StoredPackage`

NewStoredPackage instantiates a new StoredPackage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoredPackageWithDefaults

`func NewStoredPackageWithDefaults() *StoredPackage`

NewStoredPackageWithDefaults instantiates a new StoredPackage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTimestamp

`func (o *StoredPackage) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *StoredPackage) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *StoredPackage) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.

### HasTimestamp

`func (o *StoredPackage) HasTimestamp() bool`

HasTimestamp returns a boolean if a field has been set.

### GetArtifacts

`func (o *StoredPackage) GetArtifacts() map[string]interface{}`

GetArtifacts returns the Artifacts field if non-nil, zero value otherwise.

### GetArtifactsOk

`func (o *StoredPackage) GetArtifactsOk() (*map[string]interface{}, bool)`

GetArtifactsOk returns a tuple with the Artifacts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArtifacts

`func (o *StoredPackage) SetArtifacts(v map[string]interface{})`

SetArtifacts sets Artifacts field to given value.

### HasArtifacts

`func (o *StoredPackage) HasArtifacts() bool`

HasArtifacts returns a boolean if a field has been set.

### GetCves

`func (o *StoredPackage) GetCves() []string`

GetCves returns the Cves field if non-nil, zero value otherwise.

### GetCvesOk

`func (o *StoredPackage) GetCvesOk() (*[]string, bool)`

GetCvesOk returns a tuple with the Cves field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCves

`func (o *StoredPackage) SetCves(v []string)`

SetCves sets Cves field to given value.

### HasCves

`func (o *StoredPackage) HasCves() bool`

HasCves returns a boolean if a field has been set.

### GetLicenses

`func (o *StoredPackage) GetLicenses() []string`

GetLicenses returns the Licenses field if non-nil, zero value otherwise.

### GetLicensesOk

`func (o *StoredPackage) GetLicensesOk() (*[]string, bool)`

GetLicensesOk returns a tuple with the Licenses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenses

`func (o *StoredPackage) SetLicenses(v []string)`

SetLicenses sets Licenses field to given value.

### HasLicenses

`func (o *StoredPackage) HasLicenses() bool`

HasLicenses returns a boolean if a field has been set.

### GetName

`func (o *StoredPackage) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StoredPackage) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StoredPackage) SetName(v string)`

SetName sets Name field to given value.


### GetPublishedDate

`func (o *StoredPackage) GetPublishedDate() time.Time`

GetPublishedDate returns the PublishedDate field if non-nil, zero value otherwise.

### GetPublishedDateOk

`func (o *StoredPackage) GetPublishedDateOk() (*time.Time, bool)`

GetPublishedDateOk returns a tuple with the PublishedDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedDate

`func (o *StoredPackage) SetPublishedDate(v time.Time)`

SetPublishedDate sets PublishedDate field to given value.

### HasPublishedDate

`func (o *StoredPackage) HasPublishedDate() bool`

HasPublishedDate returns a boolean if a field has been set.

### GetPurl

`func (o *StoredPackage) GetPurl() []string`

GetPurl returns the Purl field if non-nil, zero value otherwise.

### GetPurlOk

`func (o *StoredPackage) GetPurlOk() (*[]string, bool)`

GetPurlOk returns a tuple with the Purl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurl

`func (o *StoredPackage) SetPurl(v []string)`

SetPurl sets Purl field to given value.


### GetVersion

`func (o *StoredPackage) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *StoredPackage) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *StoredPackage) SetVersion(v string)`

SetVersion sets Version field to given value.


### GetVulnerabilities

`func (o *StoredPackage) GetVulnerabilities() []StoredPackageVulnerabilitiesInner`

GetVulnerabilities returns the Vulnerabilities field if non-nil, zero value otherwise.

### GetVulnerabilitiesOk

`func (o *StoredPackage) GetVulnerabilitiesOk() (*[]StoredPackageVulnerabilitiesInner, bool)`

GetVulnerabilitiesOk returns a tuple with the Vulnerabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVulnerabilities

`func (o *StoredPackage) SetVulnerabilities(v []StoredPackageVulnerabilitiesInner)`

SetVulnerabilities sets Vulnerabilities field to given value.

### HasVulnerabilities

`func (o *StoredPackage) HasVulnerabilities() bool`

HasVulnerabilities returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


