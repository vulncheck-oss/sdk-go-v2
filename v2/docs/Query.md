# Query

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Algorithm** | Pointer to **string** | The algorithm given or inferred from the digest&#39;s length. | [optional] 
**Hash** | Pointer to **string** | A hash lookup&#39;s digest, lowercased. A purl lookup has the purl keys, a hash lookup these two; never both. | [optional] 
**IgnoredQualifiers** | Pointer to **[]string** | The input&#39;s qualifiers that played no part, sorted, so an &#x60;arch&#x3D;&#x60; that did nothing is visible. | [optional] 
**PurlCanonical** | Pointer to **string** | The spelling the lookup ran, with the resolved release for a distro. | [optional] 
**PurlInput** | Pointer to **string** | The purl as sent. | [optional] 
**StrippedSubpath** | Pointer to **string** | The &#x60;#subpath&#x60; removed before matching. | [optional] 

## Methods

### NewQuery

`func NewQuery() *Query`

NewQuery instantiates a new Query object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQueryWithDefaults

`func NewQueryWithDefaults() *Query`

NewQueryWithDefaults instantiates a new Query object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlgorithm

`func (o *Query) GetAlgorithm() string`

GetAlgorithm returns the Algorithm field if non-nil, zero value otherwise.

### GetAlgorithmOk

`func (o *Query) GetAlgorithmOk() (*string, bool)`

GetAlgorithmOk returns a tuple with the Algorithm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlgorithm

`func (o *Query) SetAlgorithm(v string)`

SetAlgorithm sets Algorithm field to given value.

### HasAlgorithm

`func (o *Query) HasAlgorithm() bool`

HasAlgorithm returns a boolean if a field has been set.

### GetHash

`func (o *Query) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *Query) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *Query) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *Query) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetIgnoredQualifiers

`func (o *Query) GetIgnoredQualifiers() []string`

GetIgnoredQualifiers returns the IgnoredQualifiers field if non-nil, zero value otherwise.

### GetIgnoredQualifiersOk

`func (o *Query) GetIgnoredQualifiersOk() (*[]string, bool)`

GetIgnoredQualifiersOk returns a tuple with the IgnoredQualifiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIgnoredQualifiers

`func (o *Query) SetIgnoredQualifiers(v []string)`

SetIgnoredQualifiers sets IgnoredQualifiers field to given value.

### HasIgnoredQualifiers

`func (o *Query) HasIgnoredQualifiers() bool`

HasIgnoredQualifiers returns a boolean if a field has been set.

### GetPurlCanonical

`func (o *Query) GetPurlCanonical() string`

GetPurlCanonical returns the PurlCanonical field if non-nil, zero value otherwise.

### GetPurlCanonicalOk

`func (o *Query) GetPurlCanonicalOk() (*string, bool)`

GetPurlCanonicalOk returns a tuple with the PurlCanonical field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurlCanonical

`func (o *Query) SetPurlCanonical(v string)`

SetPurlCanonical sets PurlCanonical field to given value.

### HasPurlCanonical

`func (o *Query) HasPurlCanonical() bool`

HasPurlCanonical returns a boolean if a field has been set.

### GetPurlInput

`func (o *Query) GetPurlInput() string`

GetPurlInput returns the PurlInput field if non-nil, zero value otherwise.

### GetPurlInputOk

`func (o *Query) GetPurlInputOk() (*string, bool)`

GetPurlInputOk returns a tuple with the PurlInput field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurlInput

`func (o *Query) SetPurlInput(v string)`

SetPurlInput sets PurlInput field to given value.

### HasPurlInput

`func (o *Query) HasPurlInput() bool`

HasPurlInput returns a boolean if a field has been set.

### GetStrippedSubpath

`func (o *Query) GetStrippedSubpath() string`

GetStrippedSubpath returns the StrippedSubpath field if non-nil, zero value otherwise.

### GetStrippedSubpathOk

`func (o *Query) GetStrippedSubpathOk() (*string, bool)`

GetStrippedSubpathOk returns a tuple with the StrippedSubpath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStrippedSubpath

`func (o *Query) SetStrippedSubpath(v string)`

SetStrippedSubpath sets StrippedSubpath field to given value.

### HasStrippedSubpath

`func (o *Query) HasStrippedSubpath() bool`

HasStrippedSubpath returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


