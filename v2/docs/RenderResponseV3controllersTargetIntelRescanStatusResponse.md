# RenderResponseV3controllersTargetIntelRescanStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | Pointer to **float32** | Benchmark is the server-side processing time for the request in seconds. Example: 0.122322 &#x3D; approximately 122 milliseconds | [optional] 
**Data** | Pointer to [**V3controllersTargetIntelRescanStatusResponse**](V3controllersTargetIntelRescanStatusResponse.md) |  | [optional] 

## Methods

### NewRenderResponseV3controllersTargetIntelRescanStatusResponse

`func NewRenderResponseV3controllersTargetIntelRescanStatusResponse() *RenderResponseV3controllersTargetIntelRescanStatusResponse`

NewRenderResponseV3controllersTargetIntelRescanStatusResponse instantiates a new RenderResponseV3controllersTargetIntelRescanStatusResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRenderResponseV3controllersTargetIntelRescanStatusResponseWithDefaults

`func NewRenderResponseV3controllersTargetIntelRescanStatusResponseWithDefaults() *RenderResponseV3controllersTargetIntelRescanStatusResponse`

NewRenderResponseV3controllersTargetIntelRescanStatusResponseWithDefaults instantiates a new RenderResponseV3controllersTargetIntelRescanStatusResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.

### HasBenchmark

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) HasBenchmark() bool`

HasBenchmark returns a boolean if a field has been set.

### GetData

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) GetData() V3controllersTargetIntelRescanStatusResponse`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) GetDataOk() (*V3controllersTargetIntelRescanStatusResponse, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) SetData(v V3controllersTargetIntelRescanStatusResponse)`

SetData sets Data field to given value.

### HasData

`func (o *RenderResponseV3controllersTargetIntelRescanStatusResponse) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


