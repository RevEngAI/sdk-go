# ListTopFamiliesOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComputedAt** | **NullableTime** | When the figures were computed; null when no family has matches | 
**Families** | [**[]TopFamily**](TopFamily.md) | Families most matched first, ties by name | 

## Methods

### NewListTopFamiliesOutputBody

`func NewListTopFamiliesOutputBody(computedAt NullableTime, families []TopFamily, ) *ListTopFamiliesOutputBody`

NewListTopFamiliesOutputBody instantiates a new ListTopFamiliesOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListTopFamiliesOutputBodyWithDefaults

`func NewListTopFamiliesOutputBodyWithDefaults() *ListTopFamiliesOutputBody`

NewListTopFamiliesOutputBodyWithDefaults instantiates a new ListTopFamiliesOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComputedAt

`func (o *ListTopFamiliesOutputBody) GetComputedAt() time.Time`

GetComputedAt returns the ComputedAt field if non-nil, zero value otherwise.

### GetComputedAtOk

`func (o *ListTopFamiliesOutputBody) GetComputedAtOk() (*time.Time, bool)`

GetComputedAtOk returns a tuple with the ComputedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComputedAt

`func (o *ListTopFamiliesOutputBody) SetComputedAt(v time.Time)`

SetComputedAt sets ComputedAt field to given value.


### SetComputedAtNil

`func (o *ListTopFamiliesOutputBody) SetComputedAtNil(b bool)`

 SetComputedAtNil sets the value for ComputedAt to be an explicit nil

### UnsetComputedAt
`func (o *ListTopFamiliesOutputBody) UnsetComputedAt()`

UnsetComputedAt ensures that no value is present for ComputedAt, not even an explicit nil
### GetFamilies

`func (o *ListTopFamiliesOutputBody) GetFamilies() []TopFamily`

GetFamilies returns the Families field if non-nil, zero value otherwise.

### GetFamiliesOk

`func (o *ListTopFamiliesOutputBody) GetFamiliesOk() (*[]TopFamily, bool)`

GetFamiliesOk returns a tuple with the Families field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilies

`func (o *ListTopFamiliesOutputBody) SetFamilies(v []TopFamily)`

SetFamilies sets Families field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


