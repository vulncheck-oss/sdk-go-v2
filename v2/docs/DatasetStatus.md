# DatasetStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackupPublished** | Pointer to **time.Time** | When the ecosystem&#39;s published backup was generated (&#x60;generated_at&#x60; on &#x60;GET /ecosystems/{eco}/backup&#x60;), absent when no copy is published. The row&#39;s status never speaks for the backup: a counted row whose copy is older than seven days, or missing while the catalog row says &#x60;features.browse: true&#x60;, is listed in degraded_by with its status untouched, so a row that is ok with no unavailable_modes and listed there is late for its backup. | [optional] 
**Ecosystem** | **string** |  | 
**LastPublished** | Pointer to **time.Time** |  | [optional] 
**Status** | [**DatasetHealth**](DatasetHealth.md) |  | 
**UnavailableModes** | Pointer to **[]string** | The modes of a loaded dataset that answer 503 although the rest of it answers: &#x60;cve&#x60; on &#x60;files&#x60; when the dataset was loaded by a tool that predates the CVE index, so &#x60;GET /files?cve&#x3D;&#x60; is a 503 until it is loaded again with the current tool. Absent when every mode answers. A row with any is counted as not ok for the product&#39;s word and listed in degraded_by, whatever its own status says. | [optional] 

## Methods

### NewDatasetStatus

`func NewDatasetStatus(ecosystem string, status DatasetHealth, ) *DatasetStatus`

NewDatasetStatus instantiates a new DatasetStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDatasetStatusWithDefaults

`func NewDatasetStatusWithDefaults() *DatasetStatus`

NewDatasetStatusWithDefaults instantiates a new DatasetStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackupPublished

`func (o *DatasetStatus) GetBackupPublished() time.Time`

GetBackupPublished returns the BackupPublished field if non-nil, zero value otherwise.

### GetBackupPublishedOk

`func (o *DatasetStatus) GetBackupPublishedOk() (*time.Time, bool)`

GetBackupPublishedOk returns a tuple with the BackupPublished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackupPublished

`func (o *DatasetStatus) SetBackupPublished(v time.Time)`

SetBackupPublished sets BackupPublished field to given value.

### HasBackupPublished

`func (o *DatasetStatus) HasBackupPublished() bool`

HasBackupPublished returns a boolean if a field has been set.

### GetEcosystem

`func (o *DatasetStatus) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *DatasetStatus) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *DatasetStatus) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetLastPublished

`func (o *DatasetStatus) GetLastPublished() time.Time`

GetLastPublished returns the LastPublished field if non-nil, zero value otherwise.

### GetLastPublishedOk

`func (o *DatasetStatus) GetLastPublishedOk() (*time.Time, bool)`

GetLastPublishedOk returns a tuple with the LastPublished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastPublished

`func (o *DatasetStatus) SetLastPublished(v time.Time)`

SetLastPublished sets LastPublished field to given value.

### HasLastPublished

`func (o *DatasetStatus) HasLastPublished() bool`

HasLastPublished returns a boolean if a field has been set.

### GetStatus

`func (o *DatasetStatus) GetStatus() DatasetHealth`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DatasetStatus) GetStatusOk() (*DatasetHealth, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DatasetStatus) SetStatus(v DatasetHealth)`

SetStatus sets Status field to given value.


### GetUnavailableModes

`func (o *DatasetStatus) GetUnavailableModes() []string`

GetUnavailableModes returns the UnavailableModes field if non-nil, zero value otherwise.

### GetUnavailableModesOk

`func (o *DatasetStatus) GetUnavailableModesOk() (*[]string, bool)`

GetUnavailableModesOk returns a tuple with the UnavailableModes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnavailableModes

`func (o *DatasetStatus) SetUnavailableModes(v []string)`

SetUnavailableModes sets UnavailableModes field to given value.

### HasUnavailableModes

`func (o *DatasetStatus) HasUnavailableModes() bool`

HasUnavailableModes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


