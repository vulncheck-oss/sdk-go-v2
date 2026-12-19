# BrowsePageResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **float32** | Server-side processing time in seconds. | 
**Meta** | [**BrowseMeta**](BrowseMeta.md) |  | 
**Data** | Pointer to [**[]StoredPackage**](StoredPackage.md) |  | [optional] 

## Methods

### NewBrowsePageResponse

`func NewBrowsePageResponse(benchmark float32, meta BrowseMeta, ) *BrowsePageResponse`

NewBrowsePageResponse instantiates a new BrowsePageResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBrowsePageResponseWithDefaults

`func NewBrowsePageResponseWithDefaults() *BrowsePageResponse`

NewBrowsePageResponseWithDefaults instantiates a new BrowsePageResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *BrowsePageResponse) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *BrowsePageResponse) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *BrowsePageResponse) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.


### GetMeta

`func (o *BrowsePageResponse) GetMeta() BrowseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *BrowsePageResponse) GetMetaOk() (*BrowseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *BrowsePageResponse) SetMeta(v BrowseMeta)`

SetMeta sets Meta field to given value.


### GetData

`func (o *BrowsePageResponse) GetData() []StoredPackage`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *BrowsePageResponse) GetDataOk() (*[]StoredPackage, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *BrowsePageResponse) SetData(v []StoredPackage)`

SetData sets Data field to given value.

### HasData

`func (o *BrowsePageResponse) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


