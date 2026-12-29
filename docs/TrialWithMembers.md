# TrialWithMembers

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** | When the trial was started | 
**CreatedBy** | **NullableInt64** | User who started the trial; null once that user is deleted | 
**EndsAt** | **time.Time** | When the trial ends for every member | 
**Members** | [**[]TrialMember**](TrialMember.md) | Current and past members, oldest membership first | 
**Name** | **string** | Name of the deal the trial is for | 
**Tier** | **string** | Tier every member is given | 
**TrialId** | **string** | Trial ID | 

## Methods

### NewTrialWithMembers

`func NewTrialWithMembers(createdAt time.Time, createdBy NullableInt64, endsAt time.Time, members []TrialMember, name string, tier string, trialId string, ) *TrialWithMembers`

NewTrialWithMembers instantiates a new TrialWithMembers object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrialWithMembersWithDefaults

`func NewTrialWithMembersWithDefaults() *TrialWithMembers`

NewTrialWithMembersWithDefaults instantiates a new TrialWithMembers object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *TrialWithMembers) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *TrialWithMembers) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *TrialWithMembers) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetCreatedBy

`func (o *TrialWithMembers) GetCreatedBy() int64`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *TrialWithMembers) GetCreatedByOk() (*int64, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *TrialWithMembers) SetCreatedBy(v int64)`

SetCreatedBy sets CreatedBy field to given value.


### SetCreatedByNil

`func (o *TrialWithMembers) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *TrialWithMembers) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetEndsAt

`func (o *TrialWithMembers) GetEndsAt() time.Time`

GetEndsAt returns the EndsAt field if non-nil, zero value otherwise.

### GetEndsAtOk

`func (o *TrialWithMembers) GetEndsAtOk() (*time.Time, bool)`

GetEndsAtOk returns a tuple with the EndsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsAt

`func (o *TrialWithMembers) SetEndsAt(v time.Time)`

SetEndsAt sets EndsAt field to given value.


### GetMembers

`func (o *TrialWithMembers) GetMembers() []TrialMember`

GetMembers returns the Members field if non-nil, zero value otherwise.

### GetMembersOk

`func (o *TrialWithMembers) GetMembersOk() (*[]TrialMember, bool)`

GetMembersOk returns a tuple with the Members field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMembers

`func (o *TrialWithMembers) SetMembers(v []TrialMember)`

SetMembers sets Members field to given value.


### SetMembersNil

`func (o *TrialWithMembers) SetMembersNil(b bool)`

 SetMembersNil sets the value for Members to be an explicit nil

### UnsetMembers
`func (o *TrialWithMembers) UnsetMembers()`

UnsetMembers ensures that no value is present for Members, not even an explicit nil
### GetName

`func (o *TrialWithMembers) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TrialWithMembers) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TrialWithMembers) SetName(v string)`

SetName sets Name field to given value.


### GetTier

`func (o *TrialWithMembers) GetTier() string`

GetTier returns the Tier field if non-nil, zero value otherwise.

### GetTierOk

`func (o *TrialWithMembers) GetTierOk() (*string, bool)`

GetTierOk returns a tuple with the Tier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTier

`func (o *TrialWithMembers) SetTier(v string)`

SetTier sets Tier field to given value.


### GetTrialId

`func (o *TrialWithMembers) GetTrialId() string`

GetTrialId returns the TrialId field if non-nil, zero value otherwise.

### GetTrialIdOk

`func (o *TrialWithMembers) GetTrialIdOk() (*string, bool)`

GetTrialIdOk returns a tuple with the TrialId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrialId

`func (o *TrialWithMembers) SetTrialId(v string)`

SetTrialId sets TrialId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


