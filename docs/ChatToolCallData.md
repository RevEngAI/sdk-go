# ChatToolCallData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Args** | **string** | The arguments as the model wrote them, normally a JSON object. | 
**Name** | **string** |  | 
**ToolCallId** | **string** |  | 

## Methods

### NewChatToolCallData

`func NewChatToolCallData(args string, name string, toolCallId string, ) *ChatToolCallData`

NewChatToolCallData instantiates a new ChatToolCallData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChatToolCallDataWithDefaults

`func NewChatToolCallDataWithDefaults() *ChatToolCallData`

NewChatToolCallDataWithDefaults instantiates a new ChatToolCallData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArgs

`func (o *ChatToolCallData) GetArgs() string`

GetArgs returns the Args field if non-nil, zero value otherwise.

### GetArgsOk

`func (o *ChatToolCallData) GetArgsOk() (*string, bool)`

GetArgsOk returns a tuple with the Args field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArgs

`func (o *ChatToolCallData) SetArgs(v string)`

SetArgs sets Args field to given value.


### GetName

`func (o *ChatToolCallData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ChatToolCallData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ChatToolCallData) SetName(v string)`

SetName sets Name field to given value.


### GetToolCallId

`func (o *ChatToolCallData) GetToolCallId() string`

GetToolCallId returns the ToolCallId field if non-nil, zero value otherwise.

### GetToolCallIdOk

`func (o *ChatToolCallData) GetToolCallIdOk() (*string, bool)`

GetToolCallIdOk returns a tuple with the ToolCallId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolCallId

`func (o *ChatToolCallData) SetToolCallId(v string)`

SetToolCallId sets ToolCallId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


