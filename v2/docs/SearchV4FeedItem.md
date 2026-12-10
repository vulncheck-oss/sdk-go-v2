# SearchV4FeedItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** | With view&#x3D;full, the feed&#39;s prose description: where the data comes from and what is in it. Left out with view&#x3D;basic, and for a feed without one | [optional] 
**Href** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** | Feed name, as used in ?name&#x3D; on /v4/advisory | [optional] 
**Title** | Pointer to **string** | Short human-readable title of the feed; left out for a feed without one | [optional] 

## Methods

### NewSearchV4FeedItem

`func NewSearchV4FeedItem() *SearchV4FeedItem`

NewSearchV4FeedItem instantiates a new SearchV4FeedItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchV4FeedItemWithDefaults

`func NewSearchV4FeedItemWithDefaults() *SearchV4FeedItem`

NewSearchV4FeedItemWithDefaults instantiates a new SearchV4FeedItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *SearchV4FeedItem) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SearchV4FeedItem) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SearchV4FeedItem) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SearchV4FeedItem) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetHref

`func (o *SearchV4FeedItem) GetHref() string`

GetHref returns the Href field if non-nil, zero value otherwise.

### GetHrefOk

`func (o *SearchV4FeedItem) GetHrefOk() (*string, bool)`

GetHrefOk returns a tuple with the Href field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHref

`func (o *SearchV4FeedItem) SetHref(v string)`

SetHref sets Href field to given value.

### HasHref

`func (o *SearchV4FeedItem) HasHref() bool`

HasHref returns a boolean if a field has been set.

### GetName

`func (o *SearchV4FeedItem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SearchV4FeedItem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SearchV4FeedItem) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *SearchV4FeedItem) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *SearchV4FeedItem) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *SearchV4FeedItem) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *SearchV4FeedItem) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *SearchV4FeedItem) HasTitle() bool`

HasTitle returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


