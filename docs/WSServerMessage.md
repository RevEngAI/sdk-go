# WSServerMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Event** | [**InvestigationEventItem**](InvestigationEventItem.md) |  | 
**InvestigationId** | **int64** | The investigation the failed frame was about. Absent when the frame could not be read. | 
**Type** | **string** |  | 
**Data** | [**ChatDelta**](ChatDelta.md) | Part of a chat reply as it is written. Never stored: a client that misses one waits for the reply&#39;s chat.message event. | 
**Reason** | **string** | access_revoked: the caller can no longer see the investigation. | 
**Code** | **string** |  | 

## Methods

### NewWSServerMessage

`func NewWSServerMessage(event InvestigationEventItem, investigationId int64, type_ string, data ChatDelta, reason string, code string, ) *WSServerMessage`

NewWSServerMessage instantiates a new WSServerMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWSServerMessageWithDefaults

`func NewWSServerMessageWithDefaults() *WSServerMessage`

NewWSServerMessageWithDefaults instantiates a new WSServerMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEvent

`func (o *WSServerMessage) GetEvent() InvestigationEventItem`

GetEvent returns the Event field if non-nil, zero value otherwise.

### GetEventOk

`func (o *WSServerMessage) GetEventOk() (*InvestigationEventItem, bool)`

GetEventOk returns a tuple with the Event field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvent

`func (o *WSServerMessage) SetEvent(v InvestigationEventItem)`

SetEvent sets Event field to given value.


### GetInvestigationId

`func (o *WSServerMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *WSServerMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *WSServerMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetType

`func (o *WSServerMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *WSServerMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *WSServerMessage) SetType(v string)`

SetType sets Type field to given value.


### GetData

`func (o *WSServerMessage) GetData() ChatDelta`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *WSServerMessage) GetDataOk() (*ChatDelta, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *WSServerMessage) SetData(v ChatDelta)`

SetData sets Data field to given value.


### GetReason

`func (o *WSServerMessage) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *WSServerMessage) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *WSServerMessage) SetReason(v string)`

SetReason sets Reason field to given value.


### GetCode

`func (o *WSServerMessage) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *WSServerMessage) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *WSServerMessage) SetCode(v string)`

SetCode sets Code field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


