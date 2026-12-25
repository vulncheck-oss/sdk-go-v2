# FileDataset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ecosystems** | **[]string** | The purl types the file records span: the registries and upstream projects the build hashed (cargo, gem, generic, golang, npm, pypi today), never an OS ecosystem, since the dataset is built from upstream sources, not distro packages. A purl of any other type answers an empty 200, not a 422; the ecosystem filter accepts exactly these values. | 
**GeneratedAt** | **time.Time** | When the whole dataset was built: it is rebuilt whole, so this dates every record. | 
**Name** | **string** | The build the dataset came from. | 
**Rows** | **int32** | How many file rows the dataset holds. | 
**Tiers** | **[]string** | The evidence tiers the rows carry (see EvidenceTier), strongest first; a withheld reason served only under tier&#x3D;all follows the usual four. | 

## Methods

### NewFileDataset

`func NewFileDataset(ecosystems []string, generatedAt time.Time, name string, rows int32, tiers []string, ) *FileDataset`

NewFileDataset instantiates a new FileDataset object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileDatasetWithDefaults

`func NewFileDatasetWithDefaults() *FileDataset`

NewFileDatasetWithDefaults instantiates a new FileDataset object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEcosystems

`func (o *FileDataset) GetEcosystems() []string`

GetEcosystems returns the Ecosystems field if non-nil, zero value otherwise.

### GetEcosystemsOk

`func (o *FileDataset) GetEcosystemsOk() (*[]string, bool)`

GetEcosystemsOk returns a tuple with the Ecosystems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystems

`func (o *FileDataset) SetEcosystems(v []string)`

SetEcosystems sets Ecosystems field to given value.


### GetGeneratedAt

`func (o *FileDataset) GetGeneratedAt() time.Time`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *FileDataset) GetGeneratedAtOk() (*time.Time, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *FileDataset) SetGeneratedAt(v time.Time)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetName

`func (o *FileDataset) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FileDataset) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FileDataset) SetName(v string)`

SetName sets Name field to given value.


### GetRows

`func (o *FileDataset) GetRows() int32`

GetRows returns the Rows field if non-nil, zero value otherwise.

### GetRowsOk

`func (o *FileDataset) GetRowsOk() (*int32, bool)`

GetRowsOk returns a tuple with the Rows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRows

`func (o *FileDataset) SetRows(v int32)`

SetRows sets Rows field to given value.


### GetTiers

`func (o *FileDataset) GetTiers() []string`

GetTiers returns the Tiers field if non-nil, zero value otherwise.

### GetTiersOk

`func (o *FileDataset) GetTiersOk() (*[]string, bool)`

GetTiersOk returns a tuple with the Tiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTiers

`func (o *FileDataset) SetTiers(v []string)`

SetTiers sets Tiers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


