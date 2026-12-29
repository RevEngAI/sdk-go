# TrialMember

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndReason** | **NullableString** | Why the membership ended: the trial expired, a superadmin removed the user, or a paid Stripe subscription superseded it; null while it is active | 
**EndedAt** | **NullableTime** | When the membership ended; null while it is active | 
**FirstName** | **string** | Member&#39;s first name | 
**JoinedAt** | **time.Time** | When the user joined the trial | 
**LastName** | **string** | Member&#39;s last name | 
**UserId** | **int64** | Member&#39;s user ID | 
**Username** | **string** | Member&#39;s username | 

## Methods

### NewTrialMember

`func NewTrialMember(endReason NullableString, endedAt NullableTime, firstName string, joinedAt time.Time, lastName string, userId int64, username string, ) *TrialMember`

NewTrialMember instantiates a new TrialMember object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrialMemberWithDefaults

`func NewTrialMemberWithDefaults() *TrialMember`

NewTrialMemberWithDefaults instantiates a new TrialMember object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndReason

`func (o *TrialMember) GetEndReason() string`

GetEndReason returns the EndReason field if non-nil, zero value otherwise.

### GetEndReasonOk

`func (o *TrialMember) GetEndReasonOk() (*string, bool)`

GetEndReasonOk returns a tuple with the EndReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndReason

`func (o *TrialMember) SetEndReason(v string)`

SetEndReason sets EndReason field to given value.


### SetEndReasonNil

`func (o *TrialMember) SetEndReasonNil(b bool)`

 SetEndReasonNil sets the value for EndReason to be an explicit nil

### UnsetEndReason
`func (o *TrialMember) UnsetEndReason()`

UnsetEndReason ensures that no value is present for EndReason, not even an explicit nil
### GetEndedAt

`func (o *TrialMember) GetEndedAt() time.Time`

GetEndedAt returns the EndedAt field if non-nil, zero value otherwise.

### GetEndedAtOk

`func (o *TrialMember) GetEndedAtOk() (*time.Time, bool)`

GetEndedAtOk returns a tuple with the EndedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAt

`func (o *TrialMember) SetEndedAt(v time.Time)`

SetEndedAt sets EndedAt field to given value.


### SetEndedAtNil

`func (o *TrialMember) SetEndedAtNil(b bool)`

 SetEndedAtNil sets the value for EndedAt to be an explicit nil

### UnsetEndedAt
`func (o *TrialMember) UnsetEndedAt()`

UnsetEndedAt ensures that no value is present for EndedAt, not even an explicit nil
### GetFirstName

`func (o *TrialMember) GetFirstName() string`

GetFirstName returns the FirstName field if non-nil, zero value otherwise.

### GetFirstNameOk

`func (o *TrialMember) GetFirstNameOk() (*string, bool)`

GetFirstNameOk returns a tuple with the FirstName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstName

`func (o *TrialMember) SetFirstName(v string)`

SetFirstName sets FirstName field to given value.


### GetJoinedAt

`func (o *TrialMember) GetJoinedAt() time.Time`

GetJoinedAt returns the JoinedAt field if non-nil, zero value otherwise.

### GetJoinedAtOk

`func (o *TrialMember) GetJoinedAtOk() (*time.Time, bool)`

GetJoinedAtOk returns a tuple with the JoinedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJoinedAt

`func (o *TrialMember) SetJoinedAt(v time.Time)`

SetJoinedAt sets JoinedAt field to given value.


### GetLastName

`func (o *TrialMember) GetLastName() string`

GetLastName returns the LastName field if non-nil, zero value otherwise.

### GetLastNameOk

`func (o *TrialMember) GetLastNameOk() (*string, bool)`

GetLastNameOk returns a tuple with the LastName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastName

`func (o *TrialMember) SetLastName(v string)`

SetLastName sets LastName field to given value.


### GetUserId

`func (o *TrialMember) GetUserId() int64`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *TrialMember) GetUserIdOk() (*int64, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *TrialMember) SetUserId(v int64)`

SetUserId sets UserId field to given value.


### GetUsername

`func (o *TrialMember) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *TrialMember) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *TrialMember) SetUsername(v string)`

SetUsername sets Username field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


