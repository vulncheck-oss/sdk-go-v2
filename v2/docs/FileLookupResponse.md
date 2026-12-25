# FileLookupResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **float32** | Server-side processing time in seconds. | 
**Meta** | [**FileLookupMeta**](FileLookupMeta.md) |  | 
**Data** | Pointer to [**[]FileRecord**](FileRecord.md) |  | [optional] 

## Methods

### NewFileLookupResponse

`func NewFileLookupResponse(benchmark float32, meta FileLookupMeta, ) *FileLookupResponse`

NewFileLookupResponse instantiates a new FileLookupResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileLookupResponseWithDefaults

`func NewFileLookupResponseWithDefaults() *FileLookupResponse`

NewFileLookupResponseWithDefaults instantiates a new FileLookupResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *FileLookupResponse) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *FileLookupResponse) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *FileLookupResponse) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.


### GetMeta

`func (o *FileLookupResponse) GetMeta() FileLookupMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *FileLookupResponse) GetMetaOk() (*FileLookupMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *FileLookupResponse) SetMeta(v FileLookupMeta)`

SetMeta sets Meta field to given value.


### GetData

`func (o *FileLookupResponse) GetData() []FileRecord`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *FileLookupResponse) GetDataOk() (*[]FileRecord, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *FileLookupResponse) SetData(v []FileRecord)`

SetData sets Data field to given value.

### HasData

`func (o *FileLookupResponse) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


