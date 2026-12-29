# ChatToolConfirmationData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**State** | **string** |  | 
**ToolCallId** | **string** |  | 

## Methods

### NewChatToolConfirmationData

`func NewChatToolConfirmationData(state string, toolCallId string, ) *ChatToolConfirmationData`

NewChatToolConfirmationData instantiates a new ChatToolConfirmationData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChatToolConfirmationDataWithDefaults

`func NewChatToolConfirmationDataWithDefaults() *ChatToolConfirmationData`

NewChatToolConfirmationDataWithDefaults instantiates a new ChatToolConfirmationData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *ChatToolConfirmationData) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ChatToolConfirmationData) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ChatToolConfirmationData) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ChatToolConfirmationData) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetState

`func (o *ChatToolConfirmationData) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ChatToolConfirmationData) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ChatToolConfirmationData) SetState(v string)`

SetState sets State field to given value.


### GetToolCallId

`func (o *ChatToolConfirmationData) GetToolCallId() string`

GetToolCallId returns the ToolCallId field if non-nil, zero value otherwise.

### GetToolCallIdOk

`func (o *ChatToolConfirmationData) GetToolCallIdOk() (*string, bool)`

GetToolCallIdOk returns a tuple with the ToolCallId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolCallId

`func (o *ChatToolConfirmationData) SetToolCallId(v string)`

SetToolCallId sets ToolCallId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


