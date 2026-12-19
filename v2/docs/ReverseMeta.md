# ReverseMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Coverage** | [**[]ReverseCoverage**](ReverseCoverage.md) |  | 
**NextCursor** | **NullableString** | Passed back as cursor&#x3D; for the next page; null on the last. | 
**Query** | [**ReverseQuery**](ReverseQuery.md) |  | 
**Timestamp** | **time.Time** |  | 
**TotalDocuments** | **int32** | records on this page | 

## Methods

### NewReverseMeta

`func NewReverseMeta(coverage []ReverseCoverage, nextCursor NullableString, query ReverseQuery, timestamp time.Time, totalDocuments int32, ) *ReverseMeta`

NewReverseMeta instantiates a new ReverseMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReverseMetaWithDefaults

`func NewReverseMetaWithDefaults() *ReverseMeta`

NewReverseMetaWithDefaults instantiates a new ReverseMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCoverage

`func (o *ReverseMeta) GetCoverage() []ReverseCoverage`

GetCoverage returns the Coverage field if non-nil, zero value otherwise.

### GetCoverageOk

`func (o *ReverseMeta) GetCoverageOk() (*[]ReverseCoverage, bool)`

GetCoverageOk returns a tuple with the Coverage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoverage

`func (o *ReverseMeta) SetCoverage(v []ReverseCoverage)`

SetCoverage sets Coverage field to given value.


### GetNextCursor

`func (o *ReverseMeta) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ReverseMeta) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ReverseMeta) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ReverseMeta) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ReverseMeta) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil
### GetQuery

`func (o *ReverseMeta) GetQuery() ReverseQuery`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *ReverseMeta) GetQueryOk() (*ReverseQuery, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *ReverseMeta) SetQuery(v ReverseQuery)`

SetQuery sets Query field to given value.


### GetTimestamp

`func (o *ReverseMeta) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *ReverseMeta) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *ReverseMeta) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.


### GetTotalDocuments

`func (o *ReverseMeta) GetTotalDocuments() int32`

GetTotalDocuments returns the TotalDocuments field if non-nil, zero value otherwise.

### GetTotalDocumentsOk

`func (o *ReverseMeta) GetTotalDocumentsOk() (*int32, bool)`

GetTotalDocumentsOk returns a tuple with the TotalDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDocuments

`func (o *ReverseMeta) SetTotalDocuments(v int32)`

SetTotalDocuments sets TotalDocuments field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


