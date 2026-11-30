# CapabilityImplementation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Capability** | **string** | Capability this summary describes | 
**Code** | Pointer to **string** | Lines of the listing that implement this capability. Absent when the run did not record a snippet. | [optional] 
**FinishLine** | Pointer to **int64** | Last line of the snippet in its listing, 1-based and inclusive. Absent when the run did not record a snippet. | [optional] 
**StartingLine** | Pointer to **int64** | First line of the snippet in its listing, 1-based. Absent when the run did not record a snippet. | [optional] 
**Summary** | **string** | How the function implements this capability | 
**Type** | Pointer to **string** | Listing the snippet was taken from. Absent when the run did not record a snippet. | [optional] 

## Methods

### NewCapabilityImplementation

`func NewCapabilityImplementation(capability string, summary string, ) *CapabilityImplementation`

NewCapabilityImplementation instantiates a new CapabilityImplementation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCapabilityImplementationWithDefaults

`func NewCapabilityImplementationWithDefaults() *CapabilityImplementation`

NewCapabilityImplementationWithDefaults instantiates a new CapabilityImplementation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCapability

`func (o *CapabilityImplementation) GetCapability() string`

GetCapability returns the Capability field if non-nil, zero value otherwise.

### GetCapabilityOk

`func (o *CapabilityImplementation) GetCapabilityOk() (*string, bool)`

GetCapabilityOk returns a tuple with the Capability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapability

`func (o *CapabilityImplementation) SetCapability(v string)`

SetCapability sets Capability field to given value.


### GetCode

`func (o *CapabilityImplementation) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *CapabilityImplementation) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *CapabilityImplementation) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *CapabilityImplementation) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetFinishLine

`func (o *CapabilityImplementation) GetFinishLine() int64`

GetFinishLine returns the FinishLine field if non-nil, zero value otherwise.

### GetFinishLineOk

`func (o *CapabilityImplementation) GetFinishLineOk() (*int64, bool)`

GetFinishLineOk returns a tuple with the FinishLine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishLine

`func (o *CapabilityImplementation) SetFinishLine(v int64)`

SetFinishLine sets FinishLine field to given value.

### HasFinishLine

`func (o *CapabilityImplementation) HasFinishLine() bool`

HasFinishLine returns a boolean if a field has been set.

### GetStartingLine

`func (o *CapabilityImplementation) GetStartingLine() int64`

GetStartingLine returns the StartingLine field if non-nil, zero value otherwise.

### GetStartingLineOk

`func (o *CapabilityImplementation) GetStartingLineOk() (*int64, bool)`

GetStartingLineOk returns a tuple with the StartingLine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartingLine

`func (o *CapabilityImplementation) SetStartingLine(v int64)`

SetStartingLine sets StartingLine field to given value.

### HasStartingLine

`func (o *CapabilityImplementation) HasStartingLine() bool`

HasStartingLine returns a boolean if a field has been set.

### GetSummary

`func (o *CapabilityImplementation) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *CapabilityImplementation) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *CapabilityImplementation) SetSummary(v string)`

SetSummary sets Summary field to given value.


### GetType

`func (o *CapabilityImplementation) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CapabilityImplementation) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CapabilityImplementation) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *CapabilityImplementation) HasType() bool`

HasType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


