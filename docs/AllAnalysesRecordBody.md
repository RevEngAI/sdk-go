# AllAnalysesRecordBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AnalysisId** | **int64** | Analysis ID | 
**AnalysisScope** | **string** | Scope of the analysis | 
**BaseAddress** | **int64** | Binary base address | 
**BinaryId** | **int64** | Binary ID | 
**BinaryName** | **string** | Binary filename | 
**BinarySize** | **int64** | Binary size in bytes | 
**Creation** | **time.Time** | When the analysis was created | 
**CreditCost** | **int64** | Credit units charged for the analysis | 
**DetectedArchitecture** | **string** | Detected instruction-set architecture; empty when unavailable | 
**DetectedBinaryFormat** | **string** | Detected binary container format; empty when unavailable | 
**DetectedBinaryType** | **string** | Detected operating-system platform; empty when unavailable | 
**DetectedLanguage** | **string** | Detected source language; empty when unavailable | 
**FunctionBoundariesHash** | **string** | Hash of the binary&#39;s provided function boundaries | 
**ModelId** | **int64** | Model ID | 
**ModelName** | **string** | Model name | 
**ModelUpgradeAvailable** | **bool** | True when the analysis ran on a model older than the current one, so its owner can re-analyse it on the latest. Describes the analysis, not the caller&#39;s rights — only the owner may act on it | 
**Sha256Hash** | **string** | SHA-256 hash of the binary | 
**Status** | **string** | Analysis status | 
**SuppliedArchitecture** | **string** | User-supplied instruction-set architecture; \&quot;AUTO\&quot; when not overridden | 
**SuppliedBinaryFormat** | **string** | User-supplied binary container format; \&quot;AUTO\&quot; when not overridden | 
**SuppliedBinaryType** | **string** | User-supplied operating-system platform; \&quot;AUTO\&quot; when not overridden | 
**Tags** | [**[]AnalysisTagBody**](AnalysisTagBody.md) | Tags associated with the binary | 
**TeamId** | **NullableInt64** | ID of the team the analysis belongs to, or null | 
**UserId** | **int64** | ID of the user who owns the analysis | 
**Username** | **string** | Username of the analysis owner | 

## Methods

### NewAllAnalysesRecordBody

`func NewAllAnalysesRecordBody(analysisId int64, analysisScope string, baseAddress int64, binaryId int64, binaryName string, binarySize int64, creation time.Time, creditCost int64, detectedArchitecture string, detectedBinaryFormat string, detectedBinaryType string, detectedLanguage string, functionBoundariesHash string, modelId int64, modelName string, modelUpgradeAvailable bool, sha256Hash string, status string, suppliedArchitecture string, suppliedBinaryFormat string, suppliedBinaryType string, tags []AnalysisTagBody, teamId NullableInt64, userId int64, username string, ) *AllAnalysesRecordBody`

NewAllAnalysesRecordBody instantiates a new AllAnalysesRecordBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllAnalysesRecordBodyWithDefaults

`func NewAllAnalysesRecordBodyWithDefaults() *AllAnalysesRecordBody`

NewAllAnalysesRecordBodyWithDefaults instantiates a new AllAnalysesRecordBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAnalysisId

