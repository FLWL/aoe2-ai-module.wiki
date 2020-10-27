# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [protos/ai_module_api.proto](#protos/ai_module_api.proto)
    - [UnloadReply](#protos.UnloadReply)
    - [UnloadRequest](#protos.UnloadRequest)
  
    - [AIModuleAPI](#protos.AIModuleAPI)
  
- [protos/expert/expert_api.proto](#protos/expert/expert_api.proto)
    - [CommandList](#protos.expert.CommandList)
    - [CommandResultList](#protos.expert.CommandResultList)
    - [ResolveConstRequest](#protos.expert.ResolveConstRequest)
    - [ResolveConstResponse](#protos.expert.ResolveConstResponse)
  
    - [ExpertAPI](#protos.expert.ExpertAPI)
  
- [Scalar Value Types](#scalar-value-types)



<a name="protos/ai_module_api.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## protos/ai_module_api.proto



<a name="protos.UnloadReply"></a>

### UnloadReply







<a name="protos.UnloadRequest"></a>

### UnloadRequest






 

 

 


<a name="protos.AIModuleAPI"></a>

### AIModuleAPI


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| Unload | [UnloadRequest](#protos.UnloadRequest) | [UnloadReply](#protos.UnloadReply) |  |

 



<a name="protos/expert/expert_api.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## protos/expert/expert_api.proto



<a name="protos.expert.CommandList"></a>

### CommandList



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| playerNumber | [int32](#int32) |  |  |
| commands | [google.protobuf.Any](#google.protobuf.Any) | repeated |  |






<a name="protos.expert.CommandResultList"></a>

### CommandResultList



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| playerNumber | [int32](#int32) |  |  |
| results | [google.protobuf.Any](#google.protobuf.Any) | repeated |  |






<a name="protos.expert.ResolveConstRequest"></a>

### ResolveConstRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| constToResolve | [string](#string) |  |  |






<a name="protos.expert.ResolveConstResponse"></a>

### ResolveConstResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| constValue | [int32](#int32) |  |  |





 

 

 


<a name="protos.expert.ExpertAPI"></a>

### ExpertAPI


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| ExecuteCommandList | [CommandList](#protos.expert.CommandList) | [CommandResultList](#protos.expert.CommandResultList) |  |
| ResolveConst | [ResolveConstRequest](#protos.expert.ResolveConstRequest) | [ResolveConstResponse](#protos.expert.ResolveConstResponse) |  |

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

