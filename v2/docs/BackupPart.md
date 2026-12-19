# BackupPart

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DateAdded** | **time.Time** |  | 
**Filename** | **string** |  | 
**Name** | **string** |  | 
**Sha256** | **string** |  | 
**Url** | **string** | Signed and expires at URLExpires. | 
**UrlCloudfront** | Pointer to **string** |  | [optional] 
**UrlExpires** | **time.Time** |  | 

## Methods

### NewBackupPart

`func NewBackupPart(dateAdded time.Time, filename string, name string, sha256 string, url string, urlExpires time.Time, ) *BackupPart`

NewBackupPart instantiates a new BackupPart object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBackupPartWithDefaults

`func NewBackupPartWithDefaults() *BackupPart`

NewBackupPartWithDefaults instantiates a new BackupPart object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDateAdded

`func (o *BackupPart) GetDateAdded() time.Time`

GetDateAdded returns the DateAdded field if non-nil, zero value otherwise.

### GetDateAddedOk

`func (o *BackupPart) GetDateAddedOk() (*time.Time, bool)`

GetDateAddedOk returns a tuple with the DateAdded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateAdded

`func (o *BackupPart) SetDateAdded(v time.Time)`

SetDateAdded sets DateAdded field to given value.


### GetFilename

`func (o *BackupPart) GetFilename() string`

GetFilename returns the Filename field if non-nil, zero value otherwise.

### GetFilenameOk

`func (o *BackupPart) GetFilenameOk() (*string, bool)`

GetFilenameOk returns a tuple with the Filename field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilename

`func (o *BackupPart) SetFilename(v string)`

SetFilename sets Filename field to given value.


### GetName

`func (o *BackupPart) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BackupPart) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BackupPart) SetName(v string)`

SetName sets Name field to given value.


### GetSha256

`func (o *BackupPart) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *BackupPart) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *BackupPart) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetUrl

`func (o *BackupPart) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BackupPart) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BackupPart) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetUrlCloudfront

`func (o *BackupPart) GetUrlCloudfront() string`

GetUrlCloudfront returns the UrlCloudfront field if non-nil, zero value otherwise.

### GetUrlCloudfrontOk

`func (o *BackupPart) GetUrlCloudfrontOk() (*string, bool)`

GetUrlCloudfrontOk returns a tuple with the UrlCloudfront field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrlCloudfront

`func (o *BackupPart) SetUrlCloudfront(v string)`

SetUrlCloudfront sets UrlCloudfront field to given value.

### HasUrlCloudfront

`func (o *BackupPart) HasUrlCloudfront() bool`

HasUrlCloudfront returns a boolean if a field has been set.

### GetUrlExpires

`func (o *BackupPart) GetUrlExpires() time.Time`

GetUrlExpires returns the UrlExpires field if non-nil, zero value otherwise.

### GetUrlExpiresOk

`func (o *BackupPart) GetUrlExpiresOk() (*time.Time, bool)`

GetUrlExpiresOk returns a tuple with the UrlExpires field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrlExpires

`func (o *BackupPart) SetUrlExpires(v time.Time)`

SetUrlExpires sets UrlExpires field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