`func (o *AllAnalysesRecordBody) GetAnalysisId() int64`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *AllAnalysesRecordBody) GetAnalysisIdOk() (*int64, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *AllAnalysesRecordBody) SetAnalysisId(v int64)`

SetAnalysisId sets AnalysisId field to given value.


### GetAnalysisScope

`func (o *AllAnalysesRecordBody) GetAnalysisScope() string`

GetAnalysisScope returns the AnalysisScope field if non-nil, zero value otherwise.

### GetAnalysisScopeOk

`func (o *AllAnalysesRecordBody) GetAnalysisScopeOk() (*string, bool)`

GetAnalysisScopeOk returns a tuple with the AnalysisScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisScope

`func (o *AllAnalysesRecordBody) SetAnalysisScope(v string)`

SetAnalysisScope sets AnalysisScope field to given value.


### GetBaseAddress

`func (o *AllAnalysesRecordBody) GetBaseAddress() int64`

GetBaseAddress returns the BaseAddress field if non-nil, zero value otherwise.

### GetBaseAddressOk

`func (o *AllAnalysesRecordBody) GetBaseAddressOk() (*int64, bool)`

GetBaseAddressOk returns a tuple with the BaseAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseAddress

`func (o *AllAnalysesRecordBody) SetBaseAddress(v int64)`

SetBaseAddress sets BaseAddress field to given value.


### GetBinaryId

`func (o *AllAnalysesRecordBody) GetBinaryId() int64`

GetBinaryId returns the BinaryId field if non-nil, zero value otherwise.

### GetBinaryIdOk

`func (o *AllAnalysesRecordBody) GetBinaryIdOk() (*int64, bool)`

GetBinaryIdOk returns a tuple with the BinaryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinaryId

`func (o *AllAnalysesRecordBody) SetBinaryId(v int64)`

SetBinaryId sets BinaryId field to given value.


### GetBinaryName

`func (o *AllAnalysesRecordBody) GetBinaryName() string`

GetBinaryName returns the BinaryName field if non-nil, zero value otherwise.

### GetBinaryNameOk

`func (o *AllAnalysesRecordBody) GetBinaryNameOk() (*string, bool)`

GetBinaryNameOk returns a tuple with the BinaryName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinaryName

`func (o *AllAnalysesRecordBody) SetBinaryName(v string)`

SetBinaryName sets BinaryName field to given value.


### GetBinarySize

`func (o *AllAnalysesRecordBody) GetBinarySize() int64`

GetBinarySize returns the BinarySize field if non-nil, zero value otherwise.

### GetBinarySizeOk

`func (o *AllAnalysesRecordBody) GetBinarySizeOk() (*int64, bool)`

GetBinarySizeOk returns a tuple with the BinarySize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinarySize

`func (o *AllAnalysesRecordBody) SetBinarySize(v int64)`

SetBinarySize sets BinarySize field to given value.


### GetCreation

`func (o *AllAnalysesRecordBody) GetCreation() time.Time`

GetCreation returns the Creation field if non-nil, zero value otherwise.

### GetCreationOk

`func (o *AllAnalysesRecordBody) GetCreationOk() (*time.Time, bool)`

GetCreationOk returns a tuple with the Creation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreation

`func (o *AllAnalysesRecordBody) SetCreation(v time.Time)`

SetCreation sets Creation field to given value.


### GetCreditCost

`func (o *AllAnalysesRecordBody) GetCreditCost() int64`

GetCreditCost returns the CreditCost field if non-nil, zero value otherwise.

### GetCreditCostOk

`func (o *AllAnalysesRecordBody) GetCreditCostOk() (*int64, bool)`

GetCreditCostOk returns a tuple with the CreditCost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreditCost

`func (o *AllAnalysesRecordBody) SetCreditCost(v int64)`

SetCreditCost sets CreditCost field to given value.


### GetDetectedArchitecture

`func (o *AllAnalysesRecordBody) GetDetectedArchitecture() string`

GetDetectedArchitecture returns the DetectedArchitecture field if non-nil, zero value otherwise.

### GetDetectedArchitectureOk

`func (o *AllAnalysesRecordBody) GetDetectedArchitectureOk() (*string, bool)`

GetDetectedArchitectureOk returns a tuple with the DetectedArchitecture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedArchitecture

`func (o *AllAnalysesRecordBody) SetDetectedArchitecture(v string)`

SetDetectedArchitecture sets DetectedArchitecture field to given value.


### GetDetectedBinaryFormat

`func (o *AllAnalysesRecordBody) GetDetectedBinaryFormat() string`

GetDetectedBinaryFormat returns the DetectedBinaryFormat field if non-nil, zero value otherwise.

### GetDetectedBinaryFormatOk

`func (o *AllAnalysesRecordBody) GetDetectedBinaryFormatOk() (*string, bool)`

GetDetectedBinaryFormatOk returns a tuple with the DetectedBinaryFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedBinaryFormat

`func (o *AllAnalysesRecordBody) SetDetectedBinaryFormat(v string)`

SetDetectedBinaryFormat sets DetectedBinaryFormat field to given value.


### GetDetectedBinaryType

`func (o *AllAnalysesRecordBody) GetDetectedBinaryType() string`

GetDetectedBinaryType returns the DetectedBinaryType field if non-nil, zero value otherwise.

### GetDetectedBinaryTypeOk

`func (o *AllAnalysesRecordBody) GetDetectedBinaryTypeOk() (*string, bool)`

GetDetectedBinaryTypeOk returns a tuple with the DetectedBinaryType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedBinaryType

`func (o *AllAnalysesRecordBody) SetDetectedBinaryType(v string)`

SetDetectedBinaryType sets DetectedBinaryType field to given value.


### GetDetectedLanguage

`func (o *AllAnalysesRecordBody) GetDetectedLanguage() string`

GetDetectedLanguage returns the DetectedLanguage field if non-nil, zero value otherwise.

### GetDetectedLanguageOk

`func (o *AllAnalysesRecordBody) GetDetectedLanguageOk() (*string, bool)`

GetDetectedLanguageOk returns a tuple with the DetectedLanguage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedLanguage

`func (o *AllAnalysesRecordBody) SetDetectedLanguage(v string)`

SetDetectedLanguage sets DetectedLanguage field to given value.


### GetFunctionBoundariesHash

`func (o *AllAnalysesRecordBody) GetFunctionBoundariesHash() string`

GetFunctionBoundariesHash returns the FunctionBoundariesHash field if non-nil, zero value otherwise.

### GetFunctionBoundariesHashOk

`func (o *AllAnalysesRecordBody) GetFunctionBoundariesHashOk() (*string, bool)`

GetFunctionBoundariesHashOk returns a tuple with the FunctionBoundariesHash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionBoundariesHash

`func (o *AllAnalysesRecordBody) SetFunctionBoundariesHash(v string)`

SetFunctionBoundariesHash sets FunctionBoundariesHash field to given value.


### GetModelId

`func (o *AllAnalysesRecordBody) GetModelId() int64`

GetModelId returns the ModelId field if non-nil, zero value otherwise.

### GetModelIdOk

`func (o *AllAnalysesRecordBody) GetModelIdOk() (*int64, bool)`

GetModelIdOk returns a tuple with the ModelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelId

`func (o *AllAnalysesRecordBody) SetModelId(v int64)`

SetModelId sets ModelId field to given value.


### GetModelName

`func (o *AllAnalysesRecordBody) GetModelName() string`

GetModelName returns the ModelName field if non-nil, zero value otherwise.

### GetModelNameOk

`func (o *AllAnalysesRecordBody) GetModelNameOk() (*string, bool)`

GetModelNameOk returns a tuple with the ModelName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelName

`func (o *AllAnalysesRecordBody) SetModelName(v string)`

SetModelName sets ModelName field to given value.


### GetModelUpgradeAvailable

`func (o *AllAnalysesRecordBody) GetModelUpgradeAvailable() bool`

GetModelUpgradeAvailable returns the ModelUpgradeAvailable field if non-nil, zero value otherwise.

### GetModelUpgradeAvailableOk

`func (o *AllAnalysesRecordBody) GetModelUpgradeAvailableOk() (*bool, bool)`

GetModelUpgradeAvailableOk returns a tuple with the ModelUpgradeAvailable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelUpgradeAvailable

`func (o *AllAnalysesRecordBody) SetModelUpgradeAvailable(v bool)`

SetModelUpgradeAvailable sets ModelUpgradeAvailable field to given value.


### GetSha256Hash

`func (o *AllAnalysesRecordBody) GetSha256Hash() string`

GetSha256Hash returns the Sha256Hash field if non-nil, zero value otherwise.

### GetSha256HashOk

`func (o *AllAnalysesRecordBody) GetSha256HashOk() (*string, bool)`

GetSha256HashOk returns a tuple with the Sha256Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256Hash

`func (o *AllAnalysesRecordBody) SetSha256Hash(v string)`

SetSha256Hash sets Sha256Hash field to given value.


### GetStatus

`func (o *AllAnalysesRecordBody) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AllAnalysesRecordBody) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AllAnalysesRecordBody) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetSuppliedArchitecture

