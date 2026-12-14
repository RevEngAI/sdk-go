# FunctionGroupsAPI

All URIs are relative to *https://api.reveng.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V3AddFunctionGroupFunctions**](FunctionGroupsAPI.md#V3AddFunctionGroupFunctions) | **Post** /v3/function-groups/{function_group_id}/functions | Add functions to a function group.
[**V3CreateFunctionGroup**](FunctionGroupsAPI.md#V3CreateFunctionGroup) | **Post** /v3/function-groups | Create a function group.
[**V3DeleteFunctionGroup**](FunctionGroupsAPI.md#V3DeleteFunctionGroup) | **Delete** /v3/function-groups/{function_group_id} | Delete a function group.
[**V3GetFunctionGroup**](FunctionGroupsAPI.md#V3GetFunctionGroup) | **Get** /v3/function-groups/{function_group_id} | Get a function group.
[**V3ListFunctionGroups**](FunctionGroupsAPI.md#V3ListFunctionGroups) | **Get** /v3/function-groups | List function groups.
[**V3RemoveFunctionGroupFunctions**](FunctionGroupsAPI.md#V3RemoveFunctionGroupFunctions) | **Delete** /v3/function-groups/{function_group_id}/functions | Remove functions from a function group.



## V3AddFunctionGroupFunctions

> V3AddFunctionGroupFunctions(ctx, functionGroupId).FunctionGroupFunctionsInputBody(functionGroupFunctionsInputBody).Execute()

Add functions to a function group.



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
	functionGroupId := int64(789) // int64 | 
	functionGroupFunctionsInputBody := *revengai.NewFunctionGroupFunctionsInputBody([]int64{int64(123)}) // FunctionGroupFunctionsInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.FunctionGroupsAPI.V3AddFunctionGroupFunctions(context.Background(), functionGroupId).FunctionGroupFunctionsInputBody(functionGroupFunctionsInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FunctionGroupsAPI.V3AddFunctionGroupFunctions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**functionGroupId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3AddFunctionGroupFunctionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **functionGroupFunctionsInputBody** | [**FunctionGroupFunctionsInputBody**](FunctionGroupFunctionsInputBody.md) |  | 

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


## V3CreateFunctionGroup

> FunctionGroupBody V3CreateFunctionGroup(ctx).CreateFunctionGroupInputBody(createFunctionGroupInputBody).Execute()

Create a function group.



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
	createFunctionGroupInputBody := *revengai.NewCreateFunctionGroupInputBody("Name_example") // CreateFunctionGroupInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.FunctionGroupsAPI.V3CreateFunctionGroup(context.Background()).CreateFunctionGroupInputBody(createFunctionGroupInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FunctionGroupsAPI.V3CreateFunctionGroup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3CreateFunctionGroup`: FunctionGroupBody
	fmt.Fprintf(os.Stdout, "Response from `FunctionGroupsAPI.V3CreateFunctionGroup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3CreateFunctionGroupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createFunctionGroupInputBody** | [**CreateFunctionGroupInputBody**](CreateFunctionGroupInputBody.md) |  | 

### Return type

[**FunctionGroupBody**](FunctionGroupBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3DeleteFunctionGroup

> V3DeleteFunctionGroup(ctx, functionGroupId).Execute()

Delete a function group.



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
	functionGroupId := int64(789) // int64 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.FunctionGroupsAPI.V3DeleteFunctionGroup(context.Background(), functionGroupId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FunctionGroupsAPI.V3DeleteFunctionGroup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**functionGroupId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3DeleteFunctionGroupRequest struct via the builder pattern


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


## V3GetFunctionGroup

> GetFunctionGroupOutputBody V3GetFunctionGroup(ctx, functionGroupId).Page(page).PageSize(pageSize).Execute()

Get a function group.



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
	functionGroupId := int64(789) // int64 | 
	page := int64(789) // int64 | Page number of members (1-indexed). (optional) (default to 1)
	pageSize := int64(789) // int64 | Number of members per page. (optional) (default to 100)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.FunctionGroupsAPI.V3GetFunctionGroup(context.Background(), functionGroupId).Page(page).PageSize(pageSize).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FunctionGroupsAPI.V3GetFunctionGroup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetFunctionGroup`: GetFunctionGroupOutputBody
	fmt.Fprintf(os.Stdout, "Response from `FunctionGroupsAPI.V3GetFunctionGroup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**functionGroupId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetFunctionGroupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **int64** | Page number of members (1-indexed). | [default to 1]
 **pageSize** | **int64** | Number of members per page. | [default to 100]

### Return type

[**GetFunctionGroupOutputBody**](GetFunctionGroupOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListFunctionGroups

> ListFunctionGroupsOutputBody V3ListFunctionGroups(ctx).Page(page).PageSize(pageSize).Execute()

List function groups.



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
	page := int64(789) // int64 | Page number (1-indexed). (optional) (default to 1)
	pageSize := int64(789) // int64 |  (optional) (default to 20)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.FunctionGroupsAPI.V3ListFunctionGroups(context.Background()).Page(page).PageSize(pageSize).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FunctionGroupsAPI.V3ListFunctionGroups``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListFunctionGroups`: ListFunctionGroupsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `FunctionGroupsAPI.V3ListFunctionGroups`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3ListFunctionGroupsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int64** | Page number (1-indexed). | [default to 1]
 **pageSize** | **int64** |  | [default to 20]

### Return type

[**ListFunctionGroupsOutputBody**](ListFunctionGroupsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3RemoveFunctionGroupFunctions

> V3RemoveFunctionGroupFunctions(ctx, functionGroupId).FunctionGroupFunctionsInputBody(functionGroupFunctionsInputBody).Execute()

Remove functions from a function group.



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
	functionGroupId := int64(789) // int64 | 
	functionGroupFunctionsInputBody := *revengai.NewFunctionGroupFunctionsInputBody([]int64{int64(123)}) // FunctionGroupFunctionsInputBody | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.FunctionGroupsAPI.V3RemoveFunctionGroupFunctions(context.Background(), functionGroupId).FunctionGroupFunctionsInputBody(functionGroupFunctionsInputBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FunctionGroupsAPI.V3RemoveFunctionGroupFunctions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**functionGroupId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3RemoveFunctionGroupFunctionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **functionGroupFunctionsInputBody** | [**FunctionGroupFunctionsInputBody**](FunctionGroupFunctionsInputBody.md) |  | 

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

