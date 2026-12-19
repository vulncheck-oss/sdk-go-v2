# StoredPackageVulnerabilitiesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Arch** | Pointer to **string** |  | [optional] 
**Detection** | Pointer to **string** | The CVE id. | [optional] 
**FixedVersion** | Pointer to **string** |  | [optional] 
**Remediation** | Pointer to **string** | Why there is no fix: &#x60;wontfix&#x60;, &#x60;deferred&#x60; or &#x60;investigating&#x60;. | [optional] 
**Subscription** | Pointer to **string** | The paid channel that ships the fix, when one does. | [optional] 

## Methods

### NewStoredPackageVulnerabilitiesInner

`func NewStoredPackageVulnerabilitiesInner() *StoredPackageVulnerabilitiesInner`

NewStoredPackageVulnerabilitiesInner instantiates a new StoredPackageVulnerabilitiesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoredPackageVulnerabilitiesInnerWithDefaults

`func NewStoredPackageVulnerabilitiesInnerWithDefaults() *StoredPackageVulnerabilitiesInner`

NewStoredPackageVulnerabilitiesInnerWithDefaults instantiates a new StoredPackageVulnerabilitiesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArch

`func (o *StoredPackageVulnerabilitiesInner) GetArch() string`

GetArch returns the Arch field if non-nil, zero value otherwise.

### GetArchOk

`func (o *StoredPackageVulnerabilitiesInner) GetArchOk() (*string, bool)`

GetArchOk returns a tuple with the Arch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArch

`func (o *StoredPackageVulnerabilitiesInner) SetArch(v string)`

SetArch sets Arch field to given value.

### HasArch

`func (o *StoredPackageVulnerabilitiesInner) HasArch() bool`

HasArch returns a boolean if a field has been set.

### GetDetection

`func (o *StoredPackageVulnerabilitiesInner) GetDetection() string`

GetDetection returns the Detection field if non-nil, zero value otherwise.

### GetDetectionOk

`func (o *StoredPackageVulnerabilitiesInner) GetDetectionOk() (*string, bool)`

GetDetectionOk returns a tuple with the Detection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetection

`func (o *StoredPackageVulnerabilitiesInner) SetDetection(v string)`

SetDetection sets Detection field to given value.

### HasDetection

`func (o *StoredPackageVulnerabilitiesInner) HasDetection() bool`

HasDetection returns a boolean if a field has been set.

### GetFixedVersion

`func (o *StoredPackageVulnerabilitiesInner) GetFixedVersion() string`

GetFixedVersion returns the FixedVersion field if non-nil, zero value otherwise.

### GetFixedVersionOk

`func (o *StoredPackageVulnerabilitiesInner) GetFixedVersionOk() (*string, bool)`

GetFixedVersionOk returns a tuple with the FixedVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedVersion

`func (o *StoredPackageVulnerabilitiesInner) SetFixedVersion(v string)`

SetFixedVersion sets FixedVersion field to given value.

### HasFixedVersion

`func (o *StoredPackageVulnerabilitiesInner) HasFixedVersion() bool`

HasFixedVersion returns a boolean if a field has been set.

### GetRemediation

`func (o *StoredPackageVulnerabilitiesInner) GetRemediation() string`

GetRemediation returns the Remediation field if non-nil, zero value otherwise.

### GetRemediationOk

`func (o *StoredPackageVulnerabilitiesInner) GetRemediationOk() (*string, bool)`

GetRemediationOk returns a tuple with the Remediation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemediation

`func (o *StoredPackageVulnerabilitiesInner) SetRemediation(v string)`

SetRemediation sets Remediation field to given value.

### HasRemediation

`func (o *StoredPackageVulnerabilitiesInner) HasRemediation() bool`

HasRemediation returns a boolean if a field has been set.

### GetSubscription

`func (o *StoredPackageVulnerabilitiesInner) GetSubscription() string`

GetSubscription returns the Subscription field if non-nil, zero value otherwise.

### GetSubscriptionOk

`func (o *StoredPackageVulnerabilitiesInner) GetSubscriptionOk() (*string, bool)`

GetSubscriptionOk returns a tuple with the Subscription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscription

`func (o *StoredPackageVulnerabilitiesInner) SetSubscription(v string)`

SetSubscription sets Subscription field to given value.

### HasSubscription

`func (o *StoredPackageVulnerabilitiesInner) HasSubscription() bool`

HasSubscription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