`func (o *AllAnalysesRecordBody) GetSuppliedArchitecture() string`

GetSuppliedArchitecture returns the SuppliedArchitecture field if non-nil, zero value otherwise.

### GetSuppliedArchitectureOk

`func (o *AllAnalysesRecordBody) GetSuppliedArchitectureOk() (*string, bool)`

GetSuppliedArchitectureOk returns a tuple with the SuppliedArchitecture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuppliedArchitecture

`func (o *AllAnalysesRecordBody) SetSuppliedArchitecture(v string)`

SetSuppliedArchitecture sets SuppliedArchitecture field to given value.


### GetSuppliedBinaryFormat

`func (o *AllAnalysesRecordBody) GetSuppliedBinaryFormat() string`

GetSuppliedBinaryFormat returns the SuppliedBinaryFormat field if non-nil, zero value otherwise.

### GetSuppliedBinaryFormatOk

`func (o *AllAnalysesRecordBody) GetSuppliedBinaryFormatOk() (*string, bool)`

GetSuppliedBinaryFormatOk returns a tuple with the SuppliedBinaryFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuppliedBinaryFormat

`func (o *AllAnalysesRecordBody) SetSuppliedBinaryFormat(v string)`

SetSuppliedBinaryFormat sets SuppliedBinaryFormat field to given value.


