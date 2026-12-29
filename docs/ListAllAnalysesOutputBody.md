# ListAllAnalysesOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NextPageToken** | Pointer to **string** | Opaque cursor to fetch the next page; empty on the last page | [optional] 
**PageSize** | **int64** | Number of results in this page | 
**Results** | [**[]AllAnalysesRecordBody**](AllAnalysesRecordBody.md) | The page of matching analyses | 
**TotalSize** | **int64** | Number of analyses matching the filters across every page | 

## Methods

### NewListAllAnalysesOutputBody

`func NewListAllAnalysesOutputBody(pageSize int64, results []AllAnalysesRecordBody, totalSize int64, ) *ListAllAnalysesOutputBody`

NewListAllAnalysesOutputBody instantiates a new ListAllAnalysesOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAllAnalysesOutputBodyWithDefaults

`func NewListAllAnalysesOutputBodyWithDefaults() *ListAllAnalysesOutputBody`

NewListAllAnalysesOutputBodyWithDefaults instantiates a new ListAllAnalysesOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNextPageToken

`func (o *ListAllAnalysesOutputBody) GetNextPageToken() string`

GetNextPageToken returns the NextPageToken field if non-nil, zero value otherwise.

### GetNextPageTokenOk

`func (o *ListAllAnalysesOutputBody) GetNextPageTokenOk() (*string, bool)`

GetNextPageTokenOk returns a tuple with the NextPageToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPageToken

`func (o *ListAllAnalysesOutputBody) SetNextPageToken(v string)`

SetNextPageToken sets NextPageToken field to given value.

### HasNextPageToken

`func (o *ListAllAnalysesOutputBody) HasNextPageToken() bool`

HasNextPageToken returns a boolean if a field has been set.

### GetPageSize

`func (o *ListAllAnalysesOutputBody) GetPageSize() int64`

GetPageSize returns the PageSize field if non-nil, zero value otherwise.

### GetPageSizeOk

`func (o *ListAllAnalysesOutputBody) GetPageSizeOk() (*int64, bool)`

GetPageSizeOk returns a tuple with the PageSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageSize

`func (o *ListAllAnalysesOutputBody) SetPageSize(v int64)`

SetPageSize sets PageSize field to given value.


### GetResults

`func (o *ListAllAnalysesOutputBody) GetResults() []AllAnalysesRecordBody`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *ListAllAnalysesOutputBody) GetResultsOk() (*[]AllAnalysesRecordBody, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *ListAllAnalysesOutputBody) SetResults(v []AllAnalysesRecordBody)`

SetResults sets Results field to given value.


### SetResultsNil

`func (o *ListAllAnalysesOutputBody) SetResultsNil(b bool)`

 SetResultsNil sets the value for Results to be an explicit nil

### UnsetResults
`func (o *ListAllAnalysesOutputBody) UnsetResults()`

UnsetResults ensures that no value is present for Results, not even an explicit nil
### GetTotalSize

`func (o *ListAllAnalysesOutputBody) GetTotalSize() int64`

GetTotalSize returns the TotalSize field if non-nil, zero value otherwise.

### GetTotalSizeOk

`func (o *ListAllAnalysesOutputBody) GetTotalSizeOk() (*int64, bool)`

GetTotalSizeOk returns a tuple with the TotalSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalSize

`func (o *ListAllAnalysesOutputBody) SetTotalSize(v int64)`

SetTotalSize sets TotalSize field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


