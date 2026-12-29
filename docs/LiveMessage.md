# LiveMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Data** | [**ChatDelta**](ChatDelta.md) | Part of a chat reply as it is written. Never stored: a client that misses one waits for the reply&#39;s chat.message event. | 
**InvestigationId** | **int64** |  | 
**Type** | **string** |  | 

## Methods

### NewLiveMessage

`func NewLiveMessage(data ChatDelta, investigationId int64, type_ string, ) *LiveMessage`

NewLiveMessage instantiates a new LiveMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLiveMessageWithDefaults

`func NewLiveMessageWithDefaults() *LiveMessage`

NewLiveMessageWithDefaults instantiates a new LiveMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetData

`func (o *LiveMessage) GetData() ChatDelta`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *LiveMessage) GetDataOk() (*ChatDelta, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *LiveMessage) SetData(v ChatDelta)`

SetData sets Data field to given value.


### GetInvestigationId

`func (o *LiveMessage) GetInvestigationId() int64`

GetInvestigationId returns the InvestigationId field if non-nil, zero value otherwise.

### GetInvestigationIdOk

`func (o *LiveMessage) GetInvestigationIdOk() (*int64, bool)`

GetInvestigationIdOk returns a tuple with the InvestigationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigationId

`func (o *LiveMessage) SetInvestigationId(v int64)`

SetInvestigationId sets InvestigationId field to given value.


### GetType

`func (o *LiveMessage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LiveMessage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LiveMessage) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


