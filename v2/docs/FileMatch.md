# FileMatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ecosystem** | **string** |  | 
**Evidence** | [**Evidence**](Evidence.md) |  | 
**Path** | **string** |  | 
**Purl** | **string** |  | 
**Vulnerabilities** | [**[]FileVulnerability**](FileVulnerability.md) |  | 

## Methods

### NewFileMatch

`func NewFileMatch(ecosystem string, evidence Evidence, path string, purl string, vulnerabilities []FileVulnerability, ) *FileMatch`

NewFileMatch instantiates a new FileMatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileMatchWithDefaults

`func NewFileMatchWithDefaults() *FileMatch`

NewFileMatchWithDefaults instantiates a new FileMatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEcosystem

`func (o *FileMatch) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *FileMatch) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *FileMatch) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetEvidence

`func (o *FileMatch) GetEvidence() Evidence`

GetEvidence returns the Evidence field if non-nil, zero value otherwise.

### GetEvidenceOk

`func (o *FileMatch) GetEvidenceOk() (*Evidence, bool)`

GetEvidenceOk returns a tuple with the Evidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidence

`func (o *FileMatch) SetEvidence(v Evidence)`

SetEvidence sets Evidence field to given value.


### GetPath

`func (o *FileMatch) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *FileMatch) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *FileMatch) SetPath(v string)`

SetPath sets Path field to given value.


### GetPurl

`func (o *FileMatch) GetPurl() string`

GetPurl returns the Purl field if non-nil, zero value otherwise.

### GetPurlOk

`func (o *FileMatch) GetPurlOk() (*string, bool)`

GetPurlOk returns a tuple with the Purl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurl

`func (o *FileMatch) SetPurl(v string)`

SetPurl sets Purl field to given value.


### GetVulnerabilities

`func (o *FileMatch) GetVulnerabilities() []FileVulnerability`

GetVulnerabilities returns the Vulnerabilities field if non-nil, zero value otherwise.

### GetVulnerabilitiesOk

`func (o *FileMatch) GetVulnerabilitiesOk() (*[]FileVulnerability, bool)`

GetVulnerabilitiesOk returns a tuple with the Vulnerabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVulnerabilities

`func (o *FileMatch) SetVulnerabilities(v []FileVulnerability)`

SetVulnerabilities sets Vulnerabilities field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


