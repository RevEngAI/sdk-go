# TrialSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndsAt** | **time.Time** | Date the trial ends. | 

## Methods

### NewTrialSummary

`func NewTrialSummary(endsAt time.Time, ) *TrialSummary`

NewTrialSummary instantiates a new TrialSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrialSummaryWithDefaults

`func NewTrialSummaryWithDefaults() *TrialSummary`

NewTrialSummaryWithDefaults instantiates a new TrialSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndsAt

`func (o *TrialSummary) GetEndsAt() time.Time`

GetEndsAt returns the EndsAt field if non-nil, zero value otherwise.

### GetEndsAtOk

`func (o *TrialSummary) GetEndsAtOk() (*time.Time, bool)`

GetEndsAtOk returns a tuple with the EndsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsAt

`func (o *TrialSummary) SetEndsAt(v time.Time)`

SetEndsAt sets EndsAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


