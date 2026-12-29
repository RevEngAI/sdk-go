# StartTrialInputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndsAt** | **time.Time** | When the trial ends; must be in the future | 
**Name** | **string** | Name of the deal the trial is for | 
**Tier** | **string** | Tier to give every member | 
**UserIds** | **[]int64** | Users to put in the trial | 

## Methods

### NewStartTrialInputBody

`func NewStartTrialInputBody(endsAt time.Time, name string, tier string, userIds []int64, ) *StartTrialInputBody`

NewStartTrialInputBody instantiates a new StartTrialInputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStartTrialInputBodyWithDefaults

`func NewStartTrialInputBodyWithDefaults() *StartTrialInputBody`

NewStartTrialInputBodyWithDefaults instantiates a new StartTrialInputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndsAt

`func (o *StartTrialInputBody) GetEndsAt() time.Time`

GetEndsAt returns the EndsAt field if non-nil, zero value otherwise.

### GetEndsAtOk

`func (o *StartTrialInputBody) GetEndsAtOk() (*time.Time, bool)`

GetEndsAtOk returns a tuple with the EndsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsAt

`func (o *StartTrialInputBody) SetEndsAt(v time.Time)`

SetEndsAt sets EndsAt field to given value.


### GetName

`func (o *StartTrialInputBody) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StartTrialInputBody) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StartTrialInputBody) SetName(v string)`

SetName sets Name field to given value.


### GetTier

`func (o *StartTrialInputBody) GetTier() string`

GetTier returns the Tier field if non-nil, zero value otherwise.

### GetTierOk

`func (o *StartTrialInputBody) GetTierOk() (*string, bool)`

GetTierOk returns a tuple with the Tier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTier

`func (o *StartTrialInputBody) SetTier(v string)`

SetTier sets Tier field to given value.


### GetUserIds

`func (o *StartTrialInputBody) GetUserIds() []int64`

GetUserIds returns the UserIds field if non-nil, zero value otherwise.

### GetUserIdsOk

`func (o *StartTrialInputBody) GetUserIdsOk() (*[]int64, bool)`

GetUserIdsOk returns a tuple with the UserIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserIds

`func (o *StartTrialInputBody) SetUserIds(v []int64)`

SetUserIds sets UserIds field to given value.


### SetUserIdsNil

`func (o *StartTrialInputBody) SetUserIdsNil(b bool)`

 SetUserIdsNil sets the value for UserIds to be an explicit nil

### UnsetUserIds
`func (o *StartTrialInputBody) UnsetUserIds()`

UnsetUserIds ensures that no value is present for UserIds, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


