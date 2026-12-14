# FunctionGroupMemberBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddedAt** | **time.Time** |  | 
**FunctionId** | **int64** |  | 

## Methods

### NewFunctionGroupMemberBody

`func NewFunctionGroupMemberBody(addedAt time.Time, functionId int64, ) *FunctionGroupMemberBody`

NewFunctionGroupMemberBody instantiates a new FunctionGroupMemberBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFunctionGroupMemberBodyWithDefaults

`func NewFunctionGroupMemberBodyWithDefaults() *FunctionGroupMemberBody`

NewFunctionGroupMemberBodyWithDefaults instantiates a new FunctionGroupMemberBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddedAt

`func (o *FunctionGroupMemberBody) GetAddedAt() time.Time`

GetAddedAt returns the AddedAt field if non-nil, zero value otherwise.

### GetAddedAtOk

`func (o *FunctionGroupMemberBody) GetAddedAtOk() (*time.Time, bool)`

GetAddedAtOk returns a tuple with the AddedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddedAt

`func (o *FunctionGroupMemberBody) SetAddedAt(v time.Time)`

SetAddedAt sets AddedAt field to given value.


### GetFunctionId

`func (o *FunctionGroupMemberBody) GetFunctionId() int64`

GetFunctionId returns the FunctionId field if non-nil, zero value otherwise.

### GetFunctionIdOk

`func (o *FunctionGroupMemberBody) GetFunctionIdOk() (*int64, bool)`

GetFunctionIdOk returns a tuple with the FunctionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionId

`func (o *FunctionGroupMemberBody) SetFunctionId(v int64)`

SetFunctionId sets FunctionId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


