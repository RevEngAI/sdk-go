# SseEventToolConfirmationAnsweredData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Data** | [**ToolConfirmationAnsweredData**](ToolConfirmationAnsweredData.md) | The payload of the event named in type. | 
**EventId** | **int64** | The stored event&#39;s ID, the same as the SSE id field. Pass the last one received as last_event_id to resume after a reconnection. | 
**SourceRunId** | Pointer to **string** |  | [optional] 
**Type** | **string** | The event name, the same as the SSE event field. | 

## Methods

### NewSseEventToolConfirmationAnsweredData

`func NewSseEventToolConfirmationAnsweredData(data ToolConfirmationAnsweredData, eventId int64, type_ string, ) *SseEventToolConfirmationAnsweredData`

NewSseEventToolConfirmationAnsweredData instantiates a new SseEventToolConfirmationAnsweredData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSseEventToolConfirmationAnsweredDataWithDefaults

`func NewSseEventToolConfirmationAnsweredDataWithDefaults() *SseEventToolConfirmationAnsweredData`

NewSseEventToolConfirmationAnsweredDataWithDefaults instantiates a new SseEventToolConfirmationAnsweredData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetData

`func (o *SseEventToolConfirmationAnsweredData) GetData() ToolConfirmationAnsweredData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *SseEventToolConfirmationAnsweredData) GetDataOk() (*ToolConfirmationAnsweredData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *SseEventToolConfirmationAnsweredData) SetData(v ToolConfirmationAnsweredData)`

SetData sets Data field to given value.


### GetEventId

`func (o *SseEventToolConfirmationAnsweredData) GetEventId() int64`

GetEventId returns the EventId field if non-nil, zero value otherwise.

### GetEventIdOk

`func (o *SseEventToolConfirmationAnsweredData) GetEventIdOk() (*int64, bool)`

GetEventIdOk returns a tuple with the EventId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventId

`func (o *SseEventToolConfirmationAnsweredData) SetEventId(v int64)`

SetEventId sets EventId field to given value.


### GetSourceRunId

`func (o *SseEventToolConfirmationAnsweredData) GetSourceRunId() string`

GetSourceRunId returns the SourceRunId field if non-nil, zero value otherwise.

### GetSourceRunIdOk

`func (o *SseEventToolConfirmationAnsweredData) GetSourceRunIdOk() (*string, bool)`

GetSourceRunIdOk returns a tuple with the SourceRunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRunId

`func (o *SseEventToolConfirmationAnsweredData) SetSourceRunId(v string)`

SetSourceRunId sets SourceRunId field to given value.

### HasSourceRunId

`func (o *SseEventToolConfirmationAnsweredData) HasSourceRunId() bool`

HasSourceRunId returns a boolean if a field has been set.

### GetType

`func (o *SseEventToolConfirmationAnsweredData) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SseEventToolConfirmationAnsweredData) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SseEventToolConfirmationAnsweredData) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


