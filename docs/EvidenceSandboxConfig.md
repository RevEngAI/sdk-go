# EvidenceSandboxConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ArchiveEntryPath** | Pointer to **string** | The entry to run when the file is an archive. | [optional] 
**ArchivePassword** | Pointer to **string** |  | [optional] 
**CommandLineArgs** | Pointer to **string** |  | [optional] 
**StartMethod** | Pointer to **string** |  | [optional] 
**Timeout** | Pointer to **int64** |  | [optional] [default to 120]

## Methods

### NewEvidenceSandboxConfig

`func NewEvidenceSandboxConfig() *EvidenceSandboxConfig`

NewEvidenceSandboxConfig instantiates a new EvidenceSandboxConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEvidenceSandboxConfigWithDefaults

`func NewEvidenceSandboxConfigWithDefaults() *EvidenceSandboxConfig`

NewEvidenceSandboxConfigWithDefaults instantiates a new EvidenceSandboxConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArchiveEntryPath

`func (o *EvidenceSandboxConfig) GetArchiveEntryPath() string`

GetArchiveEntryPath returns the ArchiveEntryPath field if non-nil, zero value otherwise.

### GetArchiveEntryPathOk

`func (o *EvidenceSandboxConfig) GetArchiveEntryPathOk() (*string, bool)`

GetArchiveEntryPathOk returns a tuple with the ArchiveEntryPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchiveEntryPath

`func (o *EvidenceSandboxConfig) SetArchiveEntryPath(v string)`

SetArchiveEntryPath sets ArchiveEntryPath field to given value.

### HasArchiveEntryPath

`func (o *EvidenceSandboxConfig) HasArchiveEntryPath() bool`

HasArchiveEntryPath returns a boolean if a field has been set.

### GetArchivePassword

`func (o *EvidenceSandboxConfig) GetArchivePassword() string`

GetArchivePassword returns the ArchivePassword field if non-nil, zero value otherwise.

### GetArchivePasswordOk

`func (o *EvidenceSandboxConfig) GetArchivePasswordOk() (*string, bool)`

GetArchivePasswordOk returns a tuple with the ArchivePassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchivePassword

`func (o *EvidenceSandboxConfig) SetArchivePassword(v string)`

SetArchivePassword sets ArchivePassword field to given value.

### HasArchivePassword

`func (o *EvidenceSandboxConfig) HasArchivePassword() bool`

HasArchivePassword returns a boolean if a field has been set.

### GetCommandLineArgs

`func (o *EvidenceSandboxConfig) GetCommandLineArgs() string`

GetCommandLineArgs returns the CommandLineArgs field if non-nil, zero value otherwise.

### GetCommandLineArgsOk

`func (o *EvidenceSandboxConfig) GetCommandLineArgsOk() (*string, bool)`

GetCommandLineArgsOk returns a tuple with the CommandLineArgs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommandLineArgs

`func (o *EvidenceSandboxConfig) SetCommandLineArgs(v string)`

SetCommandLineArgs sets CommandLineArgs field to given value.

### HasCommandLineArgs

`func (o *EvidenceSandboxConfig) HasCommandLineArgs() bool`

HasCommandLineArgs returns a boolean if a field has been set.

### GetStartMethod

`func (o *EvidenceSandboxConfig) GetStartMethod() string`

GetStartMethod returns the StartMethod field if non-nil, zero value otherwise.

### GetStartMethodOk

`func (o *EvidenceSandboxConfig) GetStartMethodOk() (*string, bool)`

GetStartMethodOk returns a tuple with the StartMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartMethod

`func (o *EvidenceSandboxConfig) SetStartMethod(v string)`

SetStartMethod sets StartMethod field to given value.

### HasStartMethod

`func (o *EvidenceSandboxConfig) HasStartMethod() bool`

HasStartMethod returns a boolean if a field has been set.

### GetTimeout

`func (o *EvidenceSandboxConfig) GetTimeout() int64`

GetTimeout returns the Timeout field if non-nil, zero value otherwise.

### GetTimeoutOk

`func (o *EvidenceSandboxConfig) GetTimeoutOk() (*int64, bool)`

GetTimeoutOk returns a tuple with the Timeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeout

`func (o *EvidenceSandboxConfig) SetTimeout(v int64)`

SetTimeout sets Timeout field to given value.

### HasTimeout

`func (o *EvidenceSandboxConfig) HasTimeout() bool`

HasTimeout returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


