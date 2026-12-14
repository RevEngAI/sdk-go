# GetFunctionGroupOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** |  | 
**Description** | Pointer to **string** |  | [optional] 
**HasNextPage** | **bool** |  | 
**Id** | **int64** |  | 
**MemberCount** | **int64** | Members across all pages. | 
**Members** | [**[]FunctionGroupMemberBody**](FunctionGroupMemberBody.md) |  | 
**Name** | **string** |  | 

## Methods

### NewGetFunctionGroupOutputBody

`func NewGetFunctionGroupOutputBody(createdAt time.Time, hasNextPage bool, id int64, memberCount int64, members []FunctionGroupMemberBody, name string, ) *GetFunctionGroupOutputBody`

NewGetFunctionGroupOutputBody instantiates a new GetFunctionGroupOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetFunctionGroupOutputBodyWithDefaults

`func NewGetFunctionGroupOutputBodyWithDefaults() *GetFunctionGroupOutputBody`

NewGetFunctionGroupOutputBodyWithDefaults instantiates a new GetFunctionGroupOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *GetFunctionGroupOutputBody) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetFunctionGroupOutputBody) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetFunctionGroupOutputBody) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetDescription

`func (o *GetFunctionGroupOutputBody) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetFunctionGroupOutputBody) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetFunctionGroupOutputBody) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetFunctionGroupOutputBody) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetHasNextPage

`func (o *GetFunctionGroupOutputBody) GetHasNextPage() bool`

GetHasNextPage returns the HasNextPage field if non-nil, zero value otherwise.

### GetHasNextPageOk

`func (o *GetFunctionGroupOutputBody) GetHasNextPageOk() (*bool, bool)`

GetHasNextPageOk returns a tuple with the HasNextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasNextPage

`func (o *GetFunctionGroupOutputBody) SetHasNextPage(v bool)`

SetHasNextPage sets HasNextPage field to given value.


### GetId

`func (o *GetFunctionGroupOutputBody) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetFunctionGroupOutputBody) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetFunctionGroupOutputBody) SetId(v int64)`

SetId sets Id field to given value.


### GetMemberCount

`func (o *GetFunctionGroupOutputBody) GetMemberCount() int64`

GetMemberCount returns the MemberCount field if non-nil, zero value otherwise.

### GetMemberCountOk

`func (o *GetFunctionGroupOutputBody) GetMemberCountOk() (*int64, bool)`

GetMemberCountOk returns a tuple with the MemberCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemberCount

`func (o *GetFunctionGroupOutputBody) SetMemberCount(v int64)`

SetMemberCount sets MemberCount field to given value.


### GetMembers

`func (o *GetFunctionGroupOutputBody) GetMembers() []FunctionGroupMemberBody`

GetMembers returns the Members field if non-nil, zero value otherwise.

### GetMembersOk

`func (o *GetFunctionGroupOutputBody) GetMembersOk() (*[]FunctionGroupMemberBody, bool)`

GetMembersOk returns a tuple with the Members field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMembers

`func (o *GetFunctionGroupOutputBody) SetMembers(v []FunctionGroupMemberBody)`

SetMembers sets Members field to given value.


### GetName

`func (o *GetFunctionGroupOutputBody) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetFunctionGroupOutputBody) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetFunctionGroupOutputBody) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


