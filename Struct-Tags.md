# Using protoc-go-inject-tag

Installation:

```bash
$ go get -u -v github.com/favadi/protoc-go-inject-tag
```

Proto with the inject tag comment:

```proto
message User {
  string id = 1;
  string email = 2;
  string name = 3;
  string picture = 4;
  string nickname = 5;
  string sub = 6;
  // @inject_tag: bson:"is_anonymous"
  bool is_anonymous = 7;
}
```

Terminal command to generate tags:

```bash
$ find . -name "*.pb.go" -exec protoc-go-inject-tag -input "{}" \;
```

# Using gogoproto tags

```proto
message GetPhotosRequest {
  string query = 1;
  int64 page = 2;
  int64 per_page = 3 [(gogoproto.moretags) = "bson:\"per_page\""];
}
```
