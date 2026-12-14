# SubscribedMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestigationId** | **int64** |  | 
**Type** | **string** |  | 

## Methods

### NewSubscribedMessage

`func NewSubscribedMessage(investigationId int64, type_ string, ) *SubscribedMessage`

NewSubscribedMessage instantiates a new SubscribedMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSubscribedMessageWithDefaults

`func NewSubscribedMessageWithDefaults() *SubscribedMessage`

NewSubscribedMessageWithDefaults instantiates a new SubscribedMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInvestigationId

`func (o *SubscribedMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *SubscribedMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *SubscribedMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetType

`func (o *SubscribedMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SubscribedMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SubscribedMessage) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


