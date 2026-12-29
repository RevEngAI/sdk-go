# UpdateIOCInputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** | New description of what the indicator means. Omit to keep the current one. | [optional] 
**Source** | Pointer to **string** | New address in the binary where it was found, usually hex. Omit to keep the current one. | [optional] 
**Type** | Pointer to **string** | New indicator type. Omit to keep the current one. | [optional] 
**Value** | Pointer to **string** | New indicator. Omit to keep the current one. | [optional] 

## Methods

### NewUpdateIOCInputBody

`func NewUpdateIOCInputBody() *UpdateIOCInputBody`

NewUpdateIOCInputBody instantiates a new UpdateIOCInputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateIOCInputBodyWithDefaults

`func NewUpdateIOCInputBodyWithDefaults() *UpdateIOCInputBody`

NewUpdateIOCInputBodyWithDefaults instantiates a new UpdateIOCInputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *UpdateIOCInputBody) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateIOCInputBody) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateIOCInputBody) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateIOCInputBody) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSource

`func (o *UpdateIOCInputBody) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *UpdateIOCInputBody) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *UpdateIOCInputBody) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *UpdateIOCInputBody) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetType

`func (o *UpdateIOCInputBody) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateIOCInputBody) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateIOCInputBody) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *UpdateIOCInputBody) HasType() bool`

HasType returns a boolean if a field has been set.

### GetValue

`func (o *UpdateIOCInputBody) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *UpdateIOCInputBody) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *UpdateIOCInputBody) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *UpdateIOCInputBody) HasValue() bool`

HasValue returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


