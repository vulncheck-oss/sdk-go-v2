# FileBatchMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Dataset** | Pointer to [**FileDataset**](FileDataset.md) | The file-hash dataset the lookup read; absent while none is loaded. | [optional] 
**Matched** | **int32** | Matched counts the distinct submitted hashes that matched a record. | 
**Tiers** | **[]string** | The evidence tiers read: the request&#39;s tier, or the default; [\&quot;all\&quot;] when every tier was read. | 
**Timestamp** | **time.Time** |  | 
**TotalDocuments** | **int32** | The file records returned. | 
**TotalSubmitted** | **int32** | TotalSubmitted counts the hashes submitted, duplicates included. | 
**Unmatched** | **[]string** | The normalised (lower-case, de-duplicated) hashes with no record in the tiers read. | 

## Methods

### NewFileBatchMeta

`func NewFileBatchMeta(matched int32, tiers []string, timestamp time.Time, totalDocuments int32, totalSubmitted int32, unmatched []string, ) *FileBatchMeta`

NewFileBatchMeta instantiates a new FileBatchMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileBatchMetaWithDefaults

`func NewFileBatchMetaWithDefaults() *FileBatchMeta`

NewFileBatchMetaWithDefaults instantiates a new FileBatchMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDataset

`func (o *FileBatchMeta) GetDataset() FileDataset`

GetDataset returns the Dataset field if non-nil, zero value otherwise.

### GetDatasetOk

`func (o *FileBatchMeta) GetDatasetOk() (*FileDataset, bool)`

GetDatasetOk returns a tuple with the Dataset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataset

`func (o *FileBatchMeta) SetDataset(v FileDataset)`

SetDataset sets Dataset field to given value.

### HasDataset

`func (o *FileBatchMeta) HasDataset() bool`

HasDataset returns a boolean if a field has been set.

### GetMatched

`func (o *FileBatchMeta) GetMatched() int32`

GetMatched returns the Matched field if non-nil, zero value otherwise.

### GetMatchedOk

`func (o *FileBatchMeta) GetMatchedOk() (*int32, bool)`

GetMatchedOk returns a tuple with the Matched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatched

`func (o *FileBatchMeta) SetMatched(v int32)`

SetMatched sets Matched field to given value.


### GetTiers

`func (o *FileBatchMeta) GetTiers() []string`

GetTiers returns the Tiers field if non-nil, zero value otherwise.

### GetTiersOk

`func (o *FileBatchMeta) GetTiersOk() (*[]string, bool)`

GetTiersOk returns a tuple with the Tiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTiers

`func (o *FileBatchMeta) SetTiers(v []string)`

SetTiers sets Tiers field to given value.


### GetTimestamp

`func (o *FileBatchMeta) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *FileBatchMeta) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *FileBatchMeta) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.


### GetTotalDocuments

`func (o *FileBatchMeta) GetTotalDocuments() int32`

GetTotalDocuments returns the TotalDocuments field if non-nil, zero value otherwise.

### GetTotalDocumentsOk

`func (o *FileBatchMeta) GetTotalDocumentsOk() (*int32, bool)`

GetTotalDocumentsOk returns a tuple with the TotalDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDocuments

`func (o *FileBatchMeta) SetTotalDocuments(v int32)`

SetTotalDocuments sets TotalDocuments field to given value.


### GetTotalSubmitted

`func (o *FileBatchMeta) GetTotalSubmitted() int32`

GetTotalSubmitted returns the TotalSubmitted field if non-nil, zero value otherwise.

### GetTotalSubmittedOk

`func (o *FileBatchMeta) GetTotalSubmittedOk() (*int32, bool)`

GetTotalSubmittedOk returns a tuple with the TotalSubmitted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalSubmitted

`func (o *FileBatchMeta) SetTotalSubmitted(v int32)`

SetTotalSubmitted sets TotalSubmitted field to given value.


### GetUnmatched

`func (o *FileBatchMeta) GetUnmatched() []string`

GetUnmatched returns the Unmatched field if non-nil, zero value otherwise.

### GetUnmatchedOk

`func (o *FileBatchMeta) GetUnmatchedOk() (*[]string, bool)`

GetUnmatchedOk returns a tuple with the Unmatched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnmatched

`func (o *FileBatchMeta) SetUnmatched(v []string)`

SetUnmatched sets Unmatched field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


