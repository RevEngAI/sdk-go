# UnsubscribedMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestigationId** | **int64** |  | 
**Reason** | **string** | access_revoked: the caller can no longer see the investigation. | 
**Type** | **string** |  | 

## Methods

### NewUnsubscribedMessage

`func NewUnsubscribedMessage(investigationId int64, reason string, type_ string, ) *UnsubscribedMessage`

NewUnsubscribedMessage instantiates a new UnsubscribedMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUnsubscribedMessageWithDefaults

`func NewUnsubscribedMessageWithDefaults() *UnsubscribedMessage`

NewUnsubscribedMessageWithDefaults instantiates a new UnsubscribedMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInvestigationId

`func (o *UnsubscribedMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *UnsubscribedMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *UnsubscribedMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetReason

`func (o *UnsubscribedMessage) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *UnsubscribedMessage) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *UnsubscribedMessage) SetReason(v string)`

SetReason sets Reason field to given value.


### GetType

`func (o *UnsubscribedMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UnsubscribedMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UnsubscribedMessage) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


