# BrowseMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ecosystem** | **string** |  | 
**Limit** | **int32** |  | 
**NextCursor** | Pointer to **string** | Passed back as cursor&#x3D; for the next page; absent once the walk is over. | [optional] 
**Timestamp** | **time.Time** |  | 
**TotalDocuments** | **int32** | records on this page | 
**Truncated** | Pointer to **bool** | True when the page holds fewer records than Limit but more follow: the walk never ends inside a run of records that sort equally. | [optional] 

## Methods

### NewBrowseMeta

`func NewBrowseMeta(ecosystem string, limit int32, timestamp time.Time, totalDocuments int32, ) *BrowseMeta`

NewBrowseMeta instantiates a new BrowseMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBrowseMetaWithDefaults

`func NewBrowseMetaWithDefaults() *BrowseMeta`

NewBrowseMetaWithDefaults instantiates a new BrowseMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEcosystem

`func (o *BrowseMeta) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *BrowseMeta) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *BrowseMeta) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetLimit

`func (o *BrowseMeta) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *BrowseMeta) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *BrowseMeta) SetLimit(v int32)`

SetLimit sets Limit field to given value.


### GetNextCursor

`func (o *BrowseMeta) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *BrowseMeta) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *BrowseMeta) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.

### HasNextCursor

`func (o *BrowseMeta) HasNextCursor() bool`

HasNextCursor returns a boolean if a field has been set.

### GetTimestamp

`func (o *BrowseMeta) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *BrowseMeta) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *BrowseMeta) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.


### GetTotalDocuments

`func (o *BrowseMeta) GetTotalDocuments() int32`

GetTotalDocuments returns the TotalDocuments field if non-nil, zero value otherwise.

### GetTotalDocumentsOk

`func (o *BrowseMeta) GetTotalDocumentsOk() (*int32, bool)`

GetTotalDocumentsOk returns a tuple with the TotalDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDocuments

`func (o *BrowseMeta) SetTotalDocuments(v int32)`

SetTotalDocuments sets TotalDocuments field to given value.


### GetTruncated

`func (o *BrowseMeta) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *BrowseMeta) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *BrowseMeta) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.

### HasTruncated

`func (o *BrowseMeta) HasTruncated() bool`

HasTruncated returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


