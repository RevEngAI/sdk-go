# ListTopLibrariesOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComputedAt** | **NullableTime** | When the figures were computed; null when no library has matches | 
**Libraries** | [**[]TopFamily**](TopFamily.md) | Libraries most matched first, ties by name | 

## Methods

### NewListTopLibrariesOutputBody

`func NewListTopLibrariesOutputBody(computedAt NullableTime, libraries []TopFamily, ) *ListTopLibrariesOutputBody`

NewListTopLibrariesOutputBody instantiates a new ListTopLibrariesOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListTopLibrariesOutputBodyWithDefaults

`func NewListTopLibrariesOutputBodyWithDefaults() *ListTopLibrariesOutputBody`

NewListTopLibrariesOutputBodyWithDefaults instantiates a new ListTopLibrariesOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComputedAt

`func (o *ListTopLibrariesOutputBody) GetComputedAt() time.Time`

GetComputedAt returns the ComputedAt field if non-nil, zero value otherwise.

### GetComputedAtOk

`func (o *ListTopLibrariesOutputBody) GetComputedAtOk() (*time.Time, bool)`

GetComputedAtOk returns a tuple with the ComputedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComputedAt

`func (o *ListTopLibrariesOutputBody) SetComputedAt(v time.Time)`

SetComputedAt sets ComputedAt field to given value.


### SetComputedAtNil

`func (o *ListTopLibrariesOutputBody) SetComputedAtNil(b bool)`

 SetComputedAtNil sets the value for ComputedAt to be an explicit nil

### UnsetComputedAt
`func (o *ListTopLibrariesOutputBody) UnsetComputedAt()`

UnsetComputedAt ensures that no value is present for ComputedAt, not even an explicit nil
### GetLibraries

`func (o *ListTopLibrariesOutputBody) GetLibraries() []TopFamily`

GetLibraries returns the Libraries field if non-nil, zero value otherwise.

### GetLibrariesOk

`func (o *ListTopLibrariesOutputBody) GetLibrariesOk() (*[]TopFamily, bool)`

GetLibrariesOk returns a tuple with the Libraries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibraries

`func (o *ListTopLibrariesOutputBody) SetLibraries(v []TopFamily)`

SetLibraries sets Libraries field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


