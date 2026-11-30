# CapabilityEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddressSpace** | Pointer to **string** | The function&#39;s address space. Absent for the binary&#39;s primary address space. | [optional] 
**Capability** | **string** |  | 
**Description** | **string** |  | 
**FunctionId** | **int64** |  | 
**FunctionName** | **string** |  | 
**Type** | **string** |  | 
**Vaddr** | **int64** |  | 

## Methods

### NewCapabilityEntry

`func NewCapabilityEntry(capability string, description string, functionId int64, functionName string, type_ string, vaddr int64, ) *CapabilityEntry`

NewCapabilityEntry instantiates a new CapabilityEntry object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCapabilityEntryWithDefaults

`func NewCapabilityEntryWithDefaults() *CapabilityEntry`

NewCapabilityEntryWithDefaults instantiates a new CapabilityEntry object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddressSpace

`func (o *CapabilityEntry) GetAddressSpace() string`

GetAddressSpace returns the AddressSpace field if non-nil, zero value otherwise.

### GetAddressSpaceOk

`func (o *CapabilityEntry) GetAddressSpaceOk() (*string, bool)`

GetAddressSpaceOk returns a tuple with the AddressSpace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSpace

`func (o *CapabilityEntry) SetAddressSpace(v string)`

SetAddressSpace sets AddressSpace field to given value.

### HasAddressSpace

`func (o *CapabilityEntry) HasAddressSpace() bool`

HasAddressSpace returns a boolean if a field has been set.

### GetCapability

`func (o *CapabilityEntry) GetCapability() string`

GetCapability returns the Capability field if non-nil, zero value otherwise.

### GetCapabilityOk

`func (o *CapabilityEntry) GetCapabilityOk() (*string, bool)`

GetCapabilityOk returns a tuple with the Capability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapability

`func (o *CapabilityEntry) SetCapability(v string)`

SetCapability sets Capability field to given value.


### GetDescription

`func (o *CapabilityEntry) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CapabilityEntry) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CapabilityEntry) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetFunctionId

`func (o *CapabilityEntry) GetFunctionId() int64`

GetFunctionId returns the FunctionId field if non-nil, zero value otherwise.

### GetFunctionIdOk

`func (o *CapabilityEntry) GetFunctionIdOk() (*int64, bool)`

GetFunctionIdOk returns a tuple with the FunctionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionId

`func (o *CapabilityEntry) SetFunctionId(v int64)`

SetFunctionId sets FunctionId field to given value.


### GetFunctionName

`func (o *CapabilityEntry) GetFunctionName() string`

GetFunctionName returns the FunctionName field if non-nil, zero value otherwise.

### GetFunctionNameOk

`func (o *CapabilityEntry) GetFunctionNameOk() (*string, bool)`

GetFunctionNameOk returns a tuple with the FunctionName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionName

`func (o *CapabilityEntry) SetFunctionName(v string)`

SetFunctionName sets FunctionName field to given value.


### GetType

`func (o *CapabilityEntry) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CapabilityEntry) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CapabilityEntry) SetType(v string)`

SetType sets Type field to given value.


### GetVaddr

`func (o *CapabilityEntry) GetVaddr() int64`

GetVaddr returns the Vaddr field if non-nil, zero value otherwise.

### GetVaddrOk

`func (o *CapabilityEntry) GetVaddrOk() (*int64, bool)`

GetVaddrOk returns a tuple with the Vaddr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVaddr

`func (o *CapabilityEntry) SetVaddr(v int64)`

SetVaddr sets Vaddr field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


