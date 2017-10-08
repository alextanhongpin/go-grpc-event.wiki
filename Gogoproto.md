Use `gogoproto` as it provides more features than the default golang `proto`. It is faster too.


## Installation

```bash
$ go get github.com/gogo/protobuf/protoc-gen-gofast
```

## Changes

In your terminal command to generate the stub, just change the `--go_out` to `--gofast_out`:

Old command:
```makefile
stub:
	find . -name "*.proto" -exec \
	protoc -I/usr/local/include -I. \
	-I${GOPATH}/src \
	-I${GOPATH}/src/github.com/grpc-ecosystem/grpc-gateway/third_party/googleapis \
	--go_out=plugins=grpc:. \
	--proto_path=. "{}" \;
```

New command:
```makefile
stub:
	find . -name "*.proto" -exec \
	protoc -I/usr/local/include -I. \
	-I${GOPATH}/src \
	-I${GOPATH}/src/github.com/grpc-ecosystem/grpc-gateway/third_party/googleapis \
	--gofast_out=plugins=grpc:. \
	--proto_path=. "{}" \;
```

## Features

The example below shows some of the additional features `gogoproto` provides over the default `proto`. 

- `gogoproto.jsontag` allows you to modify the struct json tag name
- `gogoproto.moretags` allows you to add additional tags
- `gogoproto.nullable` allows you to set a field to nullable (pointer), or mandatory (without pointer)
- `gogoproto.customtype` allows you to set a custom field type
- `gogoproto.customname` allows you to change the field name of the struct, e.g. from (Id to ID). Note it does not work well with `grpc-gateway` code generation. The gateway will still generate a struct with the field `Id` instead of the expected `ID`.
- `gogoproto.stdtime` allows you to use `time.Time` or `time.Duration` when generating the struct. Note that this has some issues with `grpc-gateway` too.

```proto
message Photo {
  // [(gogoproto.customname) = "ID"]
  string id = 1 [(gogoproto.jsontag) = "-"];
  // This will also not work with grpc-gateway
  // google.protobuf.Timestamp created_at = 2 [(gogoproto.moretags) = "bson:\"created_at\"", (gogoproto.stdtime) = true, (gogoproto.nullable) = false];
  string created_at = 2 [(gogoproto.moretags) = "bson:\"created_at\""];
  string updated_at = 3 [(gogoproto.moretags) = "bson:\"updated_at\""];
  string name = 4;
  string src = 5;
  string caption = 6;
  bool is_published = 7 [(gogoproto.moretags) = "bson:\"is_published\""];
  bool is_anonymous = 8 [(gogoproto.moretags) = "bson:\"is_anonymous\""];
  grpc.user.User user = 10;

  string mgoid = 100 [(gogoproto.nullable) = false, (gogoproto.customtype) = "gopkg.in/mgo.v2/bson.ObjectId", (gogoproto.moretags) = "bson:\"_id,omitempty\"", (gogoproto.jsontag) = "-"];
}
```


## Limitation

Not all `gogoproto` features works as expected with `grpc-gateway`. E.g. `gogoproto.stdtime`, `gogoproto.customname` (changing from Id to ID).

