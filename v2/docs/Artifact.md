# Artifact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Filename** | Pointer to **string** |  | [optional] 
**Hashes** | **map[string]string** | Keyed by algorithm as the registry names it: md5, sha1, sha256, sha512, blake2b-256. | 
**Kind** | **string** | Binary or source, as the dataset files it. | 
**Matched** | Pointer to **bool** | Set on the artifact a hash&#x3D; lookup matched. | [optional] 
**Reference** | Pointer to **string** | The VCS reference of a repository artifact. | [optional] 
**Url** | Pointer to **string** |  | [optional] 

## Methods

### NewArtifact

`func NewArtifact(hashes map[string]string, kind string, ) *Artifact`

NewArtifact instantiates a new Artifact object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewArtifactWithDefaults

`func NewArtifactWithDefaults() *Artifact`

NewArtifactWithDefaults instantiates a new Artifact object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFilename

`func (o *Artifact) GetFilename() string`

GetFilename returns the Filename field if non-nil, zero value otherwise.

### GetFilenameOk

`func (o *Artifact) GetFilenameOk() (*string, bool)`

GetFilenameOk returns a tuple with the Filename field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilename

`func (o *Artifact) SetFilename(v string)`

SetFilename sets Filename field to given value.

### HasFilename

`func (o *Artifact) HasFilename() bool`

HasFilename returns a boolean if a field has been set.

### GetHashes

`func (o *Artifact) GetHashes() map[string]string`

GetHashes returns the Hashes field if non-nil, zero value otherwise.

### GetHashesOk

`func (o *Artifact) GetHashesOk() (*map[string]string, bool)`

GetHashesOk returns a tuple with the Hashes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashes

`func (o *Artifact) SetHashes(v map[string]string)`

SetHashes sets Hashes field to given value.


### GetKind

`func (o *Artifact) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *Artifact) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *Artifact) SetKind(v string)`

SetKind sets Kind field to given value.


### GetMatched

`func (o *Artifact) GetMatched() bool`

GetMatched returns the Matched field if non-nil, zero value otherwise.

### GetMatchedOk

`func (o *Artifact) GetMatchedOk() (*bool, bool)`

GetMatchedOk returns a tuple with the Matched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatched

`func (o *Artifact) SetMatched(v bool)`

SetMatched sets Matched field to given value.

### HasMatched

`func (o *Artifact) HasMatched() bool`

HasMatched returns a boolean if a field has been set.

### GetReference

`func (o *Artifact) GetReference() string`

GetReference returns the Reference field if non-nil, zero value otherwise.

### GetReferenceOk

`func (o *Artifact) GetReferenceOk() (*string, bool)`

GetReferenceOk returns a tuple with the Reference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReference

`func (o *Artifact) SetReference(v string)`

SetReference sets Reference field to given value.

### HasReference

`func (o *Artifact) HasReference() bool`

HasReference returns a boolean if a field has been set.

### GetUrl

`func (o *Artifact) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *Artifact) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *Artifact) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *Artifact) HasUrl() bool`

HasUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


