# InvestigationsAPI

All URIs are relative to *https://api.reveng.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V3AnalyseInvestigationEvidence**](InvestigationsAPI.md#V3AnalyseInvestigationEvidence) | **Post** /v3/investigations/{investigation_id}/evidence/{evidence_id}/analyse | Analyse a file held as evidence of an investigation.
[**V3CreateInvestigation**](InvestigationsAPI.md#V3CreateInvestigation) | **Post** /v3/investigations | Create an investigation.
[**V3CreateInvestigationConversation**](InvestigationsAPI.md#V3CreateInvestigationConversation) | **Post** /v3/investigations/{investigation_id}/conversations | Get or start the conversation of an investigation.
[**V3DeleteInvestigation**](InvestigationsAPI.md#V3DeleteInvestigation) | **Delete** /v3/investigations/{investigation_id} | Delete an investigation.
[**V3DeleteInvestigationEvidence**](InvestigationsAPI.md#V3DeleteInvestigationEvidence) | **Delete** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Remove a piece of evidence from an investigation.
[**V3DownloadInvestigationEvidence**](InvestigationsAPI.md#V3DownloadInvestigationEvidence) | **Get** /v3/investigations/{investigation_id}/evidence/{evidence_id}/download | Download a piece of evidence of an investigation.
[**V3DownloadInvestigationExport**](InvestigationsAPI.md#V3DownloadInvestigationExport) | **Get** /v3/investigations/{investigation_id}/export/{task_id} | Download an investigation export.
[**V3ExtractInvestigationEvidence**](InvestigationsAPI.md#V3ExtractInvestigationEvidence) | **Post** /v3/investigations/{investigation_id}/evidence/{evidence_id}/extract | Extract an archive held as evidence of an investigation.
[**V3GetInvestigation**](InvestigationsAPI.md#V3GetInvestigation) | **Get** /v3/investigations/{investigation_id} | Get an investigation.
[**V3GetInvestigationEvidence**](InvestigationsAPI.md#V3GetInvestigationEvidence) | **Get** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Get one piece of evidence of an investigation.
[**V3GetInvestigationExportOperation**](InvestigationsAPI.md#V3GetInvestigationExportOperation) | **Get** /v3/operations/investigation-export/{task_id} | Get an investigation export operation.
[**V3GetInvestigationFinding**](InvestigationsAPI.md#V3GetInvestigationFinding) | **Get** /v3/investigations/{investigation_id}/findings/{finding_id} | Get a finding of an investigation.
[**V3ListInvestigationAgentRuns**](InvestigationsAPI.md#V3ListInvestigationAgentRuns) | **Get** /v3/investigations/agent-runs | List agent runs on investigations.
[**V3ListInvestigationConversations**](InvestigationsAPI.md#V3ListInvestigationConversations) | **Get** /v3/investigations/{investigation_id}/conversations | List the conversations of an investigation.
[**V3ListInvestigationEvents**](InvestigationsAPI.md#V3ListInvestigationEvents) | **Get** /v3/investigations/{investigation_id}/events | List an investigation&#39;s events.
[**V3ListInvestigationEvidence**](InvestigationsAPI.md#V3ListInvestigationEvidence) | **Get** /v3/investigations/{investigation_id}/evidence | List the evidence of an investigation.
[**V3ListInvestigationFindings**](InvestigationsAPI.md#V3ListInvestigationFindings) | **Get** /v3/investigations/{investigation_id}/findings | List the findings of an investigation.
[**V3ListInvestigationSpend**](InvestigationsAPI.md#V3ListInvestigationSpend) | **Get** /v3/investigations/{investigation_id}/spend | List what an investigation spent.
[**V3ListInvestigations**](InvestigationsAPI.md#V3ListInvestigations) | **Get** /v3/investigations | List investigations.
[**V3PatchInvestigation**](InvestigationsAPI.md#V3PatchInvestigation) | **Patch** /v3/investigations/{investigation_id} | Update an investigation.
[**V3PatchInvestigationEvidence**](InvestigationsAPI.md#V3PatchInvestigationEvidence) | **Patch** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Rename a piece of evidence of an investigation.
[**V3QueueInvestigationExport**](InvestigationsAPI.md#V3QueueInvestigationExport) | **Post** /v3/investigations/{investigation_id}:export | Start exporting an investigation.
[**V3SetInvestigationBudget**](InvestigationsAPI.md#V3SetInvestigationBudget) | **Put** /v3/investigations/{investigation_id}/budget | Set the budget of an investigation.
[**V3UploadInvestigationEvidence**](InvestigationsAPI.md#V3UploadInvestigationEvidence) | **Post** /v3/investigations/{investigation_id}/evidence | Upload a file as evidence of an investigation.
[**V3Websocket**](InvestigationsAPI.md#V3Websocket) | **Get** /v3/ws | Open the WebSocket.



## V3AnalyseInvestigationEvidence

> EvidenceBody V3AnalyseInvestigationEvidence(ctx, investigationId, evidenceId).AnalyseEvidenceRequest(analyseEvidenceRequest).Execute()

Analyse a file held as evidence of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	evidenceId := int64(789) // int64 | 
	analyseEvidenceRequest := *revengai.NewAnalyseEvidenceRequest([]revengai.AnalyseEvidenceOperation{*revengai.NewAnalyseEvidenceOperation("Operation_example")}) // AnalyseEvidenceRequest | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3AnalyseInvestigationEvidence(context.Background(), investigationId, evidenceId).AnalyseEvidenceRequest(analyseEvidenceRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3AnalyseInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3AnalyseInvestigationEvidence`: EvidenceBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3AnalyseInvestigationEvidence`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**evidenceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3AnalyseInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **analyseEvidenceRequest** | [**AnalyseEvidenceRequest**](AnalyseEvidenceRequest.md) |  | 

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3CreateInvestigation

> InvestigationBody V3CreateInvestigation(ctx).CreateInvestigationInputBody(createInvestigationInputBody).Execute()

Create an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	createInvestigationInputBody := *revengai.NewCreateInvestigationInputBody("CaseType_example", "Name_example", "Severity_example") // CreateInvestigationInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3CreateInvestigation(context.Background()).CreateInvestigationInputBody(createInvestigationInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3CreateInvestigation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3CreateInvestigation`: InvestigationBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3CreateInvestigation`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3CreateInvestigationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInvestigationInputBody** | [**CreateInvestigationInputBody**](CreateInvestigationInputBody.md) |  | 

### Return type

[**InvestigationBody**](InvestigationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3CreateInvestigationConversation

> ConversationBody V3CreateInvestigationConversation(ctx, investigationId).CreateConversationInputBody(createConversationInputBody).Execute()

Get or start the conversation of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	createConversationInputBody := *revengai.NewCreateConversationInputBody() // CreateConversationInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3CreateInvestigationConversation(context.Background(), investigationId).CreateConversationInputBody(createConversationInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3CreateInvestigationConversation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3CreateInvestigationConversation`: ConversationBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3CreateInvestigationConversation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3CreateInvestigationConversationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createConversationInputBody** | [**CreateConversationInputBody**](CreateConversationInputBody.md) |  | 

### Return type

[**ConversationBody**](ConversationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3DeleteInvestigation

> V3DeleteInvestigation(ctx, investigationId).Execute()

Delete an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.InvestigationsAPI.V3DeleteInvestigation(context.Background(), investigationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3DeleteInvestigation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3DeleteInvestigationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3DeleteInvestigationEvidence

> V3DeleteInvestigationEvidence(ctx, investigationId, evidenceId).Execute()

Remove a piece of evidence from an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	evidenceId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.InvestigationsAPI.V3DeleteInvestigationEvidence(context.Background(), investigationId, evidenceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3DeleteInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**evidenceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3DeleteInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3DownloadInvestigationEvidence

> V3DownloadInvestigationEvidence(ctx, investigationId, evidenceId).Execute()

Download a piece of evidence of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	evidenceId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.InvestigationsAPI.V3DownloadInvestigationEvidence(context.Background(), investigationId, evidenceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3DownloadInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**evidenceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3DownloadInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3DownloadInvestigationExport

> V3DownloadInvestigationExport(ctx, investigationId, taskId).Execute()

Download an investigation export.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	taskId := "taskId_example" // string | Task ID returned by starting the export

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.InvestigationsAPI.V3DownloadInvestigationExport(context.Background(), investigationId, taskId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3DownloadInvestigationExport``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**taskId** | **string** | Task ID returned by starting the export | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3DownloadInvestigationExportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ExtractInvestigationEvidence

> V3ExtractInvestigationEvidence(ctx, investigationId, evidenceId).ExtractEvidenceInputBody(extractEvidenceInputBody).Execute()

Extract an archive held as evidence of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	evidenceId := int64(789) // int64 | 
	extractEvidenceInputBody := *revengai.NewExtractEvidenceInputBody() // ExtractEvidenceInputBody |  (optional)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.InvestigationsAPI.V3ExtractInvestigationEvidence(context.Background(), investigationId, evidenceId).ExtractEvidenceInputBody(extractEvidenceInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ExtractInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**evidenceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3ExtractInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **extractEvidenceInputBody** | [**ExtractEvidenceInputBody**](ExtractEvidenceInputBody.md) |  | 

### Return type

 (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3GetInvestigation

> GetInvestigationOutputBody V3GetInvestigation(ctx, investigationId).Execute()

Get an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3GetInvestigation(context.Background(), investigationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3GetInvestigation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetInvestigation`: GetInvestigationOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3GetInvestigation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetInvestigationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetInvestigationOutputBody**](GetInvestigationOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3GetInvestigationEvidence

> EvidenceBody V3GetInvestigationEvidence(ctx, investigationId, evidenceId).Execute()

Get one piece of evidence of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	evidenceId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3GetInvestigationEvidence(context.Background(), investigationId, evidenceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3GetInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetInvestigationEvidence`: EvidenceBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3GetInvestigationEvidence`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**evidenceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3GetInvestigationExportOperation

> OperationInvestigationExportMetadataInvestigationExportResult V3GetInvestigationExportOperation(ctx, taskId).Execute()

Get an investigation export operation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	taskId := "taskId_example" // string | Task ID returned by starting the export

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3GetInvestigationExportOperation(context.Background(), taskId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3GetInvestigationExportOperation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetInvestigationExportOperation`: OperationInvestigationExportMetadataInvestigationExportResult
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3GetInvestigationExportOperation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**taskId** | **string** | Task ID returned by starting the export | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetInvestigationExportOperationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**OperationInvestigationExportMetadataInvestigationExportResult**](OperationInvestigationExportMetadataInvestigationExportResult.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3GetInvestigationFinding

> GetFindingOutputBody V3GetInvestigationFinding(ctx, investigationId, findingId).Execute()

Get a finding of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	findingId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3GetInvestigationFinding(context.Background(), investigationId, findingId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3GetInvestigationFinding``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetInvestigationFinding`: GetFindingOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3GetInvestigationFinding`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**findingId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetInvestigationFindingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetFindingOutputBody**](GetFindingOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListInvestigationAgentRuns

> ListAgentRunsOutputBody V3ListInvestigationAgentRuns(ctx).InvestigationId(investigationId).OwnerId(ownerId).Status(status).Severity(severity).Search(search).Limit(limit).Offset(offset).Execute()

List agent runs on investigations.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | Only return runs on the files of this investigation. 0 returns runs across every investigation you can see. (optional) (default to 0)
	ownerId := []int64{int64(123)} // []int64 | Only return runs in investigations owned by one of these user IDs. (optional)
	status := []string{"Status_example"} // []string | Only return runs in investigations in one of these statuses. (optional)
	severity := []string{"Severity_example"} // []string | Only return runs in investigations with one of these severities. (optional)
	search := "search_example" // string | Only return runs in investigations whose name contains this text, ignoring case. (optional)
	limit := int64(789) // int64 |  (optional) (default to 20)
	offset := int64(789) // int64 |  (optional) (default to 0)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3ListInvestigationAgentRuns(context.Background()).InvestigationId(investigationId).OwnerId(ownerId).Status(status).Severity(severity).Search(search).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ListInvestigationAgentRuns``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListInvestigationAgentRuns`: ListAgentRunsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3ListInvestigationAgentRuns`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3ListInvestigationAgentRunsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigationId** | **int64** | Only return runs on the files of this investigation. 0 returns runs across every investigation you can see. | [default to 0]
 **ownerId** | **[]int64** | Only return runs in investigations owned by one of these user IDs. | 
 **status** | **[]string** | Only return runs in investigations in one of these statuses. | 
 **severity** | **[]string** | Only return runs in investigations with one of these severities. | 
 **search** | **string** | Only return runs in investigations whose name contains this text, ignoring case. | 
 **limit** | **int64** |  | [default to 20]
 **offset** | **int64** |  | [default to 0]

### Return type

[**ListAgentRunsOutputBody**](ListAgentRunsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListInvestigationConversations

> ListConversationsOutputBody V3ListInvestigationConversations(ctx, investigationId).Limit(limit).Offset(offset).Execute()

List the conversations of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	limit := int64(789) // int64 |  (optional) (default to 20)
	offset := int64(789) // int64 |  (optional) (default to 0)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3ListInvestigationConversations(context.Background(), investigationId).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ListInvestigationConversations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListInvestigationConversations`: ListConversationsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3ListInvestigationConversations`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3ListInvestigationConversationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int64** |  | [default to 20]
 **offset** | **int64** |  | [default to 0]

### Return type

[**ListConversationsOutputBody**](ListConversationsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListInvestigationEvents

> ListEventsOutputBody V3ListInvestigationEvents(ctx, investigationId).After(after).Limit(limit).Execute()

List an investigation's events.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	after := int64(789) // int64 | Return events with a seq greater than this. Pass the previous page's next_after; 0 starts at the first event. (optional) (default to 0)
	limit := int64(789) // int64 | Most events to return. (optional) (default to 100)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3ListInvestigationEvents(context.Background(), investigationId).After(after).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ListInvestigationEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListInvestigationEvents`: ListEventsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3ListInvestigationEvents`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3ListInvestigationEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **after** | **int64** | Return events with a seq greater than this. Pass the previous page&#39;s next_after; 0 starts at the first event. | [default to 0]
 **limit** | **int64** | Most events to return. | [default to 100]

### Return type

[**ListEventsOutputBody**](ListEventsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListInvestigationEvidence

> ListEvidenceOutputBody V3ListInvestigationEvidence(ctx, investigationId).Execute()

List the evidence of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3ListInvestigationEvidence(context.Background(), investigationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ListInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListInvestigationEvidence`: ListEvidenceOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3ListInvestigationEvidence`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3ListInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListEvidenceOutputBody**](ListEvidenceOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListInvestigationFindings

> ListFindingsOutputBody V3ListInvestigationFindings(ctx, investigationId).FindingType(findingType).Severity(severity).Limit(limit).Offset(offset).Execute()

List the findings of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	findingType := []string{"FindingType_example"} // []string | Only return findings of one of these types. (optional)
	severity := []string{"Severity_example"} // []string | Only return findings with one of these severities. (optional)
	limit := int64(789) // int64 |  (optional) (default to 20)
	offset := int64(789) // int64 |  (optional) (default to 0)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3ListInvestigationFindings(context.Background(), investigationId).FindingType(findingType).Severity(severity).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ListInvestigationFindings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListInvestigationFindings`: ListFindingsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3ListInvestigationFindings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3ListInvestigationFindingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **findingType** | **[]string** | Only return findings of one of these types. | 
 **severity** | **[]string** | Only return findings with one of these severities. | 
 **limit** | **int64** |  | [default to 20]
 **offset** | **int64** |  | [default to 0]

### Return type

[**ListFindingsOutputBody**](ListFindingsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListInvestigationSpend

> ListSpendOutputBody V3ListInvestigationSpend(ctx, investigationId).Limit(limit).Offset(offset).Execute()

List what an investigation spent.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	limit := int64(789) // int64 |  (optional) (default to 20)
	offset := int64(789) // int64 |  (optional) (default to 0)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3ListInvestigationSpend(context.Background(), investigationId).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ListInvestigationSpend``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListInvestigationSpend`: ListSpendOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3ListInvestigationSpend`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3ListInvestigationSpendRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int64** |  | [default to 20]
 **offset** | **int64** |  | [default to 0]

### Return type

[**ListSpendOutputBody**](ListSpendOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListInvestigations

> ListInvestigationsOutputBody V3ListInvestigations(ctx).Status(status).Severity(severity).CaseType(caseType).OwnerId(ownerId).Search(search).OrderBy(orderBy).Order(order).Limit(limit).Offset(offset).Execute()

List investigations.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	status := []string{"Status_example"} // []string | Only return investigations in one of these statuses. (optional)
	severity := []string{"Severity_example"} // []string | Only return investigations with one of these severities. (optional)
	caseType := []string{"CaseType_example"} // []string | Only return investigations of one of these case types. (optional)
	ownerId := []int64{int64(123)} // []int64 | Only return investigations owned by one of these user IDs. (optional)
	search := "search_example" // string | Only return investigations whose name contains this text, ignoring case. (optional)
	orderBy := "orderBy_example" // string |  (optional) (default to "updated")
	order := "order_example" // string |  (optional) (default to "DESC")
	limit := int64(789) // int64 |  (optional) (default to 20)
	offset := int64(789) // int64 |  (optional) (default to 0)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3ListInvestigations(context.Background()).Status(status).Severity(severity).CaseType(caseType).OwnerId(ownerId).Search(search).OrderBy(orderBy).Order(order).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3ListInvestigations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListInvestigations`: ListInvestigationsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3ListInvestigations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3ListInvestigationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **[]string** | Only return investigations in one of these statuses. | 
 **severity** | **[]string** | Only return investigations with one of these severities. | 
 **caseType** | **[]string** | Only return investigations of one of these case types. | 
 **ownerId** | **[]int64** | Only return investigations owned by one of these user IDs. | 
 **search** | **string** | Only return investigations whose name contains this text, ignoring case. | 
 **orderBy** | **string** |  | [default to &quot;updated&quot;]
 **order** | **string** |  | [default to &quot;DESC&quot;]
 **limit** | **int64** |  | [default to 20]
 **offset** | **int64** |  | [default to 0]

### Return type

[**ListInvestigationsOutputBody**](ListInvestigationsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3PatchInvestigation

> InvestigationBody V3PatchInvestigation(ctx, investigationId).PatchInvestigationInputBody(patchInvestigationInputBody).Execute()

Update an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	patchInvestigationInputBody := *revengai.NewPatchInvestigationInputBody() // PatchInvestigationInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3PatchInvestigation(context.Background(), investigationId).PatchInvestigationInputBody(patchInvestigationInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3PatchInvestigation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3PatchInvestigation`: InvestigationBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3PatchInvestigation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3PatchInvestigationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **patchInvestigationInputBody** | [**PatchInvestigationInputBody**](PatchInvestigationInputBody.md) |  | 

### Return type

[**InvestigationBody**](InvestigationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3PatchInvestigationEvidence

> EvidenceBody V3PatchInvestigationEvidence(ctx, investigationId, evidenceId).PatchEvidenceInputBody(patchEvidenceInputBody).Execute()

Rename a piece of evidence of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	evidenceId := int64(789) // int64 | 
	patchEvidenceInputBody := *revengai.NewPatchEvidenceInputBody("Name_example") // PatchEvidenceInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3PatchInvestigationEvidence(context.Background(), investigationId, evidenceId).PatchEvidenceInputBody(patchEvidenceInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3PatchInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3PatchInvestigationEvidence`: EvidenceBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3PatchInvestigationEvidence`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 
**evidenceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3PatchInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **patchEvidenceInputBody** | [**PatchEvidenceInputBody**](PatchEvidenceInputBody.md) |  | 

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3QueueInvestigationExport

> OperationInvestigationExportMetadataInvestigationExportResult V3QueueInvestigationExport(ctx, investigationId).Execute()

Start exporting an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3QueueInvestigationExport(context.Background(), investigationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3QueueInvestigationExport``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3QueueInvestigationExport`: OperationInvestigationExportMetadataInvestigationExportResult
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3QueueInvestigationExport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3QueueInvestigationExportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**OperationInvestigationExportMetadataInvestigationExportResult**](OperationInvestigationExportMetadataInvestigationExportResult.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3SetInvestigationBudget

> BudgetBody V3SetInvestigationBudget(ctx, investigationId).SetBudgetInputBody(setBudgetInputBody).Execute()

Set the budget of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	setBudgetInputBody := *revengai.NewSetBudgetInputBody(NullableInt64(123)) // SetBudgetInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3SetInvestigationBudget(context.Background(), investigationId).SetBudgetInputBody(setBudgetInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3SetInvestigationBudget``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3SetInvestigationBudget`: BudgetBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3SetInvestigationBudget`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3SetInvestigationBudgetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **setBudgetInputBody** | [**SetBudgetInputBody**](SetBudgetInputBody.md) |  | 

### Return type

[**BudgetBody**](BudgetBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3UploadInvestigationEvidence

> EvidenceBody V3UploadInvestigationEvidence(ctx, investigationId).File(file).Execute()

Upload a file as evidence of an investigation.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	investigationId := int64(789) // int64 | 
	file := os.NewFile(1234, "some_file") // *os.File | The file's raw bytes. Its filename becomes the evidence's name.

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.InvestigationsAPI.V3UploadInvestigationEvidence(context.Background(), investigationId).File(file).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3UploadInvestigationEvidence``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3UploadInvestigationEvidence`: EvidenceBody
	fmt.Fprintf(os.Stdout, "Response from `InvestigationsAPI.V3UploadInvestigationEvidence`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**investigationId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3UploadInvestigationEvidenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **file** | ***os.File** | The file&#39;s raw bytes. Its filename becomes the evidence&#39;s name. | 

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3Websocket

> V3Websocket(ctx).WSClientMessage(wSClientMessage).Execute()

Open the WebSocket.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	revengai "github.com/RevEngAI/sdk-go/v5"
)

func main() {
	wSClientMessage := revengai.WSClientMessage{SubscribeMessage: revengai.NewSubscribeMessage(int64(123), int64(123), "Type_example")} // WSClientMessage |  (optional)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.InvestigationsAPI.V3Websocket(context.Background()).WSClientMessage(wSClientMessage).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `InvestigationsAPI.V3Websocket``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3WebsocketRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wSClientMessage** | [**WSClientMessage**](WSClientMessage.md) |  | 

### Return type

 (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

