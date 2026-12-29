# ListedTeam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MembersCount** | Pointer to **int64** | Number of users in the team. Returned only to platform administrators listing all teams. | [optional] 
**OrganisationId** | Pointer to **int64** | Organisation this team belongs to, if any | [optional] 
**Plan** | **string** |  | 
**TeamId** | **int64** |  | 
**TeamName** | **NullableString** |  | 

## Methods

### NewListedTeam

`func NewListedTeam(plan string, teamId int64, teamName NullableString, ) *ListedTeam`

NewListedTeam instantiates a new ListedTeam object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListedTeamWithDefaults

`func NewListedTeamWithDefaults() *ListedTeam`

NewListedTeamWithDefaults instantiates a new ListedTeam object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMembersCount

`func (o *ListedTeam) GetMembersCount() int64`

GetMembersCount returns the MembersCount field if non-nil, zero value otherwise.

### GetMembersCountOk

`func (o *ListedTeam) GetMembersCountOk() (*int64, bool)`

GetMembersCountOk returns a tuple with the MembersCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMembersCount

`func (o *ListedTeam) SetMembersCount(v int64)`

SetMembersCount sets MembersCount field to given value.

### HasMembersCount

`func (o *ListedTeam) HasMembersCount() bool`

HasMembersCount returns a boolean if a field has been set.

### GetOrganisationId

`func (o *ListedTeam) GetOrganisationId() int64`

GetOrganisationId returns the OrganisationId field if non-nil, zero value otherwise.

### GetOrganisationIdOk

`func (o *ListedTeam) GetOrganisationIdOk() (*int64, bool)`

GetOrganisationIdOk returns a tuple with the OrganisationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganisationId

`func (o *ListedTeam) SetOrganisationId(v int64)`

SetOrganisationId sets OrganisationId field to given value.

### HasOrganisationId

`func (o *ListedTeam) HasOrganisationId() bool`

HasOrganisationId returns a boolean if a field has been set.

### GetPlan

`func (o *ListedTeam) GetPlan() string`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *ListedTeam) GetPlanOk() (*string, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *ListedTeam) SetPlan(v string)`

SetPlan sets Plan field to given value.


### GetTeamId

`func (o *ListedTeam) GetTeamId() int64`

GetTeamId returns the TeamId field if non-nil, zero value otherwise.

### GetTeamIdOk

`func (o *ListedTeam) GetTeamIdOk() (*int64, bool)`

GetTeamIdOk returns a tuple with the TeamId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamId

`func (o *ListedTeam) SetTeamId(v int64)`

SetTeamId sets TeamId field to given value.


### GetTeamName

`func (o *ListedTeam) GetTeamName() string`

GetTeamName returns the TeamName field if non-nil, zero value otherwise.

### GetTeamNameOk

`func (o *ListedTeam) GetTeamNameOk() (*string, bool)`

GetTeamNameOk returns a tuple with the TeamName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamName

`func (o *ListedTeam) SetTeamName(v string)`

SetTeamName sets TeamName field to given value.


### SetTeamNameNil

`func (o *ListedTeam) SetTeamNameNil(b bool)`

 SetTeamNameNil sets the value for TeamName to be an explicit nil

### UnsetTeamName
`func (o *ListedTeam) UnsetTeamName()`

UnsetTeamName ensures that no value is present for TeamName, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


