# WSClientMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AfterSeq** | **int64** | Send events with a seq greater than this. Pass the last seq the client has, or the investigation&#39;s head_seq to receive only new events. | 
**InvestigationId** | **int64** |  | 
**Type** | **string** |  | 

## Methods

### NewWSClientMessage

`func NewWSClientMessage(afterSeq int64, investigationId int64, type_ string, ) *WSClientMessage`

NewWSClientMessage instantiates a new WSClientMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWSClientMessageWithDefaults

`func NewWSClientMessageWithDefaults() *WSClientMessage`

NewWSClientMessageWithDefaults instantiates a new WSClientMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAfterSeq

`func (o *WSClientMessage) GetAfterSeq() int64`

GetAfterSeq returns the AfterSeq field if non-nil, zero value otherwise.

### GetAfterSeqOk

`func (o *WSClientMessage) GetAfterSeqOk() (*int64, bool)`

GetAfterSeqOk returns a tuple with the AfterSeq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAfterSeq

`func (o *WSClientMessage) SetAfterSeq(v int64)`

SetAfterSeq sets AfterSeq field to given value.


### GetInvestigationId

`func (o *WSClientMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *WSClientMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *WSClientMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetType

`func (o *WSClientMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *WSClientMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *WSClientMessage) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


