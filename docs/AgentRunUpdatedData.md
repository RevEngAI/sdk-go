# AgentRunUpdatedData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FailureReason** | **NullableString** |  | 
**New** | **string** |  | 
**Old** | **NullableString** |  | 
**TaskName** | **string** |  | 

## Methods

### NewAgentRunUpdatedData

`func NewAgentRunUpdatedData(failureReason NullableString, new string, old NullableString, taskName string, ) *AgentRunUpdatedData`

NewAgentRunUpdatedData instantiates a new AgentRunUpdatedData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAgentRunUpdatedDataWithDefaults

`func NewAgentRunUpdatedDataWithDefaults() *AgentRunUpdatedData`

NewAgentRunUpdatedDataWithDefaults instantiates a new AgentRunUpdatedData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFailureReason

`func (o *AgentRunUpdatedData) GetFailureReason() string`

GetFailureReason returns the FailureReason field if non-nil, zero value otherwise.

### GetFailureReasonOk

`func (o *AgentRunUpdatedData) GetFailureReasonOk() (*string, bool)`

GetFailureReasonOk returns a tuple with the FailureReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureReason

`func (o *AgentRunUpdatedData) SetFailureReason(v string)`

SetFailureReason sets FailureReason field to given value.


### SetFailureReasonNil

`func (o *AgentRunUpdatedData) SetFailureReasonNil(b bool)`

 SetFailureReasonNil sets the value for FailureReason to be an explicit nil

### UnsetFailureReason
`func (o *AgentRunUpdatedData) UnsetFailureReason()`

UnsetFailureReason ensures that no value is present for FailureReason, not even an explicit nil
### GetNew

`func (o *AgentRunUpdatedData) GetNew() string`

GetNew returns the New field if non-nil, zero value otherwise.

### GetNewOk

`func (o *AgentRunUpdatedData) GetNewOk() (*string, bool)`

GetNewOk returns a tuple with the New field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNew

`func (o *AgentRunUpdatedData) SetNew(v string)`

SetNew sets New field to given value.


### GetOld

`func (o *AgentRunUpdatedData) GetOld() string`

GetOld returns the Old field if non-nil, zero value otherwise.

### GetOldOk

`func (o *AgentRunUpdatedData) GetOldOk() (*string, bool)`

GetOldOk returns a tuple with the Old field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOld

`func (o *AgentRunUpdatedData) SetOld(v string)`

SetOld sets Old field to given value.


### SetOldNil

`func (o *AgentRunUpdatedData) SetOldNil(b bool)`

 SetOldNil sets the value for Old to be an explicit nil

### UnsetOld
`func (o *AgentRunUpdatedData) UnsetOld()`

UnsetOld ensures that no value is present for Old, not even an explicit nil
### GetTaskName

`func (o *AgentRunUpdatedData) GetTaskName() string`

GetTaskName returns the TaskName field if non-nil, zero value otherwise.

### GetTaskNameOk

`func (o *AgentRunUpdatedData) GetTaskNameOk() (*string, bool)`

GetTaskNameOk returns a tuple with the TaskName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskName

`func (o *AgentRunUpdatedData) SetTaskName(v string)`

SetTaskName sets TaskName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


