# AddIOCInputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | What the indicator means | 
**Source** | Pointer to **string** | Where in the binary it was found, usually a hex address | [optional] 
**Type** | **string** | Indicator type | 
**Value** | **string** | The indicator itself | 

## Methods

### NewAddIOCInputBody

`func NewAddIOCInputBody(description string, type_ string, value string, ) *AddIOCInputBody`

NewAddIOCInputBody instantiates a new AddIOCInputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddIOCInputBodyWithDefaults

`func NewAddIOCInputBodyWithDefaults() *AddIOCInputBody`

NewAddIOCInputBodyWithDefaults instantiates a new AddIOCInputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *AddIOCInputBody) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AddIOCInputBody) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AddIOCInputBody) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetSource

`func (o *AddIOCInputBody) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AddIOCInputBody) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AddIOCInputBody) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *AddIOCInputBody) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetType

`func (o *AddIOCInputBody) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AddIOCInputBody) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AddIOCInputBody) SetType(v string)`

SetType sets Type field to given value.


### GetValue

`func (o *AddIOCInputBody) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AddIOCInputBody) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AddIOCInputBody) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


