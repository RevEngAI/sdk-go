# EventActorBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**TaskId** | Pointer to **string** |  | [optional] 
**UserId** | Pointer to **int64** |  | [optional] 
**Username** | Pointer to **string** | The username of the user in user_id. Absent when there is no user, or the user no longer exists. | [optional] 

## Methods

### NewEventActorBody

`func NewEventActorBody(kind string, ) *EventActorBody`

NewEventActorBody instantiates a new EventActorBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEventActorBodyWithDefaults

`func NewEventActorBodyWithDefaults() *EventActorBody`

NewEventActorBodyWithDefaults instantiates a new EventActorBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *EventActorBody) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *EventActorBody) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *EventActorBody) SetKind(v string)`

SetKind sets Kind field to given value.


### GetTaskId

`func (o *EventActorBody) GetTaskId() string`

GetTaskId returns the TaskId field if non-nil, zero value otherwise.

### GetTaskIdOk

`func (o *EventActorBody) GetTaskIdOk() (*string, bool)`

GetTaskIdOk returns a tuple with the TaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskId

`func (o *EventActorBody) SetTaskId(v string)`

SetTaskId sets TaskId field to given value.

### HasTaskId

`func (o *EventActorBody) HasTaskId() bool`

HasTaskId returns a boolean if a field has been set.

### GetUserId

`func (o *EventActorBody) GetUserId() int64`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *EventActorBody) GetUserIdOk() (*int64, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *EventActorBody) SetUserId(v int64)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *EventActorBody) HasUserId() bool`

HasUserId returns a boolean if a field has been set.

### GetUsername

`func (o *EventActorBody) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *EventActorBody) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *EventActorBody) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *EventActorBody) HasUsername() bool`

HasUsername returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


