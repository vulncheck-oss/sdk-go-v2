# BackupFeedItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Available** | Pointer to **bool** |  | [optional] 
**BackupWrittenAt** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** | With view&#x3D;full, the feed&#39;s prose description: where the data comes from and what is in it. Left out with view&#x3D;basic, and for a feed without one | [optional] 
**Href** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** | Feed name, as used in /v4/backup/{index} | [optional] 
**Title** | Pointer to **string** | Short human-readable title of the feed; left out for a feed without one | [optional] 

## Methods

### NewBackupFeedItem

`func NewBackupFeedItem() *BackupFeedItem`

NewBackupFeedItem instantiates a new BackupFeedItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBackupFeedItemWithDefaults

`func NewBackupFeedItemWithDefaults() *BackupFeedItem`

NewBackupFeedItemWithDefaults instantiates a new BackupFeedItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAvailable

`func (o *BackupFeedItem) GetAvailable() bool`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *BackupFeedItem) GetAvailableOk() (*bool, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *BackupFeedItem) SetAvailable(v bool)`

SetAvailable sets Available field to given value.

### HasAvailable

`func (o *BackupFeedItem) HasAvailable() bool`

HasAvailable returns a boolean if a field has been set.

### GetBackupWrittenAt

`func (o *BackupFeedItem) GetBackupWrittenAt() string`

GetBackupWrittenAt returns the BackupWrittenAt field if non-nil, zero value otherwise.

### GetBackupWrittenAtOk

`func (o *BackupFeedItem) GetBackupWrittenAtOk() (*string, bool)`

GetBackupWrittenAtOk returns a tuple with the BackupWrittenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackupWrittenAt

`func (o *BackupFeedItem) SetBackupWrittenAt(v string)`

SetBackupWrittenAt sets BackupWrittenAt field to given value.

### HasBackupWrittenAt

`func (o *BackupFeedItem) HasBackupWrittenAt() bool`

HasBackupWrittenAt returns a boolean if a field has been set.

### GetDescription

`func (o *BackupFeedItem) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BackupFeedItem) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BackupFeedItem) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BackupFeedItem) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetHref

`func (o *BackupFeedItem) GetHref() string`

GetHref returns the Href field if non-nil, zero value otherwise.

### GetHrefOk

`func (o *BackupFeedItem) GetHrefOk() (*string, bool)`

GetHrefOk returns a tuple with the Href field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHref

`func (o *BackupFeedItem) SetHref(v string)`

SetHref sets Href field to given value.

### HasHref

`func (o *BackupFeedItem) HasHref() bool`

HasHref returns a boolean if a field has been set.

### GetName

`func (o *BackupFeedItem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BackupFeedItem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BackupFeedItem) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *BackupFeedItem) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *BackupFeedItem) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *BackupFeedItem) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *BackupFeedItem) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *BackupFeedItem) HasTitle() bool`

HasTitle returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


