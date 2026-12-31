## Commands

protoc -I=./proto/placeservice --go_out=proto/gen --go_opt=paths=source_relative --go-grpc_out=proto/gen --go-grpc_opt=paths=source_relative proto/placeservice/placement_service.proto

protoc -I=./proto/object --go_out=proto/gen --go_opt=paths=source_relative --go-grpc_out=proto/gen --go-grpc_opt=paths=source_relative proto/object/object.proto
