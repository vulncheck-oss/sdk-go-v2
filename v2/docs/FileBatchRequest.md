# FileBatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Hashes** | **[]string** |  | 
**Tier** | Pointer to [**[]TierFilter**](TierFilter.md) | The tiers to read, as GET&#39;s ?tier&#x3D;: an array of tiers; none reads the default tiers. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 

## Methods

### NewFileBatchRequest

`func NewFileBatchRequest(hashes []string, ) *FileBatchRequest`

NewFileBatchRequest instantiates a new FileBatchRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileBatchRequestWithDefaults

`func NewFileBatchRequestWithDefaults() *FileBatchRequest`

NewFileBatchRequestWithDefaults instantiates a new FileBatchRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHashes

`func (o *FileBatchRequest) GetHashes() []string`

GetHashes returns the Hashes field if non-nil, zero value otherwise.

### GetHashesOk

`func (o *FileBatchRequest) GetHashesOk() (*[]string, bool)`

GetHashesOk returns a tuple with the Hashes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashes

`func (o *FileBatchRequest) SetHashes(v []string)`

SetHashes sets Hashes field to given value.


### GetTier

`func (o *FileBatchRequest) GetTier() []TierFilter`

GetTier returns the Tier field if non-nil, zero value otherwise.

### GetTierOk

`func (o *FileBatchRequest) GetTierOk() (*[]TierFilter, bool)`

GetTierOk returns a tuple with the Tier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTier

`func (o *FileBatchRequest) SetTier(v []TierFilter)`

SetTier sets Tier field to given value.

### HasTier

`func (o *FileBatchRequest) HasTier() bool`

HasTier returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


