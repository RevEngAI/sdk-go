# ChatRunData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to **string** |  | [optional] 
**State** | **string** |  | 

## Methods

### NewChatRunData

`func NewChatRunData(state string, ) *ChatRunData`

NewChatRunData instantiates a new ChatRunData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChatRunDataWithDefaults

`func NewChatRunDataWithDefaults() *ChatRunData`

NewChatRunDataWithDefaults instantiates a new ChatRunData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *ChatRunData) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ChatRunData) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ChatRunData) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ChatRunData) HasError() bool`

HasError returns a boolean if a field has been set.

### GetState

`func (o *ChatRunData) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ChatRunData) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ChatRunData) SetState(v string)`

SetState sets State field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


