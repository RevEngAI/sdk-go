# AnalysisStringFunction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FunctionAddressSpace** | Pointer to **string** | The function&#39;s address space. Absent for the binary&#39;s primary address space. | [optional] 
**FunctionId** | **NullableInt64** |  | 
**FunctionVaddr** | **int64** |  | 

## Methods

### NewAnalysisStringFunction

`func NewAnalysisStringFunction(functionId NullableInt64, functionVaddr int64, ) *AnalysisStringFunction`

NewAnalysisStringFunction instantiates a new AnalysisStringFunction object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAnalysisStringFunctionWithDefaults

`func NewAnalysisStringFunctionWithDefaults() *AnalysisStringFunction`

NewAnalysisStringFunctionWithDefaults instantiates a new AnalysisStringFunction object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFunctionAddressSpace

`func (o *AnalysisStringFunction) GetFunctionAddressSpace() string`

GetFunctionAddressSpace returns the FunctionAddressSpace field if non-nil, zero value otherwise.

### GetFunctionAddressSpaceOk

`func (o *AnalysisStringFunction) GetFunctionAddressSpaceOk() (*string, bool)`

GetFunctionAddressSpaceOk returns a tuple with the FunctionAddressSpace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionAddressSpace

`func (o *AnalysisStringFunction) SetFunctionAddressSpace(v string)`

SetFunctionAddressSpace sets FunctionAddressSpace field to given value.

### HasFunctionAddressSpace

`func (o *AnalysisStringFunction) HasFunctionAddressSpace() bool`

HasFunctionAddressSpace returns a boolean if a field has been set.

### GetFunctionId

`func (o *AnalysisStringFunction) GetFunctionId() int64`

GetFunctionId returns the FunctionId field if non-nil, zero value otherwise.

### GetFunctionIdOk

`func (o *AnalysisStringFunction) GetFunctionIdOk() (*int64, bool)`

GetFunctionIdOk returns a tuple with the FunctionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionId

`func (o *AnalysisStringFunction) SetFunctionId(v int64)`

SetFunctionId sets FunctionId field to given value.


### SetFunctionIdNil

`func (o *AnalysisStringFunction) SetFunctionIdNil(b bool)`

 SetFunctionIdNil sets the value for FunctionId to be an explicit nil

### UnsetFunctionId
`func (o *AnalysisStringFunction) UnsetFunctionId()`

UnsetFunctionId ensures that no value is present for FunctionId, not even an explicit nil
### GetFunctionVaddr

`func (o *AnalysisStringFunction) GetFunctionVaddr() int64`

GetFunctionVaddr returns the FunctionVaddr field if non-nil, zero value otherwise.

### GetFunctionVaddrOk

`func (o *AnalysisStringFunction) GetFunctionVaddrOk() (*int64, bool)`

GetFunctionVaddrOk returns a tuple with the FunctionVaddr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionVaddr

`func (o *AnalysisStringFunction) SetFunctionVaddr(v int64)`

SetFunctionVaddr sets FunctionVaddr field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


