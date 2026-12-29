# ChatToolResultData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsError** | **bool** |  | 
**Result** | **string** |  | 
**ToolCallId** | **string** |  | 
**Updated** | Pointer to [**[]EntityUpdate**](EntityUpdate.md) |  | [optional] 

## Methods

### NewChatToolResultData

`func NewChatToolResultData(isError bool, result string, toolCallId string, ) *ChatToolResultData`

NewChatToolResultData instantiates a new ChatToolResultData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChatToolResultDataWithDefaults

`func NewChatToolResultDataWithDefaults() *ChatToolResultData`

NewChatToolResultDataWithDefaults instantiates a new ChatToolResultData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsError

`func (o *ChatToolResultData) GetIsError() bool`

GetIsError returns the IsError field if non-nil, zero value otherwise.

### GetIsErrorOk

`func (o *ChatToolResultData) GetIsErrorOk() (*bool, bool)`

GetIsErrorOk returns a tuple with the IsError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsError

`func (o *ChatToolResultData) SetIsError(v bool)`

SetIsError sets IsError field to given value.


### GetResult

`func (o *ChatToolResultData) GetResult() string`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *ChatToolResultData) GetResultOk() (*string, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *ChatToolResultData) SetResult(v string)`

SetResult sets Result field to given value.


### GetToolCallId

`func (o *ChatToolResultData) GetToolCallId() string`

GetToolCallId returns the ToolCallId field if non-nil, zero value otherwise.

### GetToolCallIdOk

`func (o *ChatToolResultData) GetToolCallIdOk() (*string, bool)`

GetToolCallIdOk returns a tuple with the ToolCallId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolCallId

`func (o *ChatToolResultData) SetToolCallId(v string)`

SetToolCallId sets ToolCallId field to given value.


### GetUpdated

`func (o *ChatToolResultData) GetUpdated() []EntityUpdate`

GetUpdated returns the Updated field if non-nil, zero value otherwise.

### GetUpdatedOk

`func (o *ChatToolResultData) GetUpdatedOk() (*[]EntityUpdate, bool)`

GetUpdatedOk returns a tuple with the Updated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdated

`func (o *ChatToolResultData) SetUpdated(v []EntityUpdate)`

SetUpdated sets Updated field to given value.

### HasUpdated

`func (o *ChatToolResultData) HasUpdated() bool`

HasUpdated returns a boolean if a field has been set.

### SetUpdatedNil

`func (o *ChatToolResultData) SetUpdatedNil(b bool)`

 SetUpdatedNil sets the value for Updated to be an explicit nil

### UnsetUpdated
`func (o *ChatToolResultData) UnsetUpdated()`

UnsetUpdated ensures that no value is present for Updated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


