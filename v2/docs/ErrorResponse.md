# ErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | Stable across messages and releases; new values may be added, none renamed within v1. &#x60;purl_invalid&#x60;, &#x60;hash_invalid&#x60;: the input does not parse (&#x60;details.purl&#x60; / &#x60;details.hash&#x60;). &#x60;query_invalid&#x60;: a query parameter&#39;s value (&#x60;details.param&#x60;). &#x60;request_invalid&#x60;: the request&#39;s shape, such as both or neither of &#x60;purl&#x60; and &#x60;hash&#x60;, or an unreadable body. &#x60;batch_too_large&#x60;: more inputs than the batch limit, or answers holding more than 150,000 vulnerabilities. &#x60;id_invalid&#x60;: a vulnerability id that is not a CVE id (422, &#x60;details.id&#x60;). &#x60;ecosystem_not_covered&#x60;: a purl type or ecosystem id the catalog does not list (422, &#x60;details.purl&#x60; or &#x60;details.ecosystem&#x60;). &#x60;not_found&#x60;: an ecosystem with no dataset to browse or back up (404, &#x60;details.ecosystem&#x60;). &#x60;unauthorized&#x60; (401), &#x60;role_required&#x60; (402: the Package Intelligence role). &#x60;dataset_unavailable&#x60;: a dataset is loading or not configured (503). &#x60;internal&#x60; (5xx). | 
**Details** | Pointer to **map[string]string** | What the code is about, when the handler knows it: &#x60;purl&#x60;, &#x60;hash&#x60;, &#x60;param&#x60; (the query parameter), &#x60;id&#x60; or &#x60;ecosystem&#x60;. Absent otherwise. | [optional] 
**Error** | **bool** |  | 
**Errors** | **[]string** |  | 

## Methods

### NewErrorResponse

`func NewErrorResponse(code string, error_ bool, errors []string, ) *ErrorResponse`

NewErrorResponse instantiates a new ErrorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewErrorResponseWithDefaults

`func NewErrorResponseWithDefaults() *ErrorResponse`

NewErrorResponseWithDefaults instantiates a new ErrorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *ErrorResponse) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ErrorResponse) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ErrorResponse) SetCode(v string)`

SetCode sets Code field to given value.


### GetDetails

`func (o *ErrorResponse) GetDetails() map[string]string`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *ErrorResponse) GetDetailsOk() (*map[string]string, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *ErrorResponse) SetDetails(v map[string]string)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *ErrorResponse) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetError

`func (o *ErrorResponse) GetError() bool`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ErrorResponse) GetErrorOk() (*bool, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ErrorResponse) SetError(v bool)`

SetError sets Error field to given value.


### GetErrors

`func (o *ErrorResponse) GetErrors() []string`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *ErrorResponse) GetErrorsOk() (*[]string, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *ErrorResponse) SetErrors(v []string)`

SetErrors sets Errors field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


