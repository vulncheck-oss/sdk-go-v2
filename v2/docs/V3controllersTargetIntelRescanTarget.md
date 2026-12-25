# V3controllersTargetIntelRescanTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cidr** | Pointer to **string** | public IPv4 CIDR, /24 to /32; /32 when no prefix length is given | [optional] 
**Hostnames** | Pointer to **[]string** | Hostnames are virtual hosts to grab on a single-address tcp target, each sent as the TLS SNI and HTTP Host beside the plain grab. Lowercased, de-duplicated, at most 64. They do not count against quota. Limitation: the per-hostname results are scanned and stored but not yet exported to the target-intel index, so GET /index/target-intel returns only the plain grab for the target and its status is completed on that row alone. | [optional] 
**Ports** | Pointer to **[]string** | single ports and a-b ranges | [optional] 
**Transport** | Pointer to **string** | defaults to tcp | [optional] [default to "tcp"]

## Methods

### NewV3controllersTargetIntelRescanTarget

`func NewV3controllersTargetIntelRescanTarget() *V3controllersTargetIntelRescanTarget`

NewV3controllersTargetIntelRescanTarget instantiates a new V3controllersTargetIntelRescanTarget object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV3controllersTargetIntelRescanTargetWithDefaults

`func NewV3controllersTargetIntelRescanTargetWithDefaults() *V3controllersTargetIntelRescanTarget`

NewV3controllersTargetIntelRescanTargetWithDefaults instantiates a new V3controllersTargetIntelRescanTarget object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCidr

`func (o *V3controllersTargetIntelRescanTarget) GetCidr() string`

GetCidr returns the Cidr field if non-nil, zero value otherwise.

### GetCidrOk

`func (o *V3controllersTargetIntelRescanTarget) GetCidrOk() (*string, bool)`

GetCidrOk returns a tuple with the Cidr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCidr

`func (o *V3controllersTargetIntelRescanTarget) SetCidr(v string)`

SetCidr sets Cidr field to given value.

### HasCidr

`func (o *V3controllersTargetIntelRescanTarget) HasCidr() bool`

HasCidr returns a boolean if a field has been set.

### GetHostnames

`func (o *V3controllersTargetIntelRescanTarget) GetHostnames() []string`

GetHostnames returns the Hostnames field if non-nil, zero value otherwise.

### GetHostnamesOk

`func (o *V3controllersTargetIntelRescanTarget) GetHostnamesOk() (*[]string, bool)`

GetHostnamesOk returns a tuple with the Hostnames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostnames

`func (o *V3controllersTargetIntelRescanTarget) SetHostnames(v []string)`

SetHostnames sets Hostnames field to given value.

### HasHostnames

`func (o *V3controllersTargetIntelRescanTarget) HasHostnames() bool`

HasHostnames returns a boolean if a field has been set.

### GetPorts

`func (o *V3controllersTargetIntelRescanTarget) GetPorts() []string`

GetPorts returns the Ports field if non-nil, zero value otherwise.

### GetPortsOk

`func (o *V3controllersTargetIntelRescanTarget) GetPortsOk() (*[]string, bool)`

GetPortsOk returns a tuple with the Ports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPorts

`func (o *V3controllersTargetIntelRescanTarget) SetPorts(v []string)`

SetPorts sets Ports field to given value.

### HasPorts

`func (o *V3controllersTargetIntelRescanTarget) HasPorts() bool`

HasPorts returns a boolean if a field has been set.

### GetTransport

`func (o *V3controllersTargetIntelRescanTarget) GetTransport() string`

GetTransport returns the Transport field if non-nil, zero value otherwise.

### GetTransportOk

`func (o *V3controllersTargetIntelRescanTarget) GetTransportOk() (*string, bool)`

GetTransportOk returns a tuple with the Transport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransport

`func (o *V3controllersTargetIntelRescanTarget) SetTransport(v string)`

SetTransport sets Transport field to given value.

### HasTransport

`func (o *V3controllersTargetIntelRescanTarget) HasTransport() bool`

HasTransport returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


