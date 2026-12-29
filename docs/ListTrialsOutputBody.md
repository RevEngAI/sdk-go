# ListTrialsOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | **int64** | Number of trials matching the status filter, across all pages | 
**Trials** | [**[]TrialWithMembers**](TrialWithMembers.md) | One page of trials with their current and past members, newest first | 

## Methods

### NewListTrialsOutputBody

`func NewListTrialsOutputBody(total int64, trials []TrialWithMembers, ) *ListTrialsOutputBody`

NewListTrialsOutputBody instantiates a new ListTrialsOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListTrialsOutputBodyWithDefaults

`func NewListTrialsOutputBodyWithDefaults() *ListTrialsOutputBody`

NewListTrialsOutputBodyWithDefaults instantiates a new ListTrialsOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotal

`func (o *ListTrialsOutputBody) GetTotal() int64`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *ListTrialsOutputBody) GetTotalOk() (*int64, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *ListTrialsOutputBody) SetTotal(v int64)`

SetTotal sets Total field to given value.


### GetTrials

`func (o *ListTrialsOutputBody) GetTrials() []TrialWithMembers`

GetTrials returns the Trials field if non-nil, zero value otherwise.

### GetTrialsOk

`func (o *ListTrialsOutputBody) GetTrialsOk() (*[]TrialWithMembers, bool)`

GetTrialsOk returns a tuple with the Trials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrials

`func (o *ListTrialsOutputBody) SetTrials(v []TrialWithMembers)`

SetTrials sets Trials field to given value.


### SetTrialsNil

`func (o *ListTrialsOutputBody) SetTrialsNil(b bool)`

 SetTrialsNil sets the value for Trials to be an explicit nil

### UnsetTrials
`func (o *ListTrialsOutputBody) UnsetTrials()`

UnsetTrials ensures that no value is present for Trials, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


