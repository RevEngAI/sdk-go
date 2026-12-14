# BinariesAPI

All URIs are relative to *https://api.reveng.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DownloadZippedBinary**](BinariesAPI.md#DownloadZippedBinary) | **Get** /v2/binaries/{binary_id}/download-zipped | Downloads a zipped binary with password protection
[**GetBinaryAdditionalDetails**](BinariesAPI.md#GetBinaryAdditionalDetails) | **Get** /v2/binaries/{binary_id}/additional-details | Gets the additional details of a binary
[**GetBinaryAdditionalDetailsStatus**](BinariesAPI.md#GetBinaryAdditionalDetailsStatus) | **Get** /v2/binaries/{binary_id}/additional-details/status | Gets the status of the additional details task for a binary
[**GetBinaryAdditionalDetailsStatus_0**](BinariesAPI.md#GetBinaryAdditionalDetailsStatus_0) | **Get** /v3/binaries/{binary_id}/additional-details/status | Get the additional-details extraction status for a binary.
[**GetBinaryAdditionalDetails_0**](BinariesAPI.md#GetBinaryAdditionalDetails_0) | **Get** /v3/binaries/{binary_id}/additional-details | Get additional details for a binary.
[**GetBinaryDetails**](BinariesAPI.md#GetBinaryDetails) | **Get** /v2/binaries/{binary_id}/details | Gets the details of a binary
[**GetBinaryDieInfo**](BinariesAPI.md#GetBinaryDieInfo) | **Get** /v2/binaries/{binary_id}/die-info | Gets the die info of a binary
[**GetBinaryExternals**](BinariesAPI.md#GetBinaryExternals) | **Get** /v2/binaries/{binary_id}/externals | Gets the external details of a binary
[**GetBinaryRelatedStatus**](BinariesAPI.md#GetBinaryRelatedStatus) | **Get** /v2/binaries/{binary_id}/related/status | Gets the status of the unpack binary task for a binary
[**GetRelatedBinaries**](BinariesAPI.md#GetRelatedBinaries) | **Get** /v2/binaries/{binary_id}/related | Gets the related binaries of a binary.
[**V3DownloadBinaryZipped**](BinariesAPI.md#V3DownloadBinaryZipped) | **Get** /v3/binaries/{binary_id}/download-zipped | Download a binary as a password-protected zip.
[**V3GetBinaryDieInfo**](BinariesAPI.md#V3GetBinaryDieInfo) | **Get** /v3/binaries/{binary_id}/die-info | Get Detect It Easy matches for a binary.
[**V3GetBinaryExternals**](BinariesAPI.md#V3GetBinaryExternals) | **Get** /v3/binaries/{binary_id}/externals | Get third-party threat-intel lookups for a binary.
[**V3GetBinaryRelated**](BinariesAPI.md#V3GetBinaryRelated) | **Get** /v3/binaries/{binary_id}/related | Get the binaries related to this one by unpacking.
[**V3GetBinaryRelatedStatus**](BinariesAPI.md#V3GetBinaryRelatedStatus) | **Get** /v3/binaries/{binary_id}/related/status | Get the archive-unpacking status for a binary.
[**V3ListLibraries**](BinariesAPI.md#V3ListLibraries) | **Get** /v3/libraries | Look up the libraries of binaries in the RevEng.AI library corpus.
[**V3ListMalwareFamilies**](BinariesAPI.md#V3ListMalwareFamilies) | **Get** /v3/malware-families | Look up the malware families of binaries in the RevEng.AI malware corpus.
[**V3ListTopLibraries**](BinariesAPI.md#V3ListTopLibraries) | **Get** /v3/libraries/top | List the libraries most matched in the last 7 days.
[**V3ListTopMalwareFamilies**](BinariesAPI.md#V3ListTopMalwareFamilies) | **Get** /v3/malware-families/top | List the malware families most matched in the last 7 days.
[**V3SearchBinaries**](BinariesAPI.md#V3SearchBinaries) | **Get** /v3/binaries | Search binaries
[**V3UploadFile**](BinariesAPI.md#V3UploadFile) | **Post** /v3/upload | Upload a file.



## DownloadZippedBinary

> *os.File DownloadZippedBinary(ctx, binaryId).Execute()

Downloads a zipped binary with password protection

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.DownloadZippedBinary(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.DownloadZippedBinary``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DownloadZippedBinary`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.DownloadZippedBinary`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDownloadZippedBinaryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[***os.File**](*os.File.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/zip, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryAdditionalDetails

> BaseResponseBinaryAdditionalResponse GetBinaryAdditionalDetails(ctx, binaryId).Execute()

Gets the additional details of a binary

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryAdditionalDetails(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryAdditionalDetails``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryAdditionalDetails`: BaseResponseBinaryAdditionalResponse
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryAdditionalDetails`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryAdditionalDetailsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BaseResponseBinaryAdditionalResponse**](BaseResponseBinaryAdditionalResponse.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryAdditionalDetailsStatus

> BaseResponseAdditionalDetailsStatusResponse GetBinaryAdditionalDetailsStatus(ctx, binaryId).Execute()

Gets the status of the additional details task for a binary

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryAdditionalDetailsStatus(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryAdditionalDetailsStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryAdditionalDetailsStatus`: BaseResponseAdditionalDetailsStatusResponse
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryAdditionalDetailsStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryAdditionalDetailsStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BaseResponseAdditionalDetailsStatusResponse**](BaseResponseAdditionalDetailsStatusResponse.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryAdditionalDetailsStatus_0

> GetAdditionalDetailsStatusOutputBody GetBinaryAdditionalDetailsStatus_0(ctx, binaryId).Execute()

Get the additional-details extraction status for a binary.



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
	binaryId := int64(789) // int64 | Binary ID

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryAdditionalDetailsStatus_0(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryAdditionalDetailsStatus_0``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryAdditionalDetailsStatus_0`: GetAdditionalDetailsStatusOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryAdditionalDetailsStatus_0`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int64** | Binary ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryAdditionalDetailsStatus_1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetAdditionalDetailsStatusOutputBody**](GetAdditionalDetailsStatusOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryAdditionalDetails_0

> GetAdditionalDetailsOutputBody GetBinaryAdditionalDetails_0(ctx, binaryId).Execute()

Get additional details for a binary.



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
	binaryId := int64(789) // int64 | Binary ID

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryAdditionalDetails_0(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryAdditionalDetails_0``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryAdditionalDetails_0`: GetAdditionalDetailsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryAdditionalDetails_0`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int64** | Binary ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryAdditionalDetails_2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetAdditionalDetailsOutputBody**](GetAdditionalDetailsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryDetails

> BaseResponseBinaryDetailsResponse GetBinaryDetails(ctx, binaryId).Execute()

Gets the details of a binary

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryDetails(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryDetails``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryDetails`: BaseResponseBinaryDetailsResponse
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryDetails`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryDetailsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BaseResponseBinaryDetailsResponse**](BaseResponseBinaryDetailsResponse.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryDieInfo

> BaseResponseListDieMatch GetBinaryDieInfo(ctx, binaryId).Execute()

Gets the die info of a binary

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryDieInfo(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryDieInfo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryDieInfo`: BaseResponseListDieMatch
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryDieInfo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryDieInfoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BaseResponseListDieMatch**](BaseResponseListDieMatch.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryExternals

> BaseResponseBinaryExternalsResponse GetBinaryExternals(ctx, binaryId).Execute()

Gets the external details of a binary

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryExternals(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryExternals``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryExternals`: BaseResponseBinaryExternalsResponse
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryExternals`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryExternalsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BaseResponseBinaryExternalsResponse**](BaseResponseBinaryExternalsResponse.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBinaryRelatedStatus

> BaseResponseBinariesRelatedStatusResponse GetBinaryRelatedStatus(ctx, binaryId).Execute()

Gets the status of the unpack binary task for a binary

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetBinaryRelatedStatus(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetBinaryRelatedStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBinaryRelatedStatus`: BaseResponseBinariesRelatedStatusResponse
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetBinaryRelatedStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBinaryRelatedStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BaseResponseBinariesRelatedStatusResponse**](BaseResponseBinariesRelatedStatusResponse.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRelatedBinaries

> BaseResponseChildBinariesResponse GetRelatedBinaries(ctx, binaryId).Execute()

Gets the related binaries of a binary.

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
	binaryId := int32(56) // int32 | 

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.GetRelatedBinaries(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.GetRelatedBinaries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetRelatedBinaries`: BaseResponseChildBinariesResponse
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.GetRelatedBinaries`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRelatedBinariesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BaseResponseChildBinariesResponse**](BaseResponseChildBinariesResponse.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3DownloadBinaryZipped

> V3DownloadBinaryZipped(ctx, binaryId).Execute()

Download a binary as a password-protected zip.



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
	binaryId := int64(789) // int64 | Binary ID

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	r, err := apiClient.BinariesAPI.V3DownloadBinaryZipped(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3DownloadBinaryZipped``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int64** | Binary ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3DownloadBinaryZippedRequest struct via the builder pattern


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


## V3GetBinaryDieInfo

> GetDieInfoOutputBody V3GetBinaryDieInfo(ctx, binaryId).Execute()

Get Detect It Easy matches for a binary.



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
	binaryId := int64(789) // int64 | Binary ID

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3GetBinaryDieInfo(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3GetBinaryDieInfo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetBinaryDieInfo`: GetDieInfoOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3GetBinaryDieInfo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int64** | Binary ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetBinaryDieInfoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetDieInfoOutputBody**](GetDieInfoOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3GetBinaryExternals

> GetBinaryExternalsOutputBody V3GetBinaryExternals(ctx, binaryId).Execute()

Get third-party threat-intel lookups for a binary.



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
	binaryId := int64(789) // int64 | Binary ID

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3GetBinaryExternals(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3GetBinaryExternals``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetBinaryExternals`: GetBinaryExternalsOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3GetBinaryExternals`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int64** | Binary ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetBinaryExternalsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetBinaryExternalsOutputBody**](GetBinaryExternalsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3GetBinaryRelated

> GetRelatedBinariesOutputBody V3GetBinaryRelated(ctx, binaryId).Execute()

Get the binaries related to this one by unpacking.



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
	binaryId := int64(789) // int64 | Binary ID

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3GetBinaryRelated(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3GetBinaryRelated``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetBinaryRelated`: GetRelatedBinariesOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3GetBinaryRelated`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int64** | Binary ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetBinaryRelatedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetRelatedBinariesOutputBody**](GetRelatedBinariesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3GetBinaryRelatedStatus

> GetRelatedStatusOutputBody V3GetBinaryRelatedStatus(ctx, binaryId).Execute()

Get the archive-unpacking status for a binary.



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
	binaryId := int64(789) // int64 | Binary ID

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3GetBinaryRelatedStatus(context.Background(), binaryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3GetBinaryRelatedStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3GetBinaryRelatedStatus`: GetRelatedStatusOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3GetBinaryRelatedStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**binaryId** | **int64** | Binary ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiV3GetBinaryRelatedStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetRelatedStatusOutputBody**](GetRelatedStatusOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListLibraries

> ListLibrariesOutputBody V3ListLibraries(ctx).BinaryIds(binaryIds).Execute()

Look up the libraries of binaries in the RevEng.AI library corpus.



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
	binaryIds := []int64{int64(123)} // []int64 | Binaries to look up, typically those a function-matching run found in the library corpus.

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3ListLibraries(context.Background()).BinaryIds(binaryIds).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3ListLibraries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListLibraries`: ListLibrariesOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3ListLibraries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3ListLibrariesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **binaryIds** | **[]int64** | Binaries to look up, typically those a function-matching run found in the library corpus. | 

### Return type

[**ListLibrariesOutputBody**](ListLibrariesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListMalwareFamilies

> ListMalwareFamiliesOutputBody V3ListMalwareFamilies(ctx).BinaryIds(binaryIds).Execute()

Look up the malware families of binaries in the RevEng.AI malware corpus.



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
	binaryIds := []int64{int64(123)} // []int64 | Binaries to look up, typically those a function-matching run found in the malware corpus.

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3ListMalwareFamilies(context.Background()).BinaryIds(binaryIds).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3ListMalwareFamilies``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListMalwareFamilies`: ListMalwareFamiliesOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3ListMalwareFamilies`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3ListMalwareFamiliesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **binaryIds** | **[]int64** | Binaries to look up, typically those a function-matching run found in the malware corpus. | 

### Return type

[**ListMalwareFamiliesOutputBody**](ListMalwareFamiliesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListTopLibraries

> ListTopLibrariesOutputBody V3ListTopLibraries(ctx).Limit(limit).Execute()

List the libraries most matched in the last 7 days.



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
	limit := int64(789) // int64 | Number of families to return. (optional) (default to 8)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3ListTopLibraries(context.Background()).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3ListTopLibraries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListTopLibraries`: ListTopLibrariesOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3ListTopLibraries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3ListTopLibrariesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int64** | Number of families to return. | [default to 8]

### Return type

[**ListTopLibrariesOutputBody**](ListTopLibrariesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3ListTopMalwareFamilies

> ListTopFamiliesOutputBody V3ListTopMalwareFamilies(ctx).Limit(limit).Execute()

List the malware families most matched in the last 7 days.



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
	limit := int64(789) // int64 | Number of families to return. (optional) (default to 8)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3ListTopMalwareFamilies(context.Background()).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3ListTopMalwareFamilies``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3ListTopMalwareFamilies`: ListTopFamiliesOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3ListTopMalwareFamilies`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3ListTopMalwareFamiliesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int64** | Number of families to return. | [default to 8]

### Return type

[**ListTopFamiliesOutputBody**](ListTopFamiliesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3SearchBinaries

> SearchBinariesOutputBody V3SearchBinaries(ctx).PartialName(partialName).ExactName(exactName).PartialSha256(partialSha256).Tags(tags).ModelName(modelName).UserFilesOnly(userFilesOnly).ExcludeBinaryId(excludeBinaryId).UserIds(userIds).Limit(limit).Offset(offset).Execute()

Search binaries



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
	partialName := "partialName_example" // string | Partial or full binary name to search for (optional)
	exactName := "exactName_example" // string | Full binary name to match, ignoring case (optional)
	partialSha256 := "partialSha256_example" // string | Partial or full SHA-256 hash to search for (optional)
	tags := []*string{"Inner_example"} // []*string | Restrict results to binaries carrying at least one of these tags (optional)
	modelName := "modelName_example" // string | Restrict results to binaries analysed with this model (optional)
	userFilesOnly := true // bool | Restrict results to files the caller uploaded themself (optional) (default to false)
	excludeBinaryId := int64(789) // int64 | A binary ID to exclude from the results (optional)
	userIds := []int64{int64(123)} // []int64 | Restrict results to binaries owned by one of these user IDs (optional)
	limit := int64(789) // int64 | Maximum results to return (optional) (default to 10)
	offset := int64(789) // int64 | Number of results to skip (optional) (default to 0)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3SearchBinaries(context.Background()).PartialName(partialName).ExactName(exactName).PartialSha256(partialSha256).Tags(tags).ModelName(modelName).UserFilesOnly(userFilesOnly).ExcludeBinaryId(excludeBinaryId).UserIds(userIds).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3SearchBinaries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3SearchBinaries`: SearchBinariesOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3SearchBinaries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3SearchBinariesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **partialName** | **string** | Partial or full binary name to search for | 
 **exactName** | **string** | Full binary name to match, ignoring case | 
 **partialSha256** | **string** | Partial or full SHA-256 hash to search for | 
 **tags** | **[]string** | Restrict results to binaries carrying at least one of these tags | 
 **modelName** | **string** | Restrict results to binaries analysed with this model | 
 **userFilesOnly** | **bool** | Restrict results to files the caller uploaded themself | [default to false]
 **excludeBinaryId** | **int64** | A binary ID to exclude from the results | 
 **userIds** | **[]int64** | Restrict results to binaries owned by one of these user IDs | 
 **limit** | **int64** | Maximum results to return | [default to 10]
 **offset** | **int64** | Number of results to skip | [default to 0]

### Return type

[**SearchBinariesOutputBody**](SearchBinariesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V3UploadFile

> UploadOutputBody V3UploadFile(ctx).File(file).UploadFileType(uploadFileType).ForceOverwrite(forceOverwrite).Execute()

Upload a file.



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
	file := os.NewFile(1234, "some_file") // *os.File | The file's raw bytes.
	uploadFileType := "uploadFileType_example" // string | The kind of file being uploaded.
	forceOverwrite := true // bool | Re-upload and overwrite even if a file with this hash already exists. (optional)

	configuration := revengai.NewConfiguration()
	apiClient := revengai.NewAPIClient(configuration)
	resp, r, err := apiClient.BinariesAPI.V3UploadFile(context.Background()).File(file).UploadFileType(uploadFileType).ForceOverwrite(forceOverwrite).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BinariesAPI.V3UploadFile``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V3UploadFile`: UploadOutputBody
	fmt.Fprintf(os.Stdout, "Response from `BinariesAPI.V3UploadFile`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV3UploadFileRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | ***os.File** | The file&#39;s raw bytes. | 
 **uploadFileType** | **string** | The kind of file being uploaded. | 
 **forceOverwrite** | **bool** | Re-upload and overwrite even if a file with this hash already exists. | 

### Return type

[**UploadOutputBody**](UploadOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

