# ProgressPass

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndedAt** | Pointer to **time.Time** | When the pass reached a final state | [optional] 
**Kind** | **string** | What the pass does. Known: repair, quick_repair, refine, fallback. New kinds may appear; show unknown ones generically. | 
**Outcome** | Pointer to **string** | For done passes. accepted: the pass rewrote the result and it was stored. declined: it left it unchanged. pending_save: it rewrote the result, which is not stored yet. New values may appear. | [optional] 
**Reason** | Pointer to **string** | Stable code saying why a pass was skipped, failed or stopped. Known: not_requested, no_call_sites, nothing_to_fix, not_needed, not_applicable, no_time_left, earlier_failed, stopped, error, not_saved, cancelled, fallback_unavailable. New codes may appear. | [optional] 
**StartedAt** | Pointer to **time.Time** | When the pass started running | [optional] 
**State** | **string** | pending, running, done, skipped, failed, stopped. New states may appear; show unknown ones generically. | 
**Step** | **string** | Workflow step the pass belongs to | 

## Methods

### NewProgressPass

`func NewProgressPass(kind string, state string, step string, ) *ProgressPass`

NewProgressPass instantiates a new ProgressPass object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProgressPassWithDefaults

`func NewProgressPassWithDefaults() *ProgressPass`

NewProgressPassWithDefaults instantiates a new ProgressPass object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndedAt

`func (o *ProgressPass) GetEndedAt() time.Time`

GetEndedAt returns the EndedAt field if non-nil, zero value otherwise.

### GetEndedAtOk

`func (o *ProgressPass) GetEndedAtOk() (*time.Time, bool)`

GetEndedAtOk returns a tuple with the EndedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAt

`func (o *ProgressPass) SetEndedAt(v time.Time)`

SetEndedAt sets EndedAt field to given value.

### HasEndedAt

`func (o *ProgressPass) HasEndedAt() bool`

HasEndedAt returns a boolean if a field has been set.

### GetKind

`func (o *ProgressPass) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ProgressPass) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ProgressPass) SetKind(v string)`

SetKind sets Kind field to given value.


### GetOutcome

`func (o *ProgressPass) GetOutcome() string`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *ProgressPass) GetOutcomeOk() (*string, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *ProgressPass) SetOutcome(v string)`

SetOutcome sets Outcome field to given value.

### HasOutcome

`func (o *ProgressPass) HasOutcome() bool`

HasOutcome returns a boolean if a field has been set.

### GetReason

`func (o *ProgressPass) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ProgressPass) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ProgressPass) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *ProgressPass) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetStartedAt

`func (o *ProgressPass) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *ProgressPass) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *ProgressPass) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.

### HasStartedAt

`func (o *ProgressPass) HasStartedAt() bool`

HasStartedAt returns a boolean if a field has been set.

### GetState

`func (o *ProgressPass) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ProgressPass) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ProgressPass) SetState(v string)`

SetState sets State field to given value.


### GetStep

`func (o *ProgressPass) GetStep() string`

GetStep returns the Step field if non-nil, zero value otherwise.

### GetStepOk

`func (o *ProgressPass) GetStepOk() (*string, bool)`

GetStepOk returns a tuple with the Step field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStep

`func (o *ProgressPass) SetStep(v string)`

SetStep sets Step field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


