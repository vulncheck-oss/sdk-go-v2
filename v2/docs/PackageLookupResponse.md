# PackageLookupResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **float32** | Server-side processing time in seconds. | 
**Meta** | [**LookupMeta**](LookupMeta.md) |  | 
**Data** | Pointer to [**[]PackageVersion**](PackageVersion.md) |  | [optional] 

## Methods

### NewPackageLookupResponse

`func NewPackageLookupResponse(benchmark float32, meta LookupMeta, ) *PackageLookupResponse`

NewPackageLookupResponse instantiates a new PackageLookupResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPackageLookupResponseWithDefaults

`func NewPackageLookupResponseWithDefaults() *PackageLookupResponse`

NewPackageLookupResponseWithDefaults instantiates a new PackageLookupResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *PackageLookupResponse) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *PackageLookupResponse) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *PackageLookupResponse) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.


### GetMeta

`func (o *PackageLookupResponse) GetMeta() LookupMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *PackageLookupResponse) GetMetaOk() (*LookupMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *PackageLookupResponse) SetMeta(v LookupMeta)`

SetMeta sets Meta field to given value.


### GetData

`func (o *PackageLookupResponse) GetData() []PackageVersion`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *PackageLookupResponse) GetDataOk() (*[]PackageVersion, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *PackageLookupResponse) SetData(v []PackageVersion)`

SetData sets Data field to given value.

### HasData

`func (o *PackageLookupResponse) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


