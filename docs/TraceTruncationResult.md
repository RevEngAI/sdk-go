# TraceTruncationResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FirstUnseenVaddr** | **NullableInt64** | Address of the first instruction the decompiler did not see. Null when unknown. | 
**Kind** | **string** | line: the function was longer than the decompiler can read and was cut. possibly: it may have been; the counts are unknown. encoder: it was longer than the decompiler&#39;s input limit and was cut; the counts are unknown. | 
**TotalInstructions** | **NullableInt64** | Instructions in the whole function. Null when unknown. | 
**UnseenInstructions** | **NullableInt64** | Instructions the decompiler did not see. Null when unknown. | 
**UnseenRanges** | [**[]VaddrRange**](VaddrRange.md) | Address ranges the decompiler did not see. Null when unknown. | 

## Methods

### NewTraceTruncationResult

`func NewTraceTruncationResult(firstUnseenVaddr NullableInt64, kind string, totalInstructions NullableInt64, unseenInstructions NullableInt64, unseenRanges []VaddrRange, ) *TraceTruncationResult`

NewTraceTruncationResult instantiates a new TraceTruncationResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTraceTruncationResultWithDefaults

`func NewTraceTruncationResultWithDefaults() *TraceTruncationResult`

NewTraceTruncationResultWithDefaults instantiates a new TraceTruncationResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFirstUnseenVaddr

`func (o *TraceTruncationResult) GetFirstUnseenVaddr() int64`

GetFirstUnseenVaddr returns the FirstUnseenVaddr field if non-nil, zero value otherwise.

### GetFirstUnseenVaddrOk

`func (o *TraceTruncationResult) GetFirstUnseenVaddrOk() (*int64, bool)`

GetFirstUnseenVaddrOk returns a tuple with the FirstUnseenVaddr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstUnseenVaddr

`func (o *TraceTruncationResult) SetFirstUnseenVaddr(v int64)`

SetFirstUnseenVaddr sets FirstUnseenVaddr field to given value.


### SetFirstUnseenVaddrNil

`func (o *TraceTruncationResult) SetFirstUnseenVaddrNil(b bool)`

 SetFirstUnseenVaddrNil sets the value for FirstUnseenVaddr to be an explicit nil

### UnsetFirstUnseenVaddr
`func (o *TraceTruncationResult) UnsetFirstUnseenVaddr()`

UnsetFirstUnseenVaddr ensures that no value is present for FirstUnseenVaddr, not even an explicit nil
### GetKind

`func (o *TraceTruncationResult) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *TraceTruncationResult) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *TraceTruncationResult) SetKind(v string)`

SetKind sets Kind field to given value.


### GetTotalInstructions

`func (o *TraceTruncationResult) GetTotalInstructions() int64`

GetTotalInstructions returns the TotalInstructions field if non-nil, zero value otherwise.

### GetTotalInstructionsOk

`func (o *TraceTruncationResult) GetTotalInstructionsOk() (*int64, bool)`

GetTotalInstructionsOk returns a tuple with the TotalInstructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalInstructions

`func (o *TraceTruncationResult) SetTotalInstructions(v int64)`

SetTotalInstructions sets TotalInstructions field to given value.


### SetTotalInstructionsNil

`func (o *TraceTruncationResult) SetTotalInstructionsNil(b bool)`

 SetTotalInstructionsNil sets the value for TotalInstructions to be an explicit nil

### UnsetTotalInstructions
`func (o *TraceTruncationResult) UnsetTotalInstructions()`

UnsetTotalInstructions ensures that no value is present for TotalInstructions, not even an explicit nil
### GetUnseenInstructions

`func (o *TraceTruncationResult) GetUnseenInstructions() int64`

GetUnseenInstructions returns the UnseenInstructions field if non-nil, zero value otherwise.

### GetUnseenInstructionsOk

`func (o *TraceTruncationResult) GetUnseenInstructionsOk() (*int64, bool)`

GetUnseenInstructionsOk returns a tuple with the UnseenInstructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnseenInstructions

`func (o *TraceTruncationResult) SetUnseenInstructions(v int64)`

SetUnseenInstructions sets UnseenInstructions field to given value.


### SetUnseenInstructionsNil

`func (o *TraceTruncationResult) SetUnseenInstructionsNil(b bool)`

 SetUnseenInstructionsNil sets the value for UnseenInstructions to be an explicit nil

### UnsetUnseenInstructions
`func (o *TraceTruncationResult) UnsetUnseenInstructions()`

UnsetUnseenInstructions ensures that no value is present for UnseenInstructions, not even an explicit nil
### GetUnseenRanges

`func (o *TraceTruncationResult) GetUnseenRanges() []VaddrRange`

GetUnseenRanges returns the UnseenRanges field if non-nil, zero value otherwise.

### GetUnseenRangesOk

`func (o *TraceTruncationResult) GetUnseenRangesOk() (*[]VaddrRange, bool)`

GetUnseenRangesOk returns a tuple with the UnseenRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnseenRanges

`func (o *TraceTruncationResult) SetUnseenRanges(v []VaddrRange)`

SetUnseenRanges sets UnseenRanges field to given value.


### SetUnseenRangesNil

`func (o *TraceTruncationResult) SetUnseenRangesNil(b bool)`

 SetUnseenRangesNil sets the value for UnseenRanges to be an explicit nil

### UnsetUnseenRanges
`func (o *TraceTruncationResult) UnsetUnseenRanges()`

UnsetUnseenRanges ensures that no value is present for UnseenRanges, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


