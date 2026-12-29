# EvidenceBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddedAt** | **time.Time** |  | 
**AnalysisId** | Pointer to **int64** | The analysis held. Set for an analysis. | [optional] 
**CanExtract** | Pointer to **bool** | Whether the file is an archive that can be extracted into its files. Describes the file only, not the reader&#39;s access. Set whenever the evidence holds a file. | [optional] 
**CanSandboxAnalyse** | Pointer to **bool** | Whether the file&#39;s format can be run in the Windows sandbox. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. | [optional] 
**CanStaticAnalyse** | Pointer to **bool** | Whether the file&#39;s format can be statically analysed. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. | [optional] 
**EvidenceId** | **int64** |  | 
**EvidenceType** | **string** |  | 
**ExtractionStatus** | Pointer to **string** | How the latest extraction of the archive went: EXTRACTING while it runs, EXTRACTED once its files are added, or why it stopped: PASSWORD_REQUIRED (no password opened it), UNSUPPORTED (not an archive that can be read), TOO_LARGE (over 500 files, a file over the evidence size limit, or too large once unpacked), each adding no files, or FAILED, which may have added some. Set once the archive has started extracting. | [optional] 
**Mime** | Pointer to **string** | Media type of the file. Set whenever the evidence holds a file. | [optional] 
**Name** | **string** | The file&#39;s name when the evidence holds a file, analysed or not: the name it was added under, or the one the owner gave it since. Otherwise the name of the analysis&#39;s binary. | 
**ParentEvidenceId** | Pointer to **int64** | The evidence this was derived from, in the same investigation. Set only for derived evidence. | [optional] 
**RelationKind** | Pointer to **string** | How it was derived from its parent. Set whenever parent_evidence_id is. | [optional] 
**Sha256** | Pointer to **string** | SHA-256 of the file. Set whenever the evidence holds a file. | [optional] 
**SizeBytes** | Pointer to **int64** | Size of the file. Set whenever the evidence holds a file. | [optional] 

## Methods

### NewEvidenceBody

`func NewEvidenceBody(addedAt time.Time, evidenceId int64, evidenceType string, name string, ) *EvidenceBody`

NewEvidenceBody instantiates a new EvidenceBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEvidenceBodyWithDefaults

`func NewEvidenceBodyWithDefaults() *EvidenceBody`

NewEvidenceBodyWithDefaults instantiates a new EvidenceBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddedAt

`func (o *EvidenceBody) GetAddedAt() time.Time`

GetAddedAt returns the AddedAt field if non-nil, zero value otherwise.

### GetAddedAtOk

`func (o *EvidenceBody) GetAddedAtOk() (*time.Time, bool)`

GetAddedAtOk returns a tuple with the AddedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddedAt

`func (o *EvidenceBody) SetAddedAt(v time.Time)`

SetAddedAt sets AddedAt field to given value.


### GetAnalysisId

