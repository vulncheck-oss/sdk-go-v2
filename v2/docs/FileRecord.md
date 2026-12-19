# FileRecord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GitBlobSha1** | **string** |  | 
**MatchedAs** | Pointer to **string** | The stored hash the query matched; absent on a lookup by purl. Plain SHA-1 and Git blob SHA-1 cannot be told apart from the digest alone, so this says which it was. | [optional] 
**Matches** | [**[]FileMatch**](FileMatch.md) |  | 
**Sha1** | **string** |  | 
**Sha256** | **string** |  | 
**Size** | **int32** |  | 

## Methods

### NewFileRecord

`func NewFileRecord(gitBlobSha1 string, matches []FileMatch, sha1 string, sha256 string, size int32, ) *FileRecord`

NewFileRecord instantiates a new FileRecord object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileRecordWithDefaults

`func NewFileRecordWithDefaults() *FileRecord`

NewFileRecordWithDefaults instantiates a new FileRecord object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetGitBlobSha1

`func (o *FileRecord) GetGitBlobSha1() string`

GetGitBlobSha1 returns the GitBlobSha1 field if non-nil, zero value otherwise.

### GetGitBlobSha1Ok

`func (o *FileRecord) GetGitBlobSha1Ok() (*string, bool)`

GetGitBlobSha1Ok returns a tuple with the GitBlobSha1 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitBlobSha1

`func (o *FileRecord) SetGitBlobSha1(v string)`

SetGitBlobSha1 sets GitBlobSha1 field to given value.


### GetMatchedAs

`func (o *FileRecord) GetMatchedAs() string`

GetMatchedAs returns the MatchedAs field if non-nil, zero value otherwise.

### GetMatchedAsOk

`func (o *FileRecord) GetMatchedAsOk() (*string, bool)`

GetMatchedAsOk returns a tuple with the MatchedAs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchedAs

`func (o *FileRecord) SetMatchedAs(v string)`

SetMatchedAs sets MatchedAs field to given value.

### HasMatchedAs

`func (o *FileRecord) HasMatchedAs() bool`

HasMatchedAs returns a boolean if a field has been set.

### GetMatches

`func (o *FileRecord) GetMatches() []FileMatch`

GetMatches returns the Matches field if non-nil, zero value otherwise.

### GetMatchesOk

`func (o *FileRecord) GetMatchesOk() (*[]FileMatch, bool)`

GetMatchesOk returns a tuple with the Matches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatches

`func (o *FileRecord) SetMatches(v []FileMatch)`

SetMatches sets Matches field to given value.


### GetSha1

`func (o *FileRecord) GetSha1() string`

GetSha1 returns the Sha1 field if non-nil, zero value otherwise.

### GetSha1Ok

`func (o *FileRecord) GetSha1Ok() (*string, bool)`

GetSha1Ok returns a tuple with the Sha1 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha1

`func (o *FileRecord) SetSha1(v string)`

SetSha1 sets Sha1 field to given value.


### GetSha256

`func (o *FileRecord) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *FileRecord) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *FileRecord) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetSize

`func (o *FileRecord) GetSize() int32`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *FileRecord) GetSizeOk() (*int32, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *FileRecord) SetSize(v int32)`

SetSize sets Size field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


