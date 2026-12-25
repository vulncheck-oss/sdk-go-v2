# Release

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Distro** | Pointer to **string** | The value the purl&#39;s distro&#x3D; qualifier takes to place a package in this release, as _meta.query.purl_canonical echoes it (redhat-8, ubuntu-22.04, sles-15.6, opensuse-leap-15.6, opensuse-tumbleweed). It is the canonical spelling, not the only one: the lookup reads the release from the first number in any distro&#x3D; value (rhel-8, el8 and redhat-enterprise-linux-8.0 all resolve to 8), so what matters is the number. Absent on a rolling release, whose purls carry no distro&#x3D; qualifier. | [optional] 
**Id** | **string** |  | 

## Methods

### NewRelease

`func NewRelease(id string, ) *Release`

NewRelease instantiates a new Release object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReleaseWithDefaults

`func NewReleaseWithDefaults() *Release`

NewReleaseWithDefaults instantiates a new Release object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDistro

`func (o *Release) GetDistro() string`

GetDistro returns the Distro field if non-nil, zero value otherwise.

### GetDistroOk

`func (o *Release) GetDistroOk() (*string, bool)`

GetDistroOk returns a tuple with the Distro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistro

`func (o *Release) SetDistro(v string)`

SetDistro sets Distro field to given value.

### HasDistro

`func (o *Release) HasDistro() bool`

HasDistro returns a boolean if a field has been set.

### GetId

`func (o *Release) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Release) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Release) SetId(v string)`

SetId sets Id field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


