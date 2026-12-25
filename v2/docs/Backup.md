# Backup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ecosystem** | **string** |  | 
**GeneratedAt** | **time.Time** | When the newest part was published. | 
**Parts** | [**[]BackupPart**](BackupPart.md) |  | 

## Methods

### NewBackup

`func NewBackup(ecosystem string, generatedAt time.Time, parts []BackupPart, ) *Backup`

NewBackup instantiates a new Backup object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBackupWithDefaults

`func NewBackupWithDefaults() *Backup`

NewBackupWithDefaults instantiates a new Backup object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEcosystem

`func (o *Backup) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *Backup) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *Backup) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetGeneratedAt

`func (o *Backup) GetGeneratedAt() time.Time`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *Backup) GetGeneratedAtOk() (*time.Time, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *Backup) SetGeneratedAt(v time.Time)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetParts

`func (o *Backup) GetParts() []BackupPart`

GetParts returns the Parts field if non-nil, zero value otherwise.

### GetPartsOk

`func (o *Backup) GetPartsOk() (*[]BackupPart, bool)`

GetPartsOk returns a tuple with the Parts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParts

`func (o *Backup) SetParts(v []BackupPart)`

SetParts sets Parts field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


