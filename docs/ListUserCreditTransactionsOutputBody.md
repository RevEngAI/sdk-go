# ListUserCreditTransactionsOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NextPageToken** | Pointer to **string** | Opaque cursor to fetch the next page; empty on the last page | [optional] 
**Results** | [**[]CreditTransactionBody**](CreditTransactionBody.md) | The page of entries, newest first | 

## Methods

### NewListUserCreditTransactionsOutputBody

`func NewListUserCreditTransactionsOutputBody(results []CreditTransactionBody, ) *ListUserCreditTransactionsOutputBody`

NewListUserCreditTransactionsOutputBody instantiates a new ListUserCreditTransactionsOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListUserCreditTransactionsOutputBodyWithDefaults

`func NewListUserCreditTransactionsOutputBodyWithDefaults() *ListUserCreditTransactionsOutputBody`

NewListUserCreditTransactionsOutputBodyWithDefaults instantiates a new ListUserCreditTransactionsOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNextPageToken

`func (o *ListUserCreditTransactionsOutputBody) GetNextPageToken() string`

GetNextPageToken returns the NextPageToken field if non-nil, zero value otherwise.

### GetNextPageTokenOk

`func (o *ListUserCreditTransactionsOutputBody) GetNextPageTokenOk() (*string, bool)`

GetNextPageTokenOk returns a tuple with the NextPageToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPageToken

`func (o *ListUserCreditTransactionsOutputBody) SetNextPageToken(v string)`

SetNextPageToken sets NextPageToken field to given value.

### HasNextPageToken

`func (o *ListUserCreditTransactionsOutputBody) HasNextPageToken() bool`

HasNextPageToken returns a boolean if a field has been set.

### GetResults

`func (o *ListUserCreditTransactionsOutputBody) GetResults() []CreditTransactionBody`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *ListUserCreditTransactionsOutputBody) GetResultsOk() (*[]CreditTransactionBody, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *ListUserCreditTransactionsOutputBody) SetResults(v []CreditTransactionBody)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


