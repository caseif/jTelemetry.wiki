# jTelemetry Protocol Specification 1.0

## Table Of Contents

- [Payload Content](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#payload-content)
  - [Magic Number](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#magic-number)
  - [Protocol Revision](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#protocol-revision)
  - [Data Entries](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#data-entries)
- [Payload Submission](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#payload-submission)
- [Server Responses](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#server-responses)
  - [Client Error](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#client-error)
  - [Server Error](https://github.com/caseif/jTelemetry/wiki/Protocol-Specification#server-error)

## Payload Content

### Magic number

All protocol payloads are prefixed with the 4-byte magic number `0xB000B1E5`. If a packet does not begin with this value, it will be rejected by the server.

### Protocol Revision

4 bytes immediately following the magic number are reserved for the protocol revision, stored as a signed integer. The current revision is `1`.

### Data Entries

The remainder of the payload is reserved for data entries. The format for each respective entry is specified below.

#### Type Declaration

The first 4 bytes of all data entries are reserved to the respective ordinal of the entry's type.

#### Primitive Types

Primitive types are defined as follows:

| Ordinal | Name | Type |
| ------- | ---- | ---- |
| 0x00 | BOOLEAN | (1-bit integer) |
| 0x01 | BYTE | (1-byte signed integer) |
| 0x02 | SHORT | (2-byte signed integer) |
| 0x03 | INT | (4-byte signed integer) |
| 0x04 | LONG | (8-byte signed integer) |
| 0x05 | FLOAT | ([IEEE single-precision floating-point number](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)) |
| 0x06 | DOUBLE | ([IEEE double-precision floating-point number](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)) |

The ordinal of each type represents the byte associated with it.

##### Content

The remainder of the bytes are reserved for the content of the entry. 1 byte is reserved for types
`BOOLEAN` and `BYTE`, 2 bytes for `SHORT`, 4 bytes for `INT` and `FLOAT`, and 8 bytes for `LONG` and `DOUBLE`.

#### Strings

String data is stored in a specialized format with type ordinal `7`.

##### Length Declaration

The 4 bytes immediately following the type declaration are reserved for the string's length in bytes as a signed
integer.

##### Content

The remainder of the entry's bytes (as defined by the length declaration) are reserved for the string's content encoded
in the [UTF-8](https://en.wikipedia.org/wiki/UTF-8) standard.

#### Arrays

Array data is stored in a specialized format with type ordinal `8`.

##### Length Declaration

The first 4 bytes immediately following the entry's type declaration are reserved for the entry's content length (not
including type or length declarations) in bytes as a signed integer.

The 4 bytes immediately following the first length declaration are reserved for the number of entries contained by the
array as a signed integer. This is technically redundant and may be ignored by server implementations; however this
behavior is not recommended.

##### Content

The remaining bytes of the entry (as defined by the first length declaration) are reserved for the content of the array.
Each array element is stored as a discrete entry, complete with a type declaration. Because of this, the protocol
technically allows for arrays to contain multiple data types, including child arrays (which in turn share this
property). There is no buffer between elements, as each one is self-contained and should be parsed as a root entry would
be.

## Payload Submission

Constructed payloads are to be submitted to the server via a `POST` request. The request should contain no other data in
its body aside from the payload content. The client should define a `Content-Length` attribute in the request header.
The server may reject the request if this is not provided.

## Server Responses

The server implementation may return one of several non-200 response codes in response to a request it cannot fulfill.
If possible, the server should specify the specific issue in the header if it is not self-explanatory from the standard
message (e.g. `405 Method Not Allowed` does not require a custom message, as its standard message is specific and
obvious).

### Client Error

#### `400 Bad Request`

A `400` response status must be returned in response to a malformed payload. This signifies an issue with the client
implementation. Examples include a bad magic number or an invalid entry type ordinal.

#### `405 Method Not Allowed`

A `405` response status must be returned in response to a request method other than `POST`.

#### `411 Length Required`

A `411` response status must be returned in response to a missing `Content-Length` request header *if* the server
implementation is also capable of responding with a `413` status code.

#### `413 Payload Too Large`

A `413` response status may be returned if the size of the payload exceeds an arbitrary size in bytes as defined by
the server. This should be sent in response the value of the `Content-Length` attribute. If possible, the status message
should include the maximum allowed size for reference.

### Server Error

#### `501 Not Implemented`

A `501` response status must be returned if the server implementation is not capable of fulfilling the request based on
the protocol revision defined by the payload. This *should not* be thrown in response to an unrecognized data type,
which instead indicates an error on behalf of the client either in defining the entry or its protocol revision, and
should instead result in a `400 Bad Request` status.