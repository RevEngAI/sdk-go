# EventMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Event** | [**InvestigationEventItem**](InvestigationEventItem.md) |  | 
**InvestigationId** | **int64** |  | 
**Type** | **string** |  | 

## Methods

### NewEventMessage

`func NewEventMessage(event InvestigationEventItem, investigationId int64, type_ string, ) *EventMessage`

NewEventMessage instantiates a new EventMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEventMessageWithDefaults

`func NewEventMessageWithDefaults() *EventMessage`

NewEventMessageWithDefaults instantiates a new EventMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEvent

`func (o *EventMessage) GetEvent() InvestigationEventItem`

GetEvent returns the Event field if non-nil, zero value otherwise.

### GetEventOk

`func (o *EventMessage) GetEventOk() (*InvestigationEventItem, bool)`

GetEventOk returns a tuple with the Event field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvent

`func (o *EventMessage) SetEvent(v InvestigationEventItem)`

SetEvent sets Event field to given value.


### GetInvestigationId

`func (o *EventMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *EventMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *EventMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetType

`func (o *EventMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *EventMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *EventMessage) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


