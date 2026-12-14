# SubscribeMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AfterSeq** | **int64** | Send events with a seq greater than this. Pass the last seq the client has, or the investigation&#39;s head_seq to receive only new events. | 
**InvestigationId** | **int64** |  | 
**Type** | **string** |  | 

## Methods

### NewSubscribeMessage

`func NewSubscribeMessage(afterSeq int64, investigationId int64, type_ string, ) *SubscribeMessage`

NewSubscribeMessage instantiates a new SubscribeMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSubscribeMessageWithDefaults

`func NewSubscribeMessageWithDefaults() *SubscribeMessage`

NewSubscribeMessageWithDefaults instantiates a new SubscribeMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAfterSeq

`func (o *SubscribeMessage) GetAfterSeq() int64`

GetAfterSeq returns the AfterSeq field if non-nil, zero value otherwise.

### GetAfterSeqOk

`func (o *SubscribeMessage) GetAfterSeqOk() (*int64, bool)`

GetAfterSeqOk returns a tuple with the AfterSeq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAfterSeq

`func (o *SubscribeMessage) SetAfterSeq(v int64)`

SetAfterSeq sets AfterSeq field to given value.


### GetInvestigationId

`func (o *SubscribeMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *SubscribeMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *SubscribeMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetType

`func (o *SubscribeMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SubscribeMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SubscribeMessage) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


