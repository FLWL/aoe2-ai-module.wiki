# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [protos/ai_module_api.proto](#protos/ai_module_api.proto)
    - [GetGameDataFilePathReply](#protos.GetGameDataFilePathReply)
    - [GetGameDataFilePathRequest](#protos.GetGameDataFilePathRequest)
    - [GetMatchStatusReply](#protos.GetMatchStatusReply)
    - [GetMatchStatusRequest](#protos.GetMatchStatusRequest)
    - [UnloadReply](#protos.UnloadReply)
    - [UnloadRequest](#protos.UnloadRequest)
  
    - [GetMatchStatusReply.MatchStatus](#protos.GetMatchStatusReply.MatchStatus)
  
    - [AIModuleAPI](#protos.AIModuleAPI)
  
- [Scalar Value Types](#scalar-value-types)



<a name="protos/ai_module_api.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## protos/ai_module_api.proto
RPC calls that are general to the AI Module and do not belong to any subsystem.


<a name="protos.GetGameDataFilePathReply"></a>

### GetGameDataFilePathReply
`GetGameDataFilePathRequest` call reply.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [string](#string) |  |  |






<a name="protos.GetGameDataFilePathRequest"></a>

### GetGameDataFilePathRequest
`GetGameDataFilePathRequest` call parameters.






<a name="protos.GetMatchStatusReply"></a>

### GetMatchStatusReply
`GetMatchStatusReply` call reply.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| matchStatus | [GetMatchStatusReply.MatchStatus](#protos.GetMatchStatusReply.MatchStatus) |  |  |






<a name="protos.GetMatchStatusRequest"></a>

### GetMatchStatusRequest
`GetMatchStatusRequest` call parameters.






<a name="protos.UnloadReply"></a>

### UnloadReply
`Unload` call reply. Currently empty.






<a name="protos.UnloadRequest"></a>

### UnloadRequest
`Unload` call parameters. Currently empty.





 


<a name="protos.GetMatchStatusReply.MatchStatus"></a>

### GetMatchStatusReply.MatchStatus


| Name | Number | Description |
| ---- | ------ | ----------- |
| IN_PROGRESS | 0 |  |
| FINISHED | 1 |  |
| NO_MATCH | 2 |  |
| LOADING | 3 |  |


 

 


<a name="protos.AIModuleAPI"></a>

### AIModuleAPI


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetMatchStatus | [GetMatchStatusRequest](#protos.GetMatchStatusRequest) | [GetMatchStatusReply](#protos.GetMatchStatusReply) | Get the current match status to determine if match has been started or finished. |
| GetGameDataFilePath | [GetGameDataFilePathRequest](#protos.GetGameDataFilePathRequest) | [GetGameDataFilePathReply](#protos.GetGameDataFilePathReply) | Get the path to the game data (.dat) file that is being used by the game. Only available on AoC. |
| Unload | [UnloadRequest](#protos.UnloadRequest) | [UnloadReply](#protos.UnloadReply) | Cancel any pending RPC calls, close the RPC server, remove detours and detach the AI Module from the game process. |

 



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