`func (o *EvidenceBody) GetAnalysisId() int64`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *EvidenceBody) GetAnalysisIdOk() (*int64, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *EvidenceBody) SetAnalysisId(v int64)`

SetAnalysisId sets AnalysisId field to given value.

### HasAnalysisId

`func (o *EvidenceBody) HasAnalysisId() bool`

HasAnalysisId returns a boolean if a field has been set.

### GetCanExtract

`func (o *EvidenceBody) GetCanExtract() bool`

GetCanExtract returns the CanExtract field if non-nil, zero value otherwise.

### GetCanExtractOk

`func (o *EvidenceBody) GetCanExtractOk() (*bool, bool)`

GetCanExtractOk returns a tuple with the CanExtract field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanExtract

`func (o *EvidenceBody) SetCanExtract(v bool)`

SetCanExtract sets CanExtract field to given value.

### HasCanExtract

`func (o *EvidenceBody) HasCanExtract() bool`

HasCanExtract returns a boolean if a field has been set.

### GetCanSandboxAnalyse

`func (o *EvidenceBody) GetCanSandboxAnalyse() bool`

GetCanSandboxAnalyse returns the CanSandboxAnalyse field if non-nil, zero value otherwise.

### GetCanSandboxAnalyseOk

`func (o *EvidenceBody) GetCanSandboxAnalyseOk() (*bool, bool)`

GetCanSandboxAnalyseOk returns a tuple with the CanSandboxAnalyse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanSandboxAnalyse

`func (o *EvidenceBody) SetCanSandboxAnalyse(v bool)`

SetCanSandboxAnalyse sets CanSandboxAnalyse field to given value.

### HasCanSandboxAnalyse

`func (o *EvidenceBody) HasCanSandboxAnalyse() bool`

HasCanSandboxAnalyse returns a boolean if a field has been set.

### GetCanStaticAnalyse

`func (o *EvidenceBody) GetCanStaticAnalyse() bool`

GetCanStaticAnalyse returns the CanStaticAnalyse field if non-nil, zero value otherwise.

### GetCanStaticAnalyseOk

`func (o *EvidenceBody) GetCanStaticAnalyseOk() (*bool, bool)`

GetCanStaticAnalyseOk returns a tuple with the CanStaticAnalyse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanStaticAnalyse

`func (o *EvidenceBody) SetCanStaticAnalyse(v bool)`

SetCanStaticAnalyse sets CanStaticAnalyse field to given value.

### HasCanStaticAnalyse

`func (o *EvidenceBody) HasCanStaticAnalyse() bool`

HasCanStaticAnalyse returns a boolean if a field has been set.

### GetEvidenceId

`func (o *EvidenceBody) GetEvidenceId() int64`

GetEvidenceId returns the EvidenceId field if non-nil, zero value otherwise.

### GetEvidenceIdOk

`func (o *EvidenceBody) GetEvidenceIdOk() (*int64, bool)`

GetEvidenceIdOk returns a tuple with the EvidenceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceId

`func (o *EvidenceBody) SetEvidenceId(v int64)`

SetEvidenceId sets EvidenceId field to given value.


### GetEvidenceType

`func (o *EvidenceBody) GetEvidenceType() string`

GetEvidenceType returns the EvidenceType field if non-nil, zero value otherwise.

### GetEvidenceTypeOk

`func (o *EvidenceBody) GetEvidenceTypeOk() (*string, bool)`

GetEvidenceTypeOk returns a tuple with the EvidenceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceType

`func (o *EvidenceBody) SetEvidenceType(v string)`

SetEvidenceType sets EvidenceType field to given value.


### GetExtractionStatus

`func (o *EvidenceBody) GetExtractionStatus() string`

GetExtractionStatus returns the ExtractionStatus field if non-nil, zero value otherwise.

### GetExtractionStatusOk

`func (o *EvidenceBody) GetExtractionStatusOk() (*string, bool)`

GetExtractionStatusOk returns a tuple with the ExtractionStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtractionStatus

`func (o *EvidenceBody) SetExtractionStatus(v string)`

SetExtractionStatus sets ExtractionStatus field to given value.

### HasExtractionStatus

`func (o *EvidenceBody) HasExtractionStatus() bool`

HasExtractionStatus returns a boolean if a field has been set.

### GetMime

`func (o *EvidenceBody) GetMime() string`

GetMime returns the Mime field if non-nil, zero value otherwise.

### GetMimeOk

`func (o *EvidenceBody) GetMimeOk() (*string, bool)`

GetMimeOk returns a tuple with the Mime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMime

`func (o *EvidenceBody) SetMime(v string)`

SetMime sets Mime field to given value.

### HasMime

`func (o *EvidenceBody) HasMime() bool`

HasMime returns a boolean if a field has been set.

### GetName

`func (o *EvidenceBody) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *EvidenceBody) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *EvidenceBody) SetName(v string)`

SetName sets Name field to given value.


### GetParentEvidenceId

`func (o *EvidenceBody) GetParentEvidenceId() int64`

GetParentEvidenceId returns the ParentEvidenceId field if non-nil, zero value otherwise.

### GetParentEvidenceIdOk

`func (o *EvidenceBody) GetParentEvidenceIdOk() (*int64, bool)`

GetParentEvidenceIdOk returns a tuple with the ParentEvidenceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentEvidenceId

`func (o *EvidenceBody) SetParentEvidenceId(v int64)`

SetParentEvidenceId sets ParentEvidenceId field to given value.

### HasParentEvidenceId

`func (o *EvidenceBody) HasParentEvidenceId() bool`

HasParentEvidenceId returns a boolean if a field has been set.

### GetRelationKind

`func (o *EvidenceBody) GetRelationKind() string`

GetRelationKind returns the RelationKind field if non-nil, zero value otherwise.

### GetRelationKindOk

`func (o *EvidenceBody) GetRelationKindOk() (*string, bool)`

GetRelationKindOk returns a tuple with the RelationKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelationKind

`func (o *EvidenceBody) SetRelationKind(v string)`

SetRelationKind sets RelationKind field to given value.

### HasRelationKind

`func (o *EvidenceBody) HasRelationKind() bool`

HasRelationKind returns a boolean if a field has been set.

### GetSha256

`func (o *EvidenceBody) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *EvidenceBody) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *EvidenceBody) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.

### HasSha256

`func (o *EvidenceBody) HasSha256() bool`

HasSha256 returns a boolean if a field has been set.

### GetSizeBytes

`func (o *EvidenceBody) GetSizeBytes() int64`

GetSizeBytes returns the SizeBytes field if non-nil, zero value otherwise.

### GetSizeBytesOk

`func (o *EvidenceBody) GetSizeBytesOk() (*int64, bool)`

GetSizeBytesOk returns a tuple with the SizeBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSizeBytes

`func (o *EvidenceBody) SetSizeBytes(v int64)`

SetSizeBytes sets SizeBytes field to given value.

### HasSizeBytes

`func (o *EvidenceBody) HasSizeBytes() bool`

HasSizeBytes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


