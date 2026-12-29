# ChatDelta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Delta** | **string** |  | 
**MessageId** | **string** |  | 
**Offset** | **int64** | Where delta starts in the message&#39;s text, in UTF-16 code units. | 

## Methods

### NewChatDelta

`func NewChatDelta(delta string, messageId string, offset int64, ) *ChatDelta`

NewChatDelta instantiates a new ChatDelta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChatDeltaWithDefaults

`func NewChatDeltaWithDefaults() *ChatDelta`

NewChatDeltaWithDefaults instantiates a new ChatDelta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDelta

`func (o *ChatDelta) GetDelta() string`

GetDelta returns the Delta field if non-nil, zero value otherwise.

### GetDeltaOk

`func (o *ChatDelta) GetDeltaOk() (*string, bool)`

GetDeltaOk returns a tuple with the Delta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelta

`func (o *ChatDelta) SetDelta(v string)`

SetDelta sets Delta field to given value.


### GetMessageId

`func (o *ChatDelta) GetMessageId() string`

GetMessageId returns the MessageId field if non-nil, zero value otherwise.

### GetMessageIdOk

`func (o *ChatDelta) GetMessageIdOk() (*string, bool)`

GetMessageIdOk returns a tuple with the MessageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageId

`func (o *ChatDelta) SetMessageId(v string)`

SetMessageId sets MessageId field to given value.


### GetOffset

`func (o *ChatDelta) GetOffset() int64`

GetOffset returns the Offset field if non-nil, zero value otherwise.

### GetOffsetOk

`func (o *ChatDelta) GetOffsetOk() (*int64, bool)`

GetOffsetOk returns a tuple with the Offset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffset

`func (o *ChatDelta) SetOffset(v int64)`

SetOffset sets Offset field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


