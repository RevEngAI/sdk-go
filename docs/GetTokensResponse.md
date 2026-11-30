# GetTokensResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AiDecomp** | **string** | Tokenised AI-decompilation. Includes generated comments. Empty until a run has succeeded. | 
**AnalysisId** | **int64** | Analysis the function belongs to. Scopes every data_type_id below. | 
**PlaceholderToRenderedToken** | [**map[string]RenderedToken**](RenderedToken.md) | Each placeholder token mapped to the value the server would render in its place, and the record it refers to. Null until a run has succeeded. | 
**PlaceholderToUserOverride** | [**map[string]Token**](Token.md) | The overrides on this function, keyed by token, each carrying who chose it. Null until a run has succeeded. | 
**Source** | Pointer to **string** | What produced the decompilation: model, the decompiler model alone; model_repaired_by_llm, the model&#39;s output repaired by an LLM; llm_fallback and llm_repaired, an LLM in the model&#39;s place. Absent until a run has succeeded. | [optional] 
**Truncation** | Pointer to [**TraceTruncationResult**](TraceTruncationResult.md) | Set when the function was longer than the decompiler can read, so the decompilation covers only its first part. Absent when the decompiler saw the whole function, until a run has succeeded, and for runs that predate the check. | [optional] 

## Methods

### NewGetTokensResponse

`func NewGetTokensResponse(aiDecomp string, analysisId int64, placeholderToRenderedToken map[string]RenderedToken, placeholderToUserOverride map[string]Token, ) *GetTokensResponse`

NewGetTokensResponse instantiates a new GetTokensResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetTokensResponseWithDefaults

`func NewGetTokensResponseWithDefaults() *GetTokensResponse`

NewGetTokensResponseWithDefaults instantiates a new GetTokensResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAiDecomp

`func (o *GetTokensResponse) GetAiDecomp() string`

GetAiDecomp returns the AiDecomp field if non-nil, zero value otherwise.

### GetAiDecompOk

`func (o *GetTokensResponse) GetAiDecompOk() (*string, bool)`

GetAiDecompOk returns a tuple with the AiDecomp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiDecomp

`func (o *GetTokensResponse) SetAiDecomp(v string)`

SetAiDecomp sets AiDecomp field to given value.


### GetAnalysisId

`func (o *GetTokensResponse) GetAnalysisId() int64`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *GetTokensResponse) GetAnalysisIdOk() (*int64, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *GetTokensResponse) SetAnalysisId(v int64)`

SetAnalysisId sets AnalysisId field to given value.


### GetPlaceholderToRenderedToken

`func (o *GetTokensResponse) GetPlaceholderToRenderedToken() map[string]RenderedToken`

GetPlaceholderToRenderedToken returns the PlaceholderToRenderedToken field if non-nil, zero value otherwise.

### GetPlaceholderToRenderedTokenOk

`func (o *GetTokensResponse) GetPlaceholderToRenderedTokenOk() (*map[string]RenderedToken, bool)`

GetPlaceholderToRenderedTokenOk returns a tuple with the PlaceholderToRenderedToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaceholderToRenderedToken

`func (o *GetTokensResponse) SetPlaceholderToRenderedToken(v map[string]RenderedToken)`

SetPlaceholderToRenderedToken sets PlaceholderToRenderedToken field to given value.


### GetPlaceholderToUserOverride

`func (o *GetTokensResponse) GetPlaceholderToUserOverride() map[string]Token`

GetPlaceholderToUserOverride returns the PlaceholderToUserOverride field if non-nil, zero value otherwise.

### GetPlaceholderToUserOverrideOk

`func (o *GetTokensResponse) GetPlaceholderToUserOverrideOk() (*map[string]Token, bool)`

GetPlaceholderToUserOverrideOk returns a tuple with the PlaceholderToUserOverride field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaceholderToUserOverride

`func (o *GetTokensResponse) SetPlaceholderToUserOverride(v map[string]Token)`

SetPlaceholderToUserOverride sets PlaceholderToUserOverride field to given value.


### GetSource

`func (o *GetTokensResponse) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *GetTokensResponse) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *GetTokensResponse) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *GetTokensResponse) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetTruncation

`func (o *GetTokensResponse) GetTruncation() TraceTruncationResult`

GetTruncation returns the Truncation field if non-nil, zero value otherwise.

### GetTruncationOk

`func (o *GetTokensResponse) GetTruncationOk() (*TraceTruncationResult, bool)`

GetTruncationOk returns a tuple with the Truncation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncation

`func (o *GetTokensResponse) SetTruncation(v TraceTruncationResult)`

SetTruncation sets Truncation field to given value.

### HasTruncation

`func (o *GetTokensResponse) HasTruncation() bool`

HasTruncation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


