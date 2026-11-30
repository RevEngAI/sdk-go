# ToolCallProgressData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**ToolCallId** | Pointer to **string** |  | [optional] 
**Updated** | Pointer to [**[]EntityUpdate**](EntityUpdate.md) |  | [optional] 

## Methods

### NewToolCallProgressData

`func NewToolCallProgressData() *ToolCallProgressData`

NewToolCallProgressData instantiates a new ToolCallProgressData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewToolCallProgressDataWithDefaults

`func NewToolCallProgressDataWithDefaults() *ToolCallProgressData`

NewToolCallProgressDataWithDefaults instantiates a new ToolCallProgressData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *ToolCallProgressData) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ToolCallProgressData) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ToolCallProgressData) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ToolCallProgressData) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetToolCallId

`func (o *ToolCallProgressData) GetToolCallId() string`

GetToolCallId returns the ToolCallId field if non-nil, zero value otherwise.

### GetToolCallIdOk

`func (o *ToolCallProgressData) GetToolCallIdOk() (*string, bool)`

GetToolCallIdOk returns a tuple with the ToolCallId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolCallId

`func (o *ToolCallProgressData) SetToolCallId(v string)`

SetToolCallId sets ToolCallId field to given value.

### HasToolCallId

`func (o *ToolCallProgressData) HasToolCallId() bool`

HasToolCallId returns a boolean if a field has been set.

### GetUpdated

`func (o *ToolCallProgressData) GetUpdated() []EntityUpdate`

GetUpdated returns the Updated field if non-nil, zero value otherwise.

### GetUpdatedOk

`func (o *ToolCallProgressData) GetUpdatedOk() (*[]EntityUpdate, bool)`

GetUpdatedOk returns a tuple with the Updated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdated

`func (o *ToolCallProgressData) SetUpdated(v []EntityUpdate)`

SetUpdated sets Updated field to given value.

### HasUpdated

`func (o *ToolCallProgressData) HasUpdated() bool`

HasUpdated returns a boolean if a field has been set.

### SetUpdatedNil

`func (o *ToolCallProgressData) SetUpdatedNil(b bool)`

 SetUpdatedNil sets the value for Updated to be an explicit nil

### UnsetUpdated
`func (o *ToolCallProgressData) UnsetUpdated()`

UnsetUpdated ensures that no value is present for Updated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


