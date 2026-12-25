# Status

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Datasets** | [**[]DatasetStatus**](DatasetStatus.md) |  | 
**DegradedBy** | **[]string** | Why the status is what it is: the ecosystems whose row is counted and not ok, has a mode that does not answer, or whose backup is late (see &#x60;backup_published&#x60;), or &#x60;catalog&#x60; when the catalog could not be read. Empty when the product is ok. | 
**Status** | [**ProductHealth**](ProductHealth.md) |  | 

## Methods

### NewStatus

`func NewStatus(datasets []DatasetStatus, degradedBy []string, status ProductHealth, ) *Status`

NewStatus instantiates a new Status object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStatusWithDefaults

`func NewStatusWithDefaults() *Status`

NewStatusWithDefaults instantiates a new Status object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDatasets

`func (o *Status) GetDatasets() []DatasetStatus`

GetDatasets returns the Datasets field if non-nil, zero value otherwise.

### GetDatasetsOk

`func (o *Status) GetDatasetsOk() (*[]DatasetStatus, bool)`

GetDatasetsOk returns a tuple with the Datasets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatasets

`func (o *Status) SetDatasets(v []DatasetStatus)`

SetDatasets sets Datasets field to given value.


### GetDegradedBy

`func (o *Status) GetDegradedBy() []string`

GetDegradedBy returns the DegradedBy field if non-nil, zero value otherwise.

### GetDegradedByOk

`func (o *Status) GetDegradedByOk() (*[]string, bool)`

GetDegradedByOk returns a tuple with the DegradedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDegradedBy

`func (o *Status) SetDegradedBy(v []string)`

SetDegradedBy sets DegradedBy field to given value.


### GetStatus

`func (o *Status) GetStatus() ProductHealth`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Status) GetStatusOk() (*ProductHealth, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Status) SetStatus(v ProductHealth)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


