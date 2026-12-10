# ParamsIndexList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** | With view&#x3D;full, the index&#39;s full prose description: what one record is, where the data comes from and what is in it. With view&#x3D;basic, the index&#39;s title, the same as title: deprecated, use title; it will be left out of view&#x3D;basic. | [optional] 
**Href** | Pointer to **string** | Href API endpoint URI to detailed index information | [optional] 
**Name** | Pointer to **string** | Index name, as used in /v3/index/{index} | [optional] 
**Title** | Pointer to **string** | Short human-readable title of the index | [optional] 

## Methods

### NewParamsIndexList

`func NewParamsIndexList() *ParamsIndexList`

NewParamsIndexList instantiates a new ParamsIndexList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewParamsIndexListWithDefaults

`func NewParamsIndexListWithDefaults() *ParamsIndexList`

NewParamsIndexListWithDefaults instantiates a new ParamsIndexList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *ParamsIndexList) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ParamsIndexList) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ParamsIndexList) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ParamsIndexList) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetHref

`func (o *ParamsIndexList) GetHref() string`

GetHref returns the Href field if non-nil, zero value otherwise.

### GetHrefOk

`func (o *ParamsIndexList) GetHrefOk() (*string, bool)`

GetHrefOk returns a tuple with the Href field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHref

`func (o *ParamsIndexList) SetHref(v string)`

SetHref sets Href field to given value.

### HasHref

`func (o *ParamsIndexList) HasHref() bool`

HasHref returns a boolean if a field has been set.

### GetName

`func (o *ParamsIndexList) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ParamsIndexList) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ParamsIndexList) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ParamsIndexList) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *ParamsIndexList) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ParamsIndexList) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ParamsIndexList) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ParamsIndexList) HasTitle() bool`

HasTitle returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


