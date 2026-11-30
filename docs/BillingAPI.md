# BillingAPI

All URIs are relative to *https://api.reveng.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V3GetCreditEstimates**](BillingAPI.md#V3GetCreditEstimates) | **Get** /v3/credit-estimates | Get credit estimates.
[**V3ListUserCreditTransactions**](BillingAPI.md#V3ListUserCreditTransactions) | **Get** /v3/users/{user_id}/credit-transactions | List a user&#39;s credit transactions



## V3GetCreditEstimates

> GetCreditEstimatesOutputBody V3GetCreditEstimates(ctx).Execute()

Get credit estimates.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v4"
)

func main() {

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.V3GetCreditEstimates(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.V3GetCreditEstimates``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetCreditEstimates`: GetCreditEstimatesOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.V3GetCreditEstimates`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetCreditEstimatesRequest struct via the builder pattern


### Return type

[**GetCreditEstimatesOutputBody**](GetCreditEstimatesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListUserCreditTransactions

> ListUserCreditTransactionsOutputBody V3ListUserCreditTransactions(ctx, userId).PageSize(pageSize).NextPageToken(nextPageToken).AnalysisId(analysisId).WithoutAnalysis(withoutAnalysis).Direction(direction).Kind(kind).RefundStatus(refundStatus).From(from).To(to).Execute()

List a user's credit transactions



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	revengai "github.com/RevEngAI/sdk-go/v4"
)

func main() {
	userId := int64(789) // int64 | User whose credit history to list
	pageSize := int64(789) // int64 | Maximum number of entries in the page (optional) (default to 100)
	nextPageToken := "nextPageToken_example" // string | Opaque cursor from a previous response's next_page_token. Send the same filters with it (optional)
	analysisId := int64(789) // int64 | Only entries for this analysis. Cannot be combined with without_analysis (optional)
	withoutAnalysis := true // bool | Only entries with no analysis: user-level charges, their refunds, and balance sets. Cannot be combined with analysis_id (optional)
	direction := []string{"Direction_example"} // []string | Only entries in one of these directions. Leave empty for all (optional)
	kind := []string{"Kind_example"} // []string | Only entries of one of these kinds. A refund has the kind of the charge it refunds. Leave empty for all (optional)
	refundStatus := "refundStatus_example" // string | refunded keeps only refunded charges and their refunds; not_refunded drops them (optional) (default to "any")
	from := time.Now() // time.Time | Only entries at or after this time, in RFC 3339 (optional)
	to := time.Now() // time.Time | Only entries before this time, in RFC 3339. Must be after from (optional)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.V3ListUserCreditTransactions(context.Background(), userId).PageSize(pageSize).NextPageToken(nextPageToken).AnalysisId(analysisId).WithoutAnalysis(withoutAnalysis).Direction(direction).Kind(kind).RefundStatus(refundStatus).From(from).To(to).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.V3ListUserCreditTransactions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListUserCreditTransactions`: ListUserCreditTransactionsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.V3ListUserCreditTransactions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userId** | **int64** | User whose credit history to list | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3ListUserCreditTransactionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **int64** | Maximum number of entries in the page | [default to 100]
 **nextPageToken** | **string** | Opaque cursor from a previous response&#39;s next_page_token. Send the same filters with it | 
 **analysisId** | **int64** | Only entries for this analysis. Cannot be combined with without_analysis | 
 **withoutAnalysis** | **bool** | Only entries with no analysis: user-level charges, their refunds, and balance sets. Cannot be combined with analysis_id | 
 **direction** | **[]string** | Only entries in one of these directions. Leave empty for all | 
 **kind** | **[]string** | Only entries of one of these kinds. A refund has the kind of the charge it refunds. Leave empty for all | 
 **refundStatus** | **string** | refunded keeps only refunded charges and their refunds; not_refunded drops them | [default to &quot;any&quot;]
 **from** | **time.Time** | Only entries at or after this time, in RFC 3339 | 
 **to** | **time.Time** | Only entries before this time, in RFC 3339. Must be after from | 

### Return type

[**ListUserCreditTransactionsOutputBody**](ListUserCreditTransactionsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

