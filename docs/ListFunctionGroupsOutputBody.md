# ListFunctionGroupsOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HasNextPage** | **bool** |  | 
**Results** | [**[]FunctionGroupBody**](FunctionGroupBody.md) |  | 
**TotalCount** | **int64** | Your Function Groups across all pages. | 

## Methods

### NewListFunctionGroupsOutputBody

`func NewListFunctionGroupsOutputBody(hasNextPage bool, results []FunctionGroupBody, totalCount int64, ) *ListFunctionGroupsOutputBody`

NewListFunctionGroupsOutputBody instantiates a new ListFunctionGroupsOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListFunctionGroupsOutputBodyWithDefaults

`func NewListFunctionGroupsOutputBodyWithDefaults() *ListFunctionGroupsOutputBody`

NewListFunctionGroupsOutputBodyWithDefaults instantiates a new ListFunctionGroupsOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHasNextPage

`func (o *ListFunctionGroupsOutputBody) GetHasNextPage() bool`

GetHasNextPage returns the HasNextPage field if non-nil, zero value otherwise.

### GetHasNextPageOk

`func (o *ListFunctionGroupsOutputBody) GetHasNextPageOk() (*bool, bool)`

GetHasNextPageOk returns a tuple with the HasNextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasNextPage

`func (o *ListFunctionGroupsOutputBody) SetHasNextPage(v bool)`

SetHasNextPage sets HasNextPage field to given value.


### GetResults

`func (o *ListFunctionGroupsOutputBody) GetResults() []FunctionGroupBody`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *ListFunctionGroupsOutputBody) GetResultsOk() (*[]FunctionGroupBody, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *ListFunctionGroupsOutputBody) SetResults(v []FunctionGroupBody)`

SetResults sets Results field to given value.


### GetTotalCount

`func (o *ListFunctionGroupsOutputBody) GetTotalCount() int64`

GetTotalCount returns the TotalCount field if non-nil, zero value otherwise.

### GetTotalCountOk

`func (o *ListFunctionGroupsOutputBody) GetTotalCountOk() (*int64, bool)`

GetTotalCountOk returns a tuple with the TotalCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCount

`func (o *ListFunctionGroupsOutputBody) SetTotalCount(v int64)`

SetTotalCount sets TotalCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


