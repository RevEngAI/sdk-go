# UnsubscribeMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestigationId** | **int64** |  | 
**Type** | **string** |  | 

## Methods

### NewUnsubscribeMessage

`func NewUnsubscribeMessage(investigationId int64, type_ string, ) *UnsubscribeMessage`

NewUnsubscribeMessage instantiates a new UnsubscribeMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUnsubscribeMessageWithDefaults

`func NewUnsubscribeMessageWithDefaults() *UnsubscribeMessage`

NewUnsubscribeMessageWithDefaults instantiates a new UnsubscribeMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInvestigationId

`func (o *UnsubscribeMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *UnsubscribeMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *UnsubscribeMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetType

`func (o *UnsubscribeMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UnsubscribeMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UnsubscribeMessage) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