### GetSuppliedBinaryType

`func (o *AllAnalysesRecordBody) GetSuppliedBinaryType() string`

GetSuppliedBinaryType returns the SuppliedBinaryType field if non-nil, zero value otherwise.

### GetSuppliedBinaryTypeOk

`func (o *AllAnalysesRecordBody) GetSuppliedBinaryTypeOk() (*string, bool)`

GetSuppliedBinaryTypeOk returns a tuple with the SuppliedBinaryType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuppliedBinaryType

`func (o *AllAnalysesRecordBody) SetSuppliedBinaryType(v string)`

SetSuppliedBinaryType sets SuppliedBinaryType field to given value.


### GetTags

`func (o *AllAnalysesRecordBody) GetTags() []AnalysisTagBody`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *AllAnalysesRecordBody) GetTagsOk() (*[]AnalysisTagBody, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *AllAnalysesRecordBody) SetTags(v []AnalysisTagBody)`

SetTags sets Tags field to given value.


### SetTagsNil

`func (o *AllAnalysesRecordBody) SetTagsNil(b bool)`

 SetTagsNil sets the value for Tags to be an explicit nil

### UnsetTags
`func (o *AllAnalysesRecordBody) UnsetTags()`

UnsetTags ensures that no value is present for Tags, not even an explicit nil
### GetTeamId

`func (o *AllAnalysesRecordBody) GetTeamId() int64`

GetTeamId returns the TeamId field if non-nil, zero value otherwise.

### GetTeamIdOk

`func (o *AllAnalysesRecordBody) GetTeamIdOk() (*int64, bool)`

GetTeamIdOk returns a tuple with the TeamId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamId

`func (o *AllAnalysesRecordBody) SetTeamId(v int64)`

SetTeamId sets TeamId field to given value.


### SetTeamIdNil

`func (o *AllAnalysesRecordBody) SetTeamIdNil(b bool)`

 SetTeamIdNil sets the value for TeamId to be an explicit nil

### UnsetTeamId
`func (o *AllAnalysesRecordBody) UnsetTeamId()`

UnsetTeamId ensures that no value is present for TeamId, not even an explicit nil
### GetUserId

`func (o *AllAnalysesRecordBody) GetUserId() int64`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *AllAnalysesRecordBody) GetUserIdOk() (*int64, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *AllAnalysesRecordBody) SetUserId(v int64)`

SetUserId sets UserId field to given value.


### GetUsername

`func (o *AllAnalysesRecordBody) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *AllAnalysesRecordBody) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *AllAnalysesRecordBody) SetUsername(v string)`

SetUsername sets Username field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


