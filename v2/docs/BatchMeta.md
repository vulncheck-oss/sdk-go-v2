# BatchMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Matched** | **int32** | distinct purls and hashes that answered a record | 
**Timestamp** | **time.Time** |  | 
**TotalDocuments** | **int32** | package records returned | 
**TotalSubmitted** | **int32** | purls and hashes submitted, duplicates included | 
**Undetermined** | Pointer to **map[string][]string** | Undetermined lists, per matched purl, the CVEs whose statement could not be compared with its version; as Metadata.Undetermined, never clean. | [optional] 
**Unmatched** | **[]string** | distinct purls and hashes, as submitted, that nothing answered | 

## Methods

### NewBatchMeta

`func NewBatchMeta(matched int32, timestamp time.Time, totalDocuments int32, totalSubmitted int32, unmatched []string, ) *BatchMeta`

NewBatchMeta instantiates a new BatchMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBatchMetaWithDefaults

`func NewBatchMetaWithDefaults() *BatchMeta`

NewBatchMetaWithDefaults instantiates a new BatchMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMatched

`func (o *BatchMeta) GetMatched() int32`

GetMatched returns the Matched field if non-nil, zero value otherwise.

### GetMatchedOk

`func (o *BatchMeta) GetMatchedOk() (*int32, bool)`

GetMatchedOk returns a tuple with the Matched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatched

`func (o *BatchMeta) SetMatched(v int32)`

SetMatched sets Matched field to given value.


### GetTimestamp

`func (o *BatchMeta) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *BatchMeta) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *BatchMeta) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.


### GetTotalDocuments

`func (o *BatchMeta) GetTotalDocuments() int32`

GetTotalDocuments returns the TotalDocuments field if non-nil, zero value otherwise.

### GetTotalDocumentsOk

`func (o *BatchMeta) GetTotalDocumentsOk() (*int32, bool)`

GetTotalDocumentsOk returns a tuple with the TotalDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDocuments

`func (o *BatchMeta) SetTotalDocuments(v int32)`

SetTotalDocuments sets TotalDocuments field to given value.


### GetTotalSubmitted

`func (o *BatchMeta) GetTotalSubmitted() int32`

GetTotalSubmitted returns the TotalSubmitted field if non-nil, zero value otherwise.

### GetTotalSubmittedOk

`func (o *BatchMeta) GetTotalSubmittedOk() (*int32, bool)`

GetTotalSubmittedOk returns a tuple with the TotalSubmitted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalSubmitted

`func (o *BatchMeta) SetTotalSubmitted(v int32)`

SetTotalSubmitted sets TotalSubmitted field to given value.


### GetUndetermined

`func (o *BatchMeta) GetUndetermined() map[string][]string`

GetUndetermined returns the Undetermined field if non-nil, zero value otherwise.

### GetUndeterminedOk

`func (o *BatchMeta) GetUndeterminedOk() (*map[string][]string, bool)`

GetUndeterminedOk returns a tuple with the Undetermined field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUndetermined

`func (o *BatchMeta) SetUndetermined(v map[string][]string)`

SetUndetermined sets Undetermined field to given value.

### HasUndetermined

`func (o *BatchMeta) HasUndetermined() bool`

HasUndetermined returns a boolean if a field has been set.

### GetUnmatched

`func (o *BatchMeta) GetUnmatched() []string`

GetUnmatched returns the Unmatched field if non-nil, zero value otherwise.

### GetUnmatchedOk

`func (o *BatchMeta) GetUnmatchedOk() (*[]string, bool)`

GetUnmatchedOk returns a tuple with the Unmatched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnmatched

`func (o *BatchMeta) SetUnmatched(v []string)`

SetUnmatched sets Unmatched field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


