# ChangeTrialEndsAtInputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndsAt** | **time.Time** | New end date. A date already passed ends the trial for every member within the hour. | 

## Methods

### NewChangeTrialEndsAtInputBody

`func NewChangeTrialEndsAtInputBody(endsAt time.Time, ) *ChangeTrialEndsAtInputBody`

NewChangeTrialEndsAtInputBody instantiates a new ChangeTrialEndsAtInputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChangeTrialEndsAtInputBodyWithDefaults

`func NewChangeTrialEndsAtInputBodyWithDefaults() *ChangeTrialEndsAtInputBody`

NewChangeTrialEndsAtInputBodyWithDefaults instantiates a new ChangeTrialEndsAtInputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndsAt

`func (o *ChangeTrialEndsAtInputBody) GetEndsAt() time.Time`

GetEndsAt returns the EndsAt field if non-nil, zero value otherwise.

### GetEndsAtOk

`func (o *ChangeTrialEndsAtInputBody) GetEndsAtOk() (*time.Time, bool)`

GetEndsAtOk returns a tuple with the EndsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsAt

`func (o *ChangeTrialEndsAtInputBody) SetEndsAt(v time.Time)`

SetEndsAt sets EndsAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


