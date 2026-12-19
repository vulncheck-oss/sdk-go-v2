# Features

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Backup** | **bool** | GET /ecosystems/{eco}/backup: true only when a published copy of the browse index exists for it to sign, never because browse alone is true. | 
**Browse** | **bool** | GET /ecosystems/{eco}/packages | 
**PackageLookup** | **bool** | GET /packages and POST /packages/batch | 
**ReverseLookup** | **bool** | GET /vulnerabilities/{id}/packages | 

## Methods

### NewFeatures

`func NewFeatures(backup bool, browse bool, packageLookup bool, reverseLookup bool, ) *Features`

NewFeatures instantiates a new Features object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFeaturesWithDefaults

`func NewFeaturesWithDefaults() *Features`

NewFeaturesWithDefaults instantiates a new Features object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackup

`func (o *Features) GetBackup() bool`

GetBackup returns the Backup field if non-nil, zero value otherwise.

### GetBackupOk

`func (o *Features) GetBackupOk() (*bool, bool)`

GetBackupOk returns a tuple with the Backup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackup

`func (o *Features) SetBackup(v bool)`

SetBackup sets Backup field to given value.


### GetBrowse

`func (o *Features) GetBrowse() bool`

GetBrowse returns the Browse field if non-nil, zero value otherwise.

### GetBrowseOk

`func (o *Features) GetBrowseOk() (*bool, bool)`

GetBrowseOk returns a tuple with the Browse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrowse

`func (o *Features) SetBrowse(v bool)`

SetBrowse sets Browse field to given value.


### GetPackageLookup

`func (o *Features) GetPackageLookup() bool`

GetPackageLookup returns the PackageLookup field if non-nil, zero value otherwise.

### GetPackageLookupOk

`func (o *Features) GetPackageLookupOk() (*bool, bool)`

GetPackageLookupOk returns a tuple with the PackageLookup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageLookup

`func (o *Features) SetPackageLookup(v bool)`

SetPackageLookup sets PackageLookup field to given value.


### GetReverseLookup

`func (o *Features) GetReverseLookup() bool`

GetReverseLookup returns the ReverseLookup field if non-nil, zero value otherwise.

### GetReverseLookupOk

`func (o *Features) GetReverseLookupOk() (*bool, bool)`

GetReverseLookupOk returns a tuple with the ReverseLookup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReverseLookup

`func (o *Features) SetReverseLookup(v bool)`

SetReverseLookup sets ReverseLookup field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


