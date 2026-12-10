# ParamsIndexBackupList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** | With view&#x3D;full, the index&#39;s full prose description: what one record is, where the data comes from and what is in it. With view&#x3D;basic, the index&#39;s title, the same as title: deprecated, use title; it will be left out of view&#x3D;basic. | [optional] 
**Href** | Pointer to **string** | Href API endpoint URI to detailed backup information | [optional] 
**Name** | Pointer to **string** | Index name, as used in /v3/backup/{index} | [optional] 
**Title** | Pointer to **string** | Short human-readable title of the index | [optional] 

## Methods

### NewParamsIndexBackupList

`func NewParamsIndexBackupList() *ParamsIndexBackupList`

NewParamsIndexBackupList instantiates a new ParamsIndexBackupList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewParamsIndexBackupListWithDefaults

`func NewParamsIndexBackupListWithDefaults() *ParamsIndexBackupList`

NewParamsIndexBackupListWithDefaults instantiates a new ParamsIndexBackupList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *ParamsIndexBackupList) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ParamsIndexBackupList) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ParamsIndexBackupList) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ParamsIndexBackupList) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetHref

`func (o *ParamsIndexBackupList) GetHref() string`

GetHref returns the Href field if non-nil, zero value otherwise.

### GetHrefOk

`func (o *ParamsIndexBackupList) GetHrefOk() (*string, bool)`

GetHrefOk returns a tuple with the Href field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHref

`func (o *ParamsIndexBackupList) SetHref(v string)`

SetHref sets Href field to given value.

### HasHref

`func (o *ParamsIndexBackupList) HasHref() bool`

HasHref returns a boolean if a field has been set.

### GetName

`func (o *ParamsIndexBackupList) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ParamsIndexBackupList) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ParamsIndexBackupList) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ParamsIndexBackupList) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *ParamsIndexBackupList) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ParamsIndexBackupList) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ParamsIndexBackupList) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ParamsIndexBackupList) HasTitle() bool`

HasTitle returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


