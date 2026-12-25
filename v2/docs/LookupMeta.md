# LookupMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Coverage** | Pointer to [**Coverage**](Coverage.md) | Which ecosystem, and for a distro which release, answered. An empty vulnerabilities[] is a clean result only with decided: true and the ecosystem covered; with decided: false nothing answered for the version, however covered the ecosystem. | [optional] 
**Decided** | **bool** | True when data holds the answer for this version: an exact match, or a distro&#39;s package match, where the release&#39;s range statements decide any version. False when nothing answered for the version: a language package match (other versions are known, this one is not) or none. A client branches on this, not on match and the ecosystem&#39;s kind. | 
**Match** | **string** | How much was known (the layout&#39;s levels): exact, this version has a stored document; package, the package is known but not this version as a document (a distro answer decided from its release&#39;s range statements, with a record in data; a language miss, with none); none, nothing in a covered ecosystem answered. Decided says which of the two a package match is. | 
**Query** | [**Query**](Query.md) | what was searched (query.go) | 
**Timestamp** | **time.Time** | time of the transaction | 
**TotalDocuments** | **int32** | package records in data | 
**Undetermined** | **[]string** | CVEs with a statement whose bounds could not be compared with this version. They are never reported as clean. | 

## Methods

### NewLookupMeta

`func NewLookupMeta(decided bool, match string, query Query, timestamp time.Time, totalDocuments int32, undetermined []string, ) *LookupMeta`

NewLookupMeta instantiates a new LookupMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLookupMetaWithDefaults

`func NewLookupMetaWithDefaults() *LookupMeta`

NewLookupMetaWithDefaults instantiates a new LookupMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCoverage

`func (o *LookupMeta) GetCoverage() Coverage`

GetCoverage returns the Coverage field if non-nil, zero value otherwise.

### GetCoverageOk

`func (o *LookupMeta) GetCoverageOk() (*Coverage, bool)`

GetCoverageOk returns a tuple with the Coverage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoverage

`func (o *LookupMeta) SetCoverage(v Coverage)`

SetCoverage sets Coverage field to given value.

### HasCoverage

`func (o *LookupMeta) HasCoverage() bool`

HasCoverage returns a boolean if a field has been set.

### GetDecided

`func (o *LookupMeta) GetDecided() bool`

GetDecided returns the Decided field if non-nil, zero value otherwise.

### GetDecidedOk

`func (o *LookupMeta) GetDecidedOk() (*bool, bool)`

GetDecidedOk returns a tuple with the Decided field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecided

`func (o *LookupMeta) SetDecided(v bool)`

SetDecided sets Decided field to given value.


### GetMatch

`func (o *LookupMeta) GetMatch() string`

GetMatch returns the Match field if non-nil, zero value otherwise.

### GetMatchOk

`func (o *LookupMeta) GetMatchOk() (*string, bool)`

GetMatchOk returns a tuple with the Match field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatch

`func (o *LookupMeta) SetMatch(v string)`

SetMatch sets Match field to given value.


### GetQuery

`func (o *LookupMeta) GetQuery() Query`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *LookupMeta) GetQueryOk() (*Query, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *LookupMeta) SetQuery(v Query)`

SetQuery sets Query field to given value.


### GetTimestamp

`func (o *LookupMeta) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *LookupMeta) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *LookupMeta) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.


### GetTotalDocuments

`func (o *LookupMeta) GetTotalDocuments() int32`

GetTotalDocuments returns the TotalDocuments field if non-nil, zero value otherwise.

### GetTotalDocumentsOk

`func (o *LookupMeta) GetTotalDocumentsOk() (*int32, bool)`

GetTotalDocumentsOk returns a tuple with the TotalDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDocuments

`func (o *LookupMeta) SetTotalDocuments(v int32)`

SetTotalDocuments sets TotalDocuments field to given value.


### GetUndetermined

`func (o *LookupMeta) GetUndetermined() []string`

GetUndetermined returns the Undetermined field if non-nil, zero value otherwise.

### GetUndeterminedOk

`func (o *LookupMeta) GetUndeterminedOk() (*[]string, bool)`

GetUndeterminedOk returns a tuple with the Undetermined field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUndetermined

`func (o *LookupMeta) SetUndetermined(v []string)`

SetUndetermined sets Undetermined field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


