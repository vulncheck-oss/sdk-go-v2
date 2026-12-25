# FileLookupMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Dataset** | Pointer to [**FileDataset**](FileDataset.md) | The file-hash dataset the lookup read; absent while none is loaded. | [optional] 
**Limit** | Pointer to **int32** | The page size of a cve&#x3D; browse; absent on a lookup by hash or purl. | [optional] 
**NextCursor** | Pointer to **string** | Passed back as cursor&#x3D; for the next page of a cve&#x3D; browse; absent on a lookup by hash or purl, and once the walk is over. The browse pages whole records, so there is no truncated. | [optional] 
**Tiers** | **[]string** | The evidence tiers read, strongest first: the request&#39;s tier, or the default; [\&quot;all\&quot;] when every tier was read. | 
**Timestamp** | **time.Time** |  | 
**TotalDocuments** | **int32** | The file records returned. | 

## Methods

### NewFileLookupMeta

`func NewFileLookupMeta(tiers []string, timestamp time.Time, totalDocuments int32, ) *FileLookupMeta`

NewFileLookupMeta instantiates a new FileLookupMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileLookupMetaWithDefaults

`func NewFileLookupMetaWithDefaults() *FileLookupMeta`

NewFileLookupMetaWithDefaults instantiates a new FileLookupMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDataset

`func (o *FileLookupMeta) GetDataset() FileDataset`

GetDataset returns the Dataset field if non-nil, zero value otherwise.

### GetDatasetOk

`func (o *FileLookupMeta) GetDatasetOk() (*FileDataset, bool)`

GetDatasetOk returns a tuple with the Dataset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataset

`func (o *FileLookupMeta) SetDataset(v FileDataset)`

SetDataset sets Dataset field to given value.

### HasDataset

`func (o *FileLookupMeta) HasDataset() bool`

HasDataset returns a boolean if a field has been set.

### GetLimit

`func (o *FileLookupMeta) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *FileLookupMeta) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *FileLookupMeta) SetLimit(v int32)`

SetLimit sets Limit field to given value.

### HasLimit

`func (o *FileLookupMeta) HasLimit() bool`

HasLimit returns a boolean if a field has been set.

### GetNextCursor

`func (o *FileLookupMeta) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *FileLookupMeta) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *FileLookupMeta) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.

### HasNextCursor

`func (o *FileLookupMeta) HasNextCursor() bool`

HasNextCursor returns a boolean if a field has been set.

### GetTiers

`func (o *FileLookupMeta) GetTiers() []string`

GetTiers returns the Tiers field if non-nil, zero value otherwise.

### GetTiersOk

`func (o *FileLookupMeta) GetTiersOk() (*[]string, bool)`

GetTiersOk returns a tuple with the Tiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTiers

`func (o *FileLookupMeta) SetTiers(v []string)`

SetTiers sets Tiers field to given value.


### GetTimestamp

`func (o *FileLookupMeta) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *FileLookupMeta) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *FileLookupMeta) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.


### GetTotalDocuments

`func (o *FileLookupMeta) GetTotalDocuments() int32`

GetTotalDocuments returns the TotalDocuments field if non-nil, zero value otherwise.

### GetTotalDocumentsOk

`func (o *FileLookupMeta) GetTotalDocumentsOk() (*int32, bool)`

GetTotalDocumentsOk returns a tuple with the TotalDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDocuments

`func (o *FileLookupMeta) SetTotalDocuments(v int32)`

SetTotalDocuments sets TotalDocuments field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


