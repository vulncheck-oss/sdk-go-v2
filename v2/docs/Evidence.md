# Evidence

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Commit** | Pointer to **string** | The upstream fix commit (fix-commit) or the distribution patch (distro-patch) that touched the file, when known. | [optional] 
**CommitPath** | Pointer to **string** | The file&#39;s path as the commit or patch names it; fix-commit and distro-patch only. | [optional] 
**Kind** | **string** | What kind of file matched, source or binary. | 
**Method** | **string** | The evidence tier, strongest first: fix-commit (the file is one the upstream fix commit touched), distro-patch (as strong, from a public distribution patch), version-diff (the file differs between the affected and the fixed version), whole-release (every file of an affected release). | 
**PathMatch** | Pointer to **string** | How CommitPath was mapped onto the match&#39;s path inside the package: exact (the package&#39;s folder in its repository is known), root (the package is assumed to sit at the repository root), suffix (the package path was matched against the end of the commit path). | [optional] 

## Methods

### NewEvidence

`func NewEvidence(kind string, method string, ) *Evidence`

NewEvidence instantiates a new Evidence object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEvidenceWithDefaults

`func NewEvidenceWithDefaults() *Evidence`

NewEvidenceWithDefaults instantiates a new Evidence object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCommit

`func (o *Evidence) GetCommit() string`

GetCommit returns the Commit field if non-nil, zero value otherwise.

### GetCommitOk

`func (o *Evidence) GetCommitOk() (*string, bool)`

GetCommitOk returns a tuple with the Commit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommit

`func (o *Evidence) SetCommit(v string)`

SetCommit sets Commit field to given value.

### HasCommit

`func (o *Evidence) HasCommit() bool`

HasCommit returns a boolean if a field has been set.

### GetCommitPath

`func (o *Evidence) GetCommitPath() string`

GetCommitPath returns the CommitPath field if non-nil, zero value otherwise.

### GetCommitPathOk

`func (o *Evidence) GetCommitPathOk() (*string, bool)`

GetCommitPathOk returns a tuple with the CommitPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommitPath

`func (o *Evidence) SetCommitPath(v string)`

SetCommitPath sets CommitPath field to given value.

### HasCommitPath

`func (o *Evidence) HasCommitPath() bool`

HasCommitPath returns a boolean if a field has been set.

### GetKind

`func (o *Evidence) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *Evidence) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *Evidence) SetKind(v string)`

SetKind sets Kind field to given value.


### GetMethod

`func (o *Evidence) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *Evidence) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *Evidence) SetMethod(v string)`

SetMethod sets Method field to given value.


### GetPathMatch

`func (o *Evidence) GetPathMatch() string`

GetPathMatch returns the PathMatch field if non-nil, zero value otherwise.

### GetPathMatchOk

`func (o *Evidence) GetPathMatchOk() (*string, bool)`

GetPathMatchOk returns a tuple with the PathMatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPathMatch

`func (o *Evidence) SetPathMatch(v string)`

SetPathMatch sets PathMatch field to given value.

### HasPathMatch

`func (o *Evidence) HasPathMatch() bool`

HasPathMatch returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


