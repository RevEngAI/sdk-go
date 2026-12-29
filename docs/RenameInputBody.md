# RenameInputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NewMangledName** | Pointer to **string** | New mangled function name | [optional] 
**NewName** | **string** | New function name | 
**SourceFunctionId** | Pointer to **int64** | ID of the function this name was transferred from. The caller must be able to read it. | [optional] 
**SourceType** | Pointer to **string** | Source that triggered the rename | [optional] 

## Methods

### NewRenameInputBody

`func NewRenameInputBody(newName string, ) *RenameInputBody`

NewRenameInputBody instantiates a new RenameInputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRenameInputBodyWithDefaults

`func NewRenameInputBodyWithDefaults() *RenameInputBody`

NewRenameInputBodyWithDefaults instantiates a new RenameInputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNewMangledName

`func (o *RenameInputBody) GetNewMangledName() string`

GetNewMangledName returns the NewMangledName field if non-nil, zero value otherwise.

### GetNewMangledNameOk

`func (o *RenameInputBody) GetNewMangledNameOk() (*string, bool)`

GetNewMangledNameOk returns a tuple with the NewMangledName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewMangledName

`func (o *RenameInputBody) SetNewMangledName(v string)`

SetNewMangledName sets NewMangledName field to given value.

### HasNewMangledName

`func (o *RenameInputBody) HasNewMangledName() bool`

HasNewMangledName returns a boolean if a field has been set.

### GetNewName

`func (o *RenameInputBody) GetNewName() string`

GetNewName returns the NewName field if non-nil, zero value otherwise.

### GetNewNameOk

`func (o *RenameInputBody) GetNewNameOk() (*string, bool)`

GetNewNameOk returns a tuple with the NewName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewName

`func (o *RenameInputBody) SetNewName(v string)`

SetNewName sets NewName field to given value.


### GetSourceFunctionId

`func (o *RenameInputBody) GetSourceFunctionId() int64`

GetSourceFunctionId returns the SourceFunctionId field if non-nil, zero value otherwise.

### GetSourceFunctionIdOk

`func (o *RenameInputBody) GetSourceFunctionIdOk() (*int64, bool)`

GetSourceFunctionIdOk returns a tuple with the SourceFunctionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceFunctionId

`func (o *RenameInputBody) SetSourceFunctionId(v int64)`

SetSourceFunctionId sets SourceFunctionId field to given value.

### HasSourceFunctionId

`func (o *RenameInputBody) HasSourceFunctionId() bool`

HasSourceFunctionId returns a boolean if a field has been set.

### GetSourceType

`func (o *RenameInputBody) GetSourceType() string`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *RenameInputBody) GetSourceTypeOk() (*string, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *RenameInputBody) SetSourceType(v string)`

SetSourceType sets SourceType field to given value.

### HasSourceType

`func (o *RenameInputBody) HasSourceType() bool`

HasSourceType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


