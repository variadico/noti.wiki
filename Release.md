This is the internal process I go through to release a version of Noti. I'm just writing this down for myself.

## Run tests

```
cd variadico/noti
./lint.sh
./cmd/noti/test.sh
go test ./...
```

## Increment version

* CHANGELOG.md
* noti.go

## Merge to master

```
```