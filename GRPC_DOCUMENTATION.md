# gRPC and gRPC Gateway Documentation

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Proto Definitions](#proto-definitions)
- [Generated Code](#generated-code)
- [Server Implementation](#server-implementation)
- [gRPC Gateway Configuration](#grpc-gateway-configuration)
- [Interceptors and Middleware](#interceptors-and-middleware)
- [Main Application Setup](#main-application-setup)
- [API Endpoints](#api-endpoints)
- [Build and Run](#build-and-run)

---

## Overview

This project implements a banking service using **gRPC** for efficient service-to-service communication and **gRPC Gateway** to expose the same APIs as RESTful HTTP/JSON endpoints. This dual approach provides:

- **gRPC Server**: High-performance, strongly-typed API using Protocol Buffers (port 9090)
- **HTTP Gateway**: RESTful JSON API proxying to gRPC server (port 8080)
- **Swagger Documentation**: Auto-generated OpenAPI documentation

### Technology Stack
- **Protocol Buffers**: API definition and data serialization
- **gRPC-Go**: gRPC implementation for Go
- **grpc-gateway/v2**: Reverse proxy for HTTP→gRPC translation
- **protoc-gen-openapiv2**: Swagger documentation generation

---

## Architecture

### System Architecture

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ├─────── HTTP/JSON (port 8080) ──────┐
       │                                     │
       └─────── gRPC (port 9090) ────────┐  │
                                          │  │
                               ┌──────────▼──▼────────┐
                               │                      │
                               │  ┌────────────────┐  │
                               │  │ gRPC Gateway   │  │
                               │  │   (HTTP Mux)   │  │
                               │  └────────┬───────┘  │
                               │           │          │
                               │  ┌────────▼───────┐  │
                               │  │  gRPC Server   │  │
                               │  │ (SimpleBank)   │  │
                               │  └────────┬───────┘  │
                               │           │          │
                               └───────────┼──────────┘
                                           │
                                  ┌────────▼────────┐
                                  │   PostgreSQL    │
                                  │    Database     │
                                  └─────────────────┘
```

### Component Overview

1. **Proto Definitions** (`proto/`): Define service contracts
2. **Generated Code** (`pb/`): Auto-generated gRPC and Gateway code
3. **Server Implementation** (`gapi/`): Business logic handlers
4. **HTTP Gateway**: Translates HTTP/JSON to gRPC calls
5. **Interceptors**: Logging, authentication, metadata extraction

---

## Proto Definitions

### Service Definition

**File**: `proto/service_simple_bank.proto`

```protobuf
syntax = "proto3";

package pb;

import "google/api/annotations.proto";
import "rpc_create_user.proto";
import "rpc_update_user.proto";
import "rpc_login_user.proto";
import "rpc_verify_email.proto";
import "protoc-gen-openapiv2/options/annotations.proto";

option go_package = "github.com/Monthlyaway/simplebank/pb";

option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_swagger) = {
    info: {
        title: "Simple Bank API";
        version: "1.2";
        contact: {
            name: "Tech School";
            url: "https://github.com/Monthlyaway";
            email: "Monthlyaway.guru@gmail.com";
        };
    };
};

service SimpleBank {
    rpc CreateUser (CreateUserRequest) returns (CreateUserResponse) {
        option (google.api.http) = {
            post: "/v1/create_user"
            body: "*"
        };
        option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
            description: "Use this API to create a new user";
            summary: "Create new user";
        };
    }

    rpc UpdateUser (UpdateUserRequest) returns (UpdateUserResponse) {
        option (google.api.http) = {
            patch: "/v1/update_user"
            body: "*"
        };
        option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
            description: "Use this API to update user";
            summary: "Update user";
        };
    }

    rpc LoginUser (LoginUserRequest) returns (LoginUserResponse) {
        option (google.api.http) = {
            post: "/v1/login_user"
            body: "*"
        };
        option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
            description: "Use this API to login user and get access token & refresh token";
            summary: "Login user";
        };
    }

    rpc VerifyEmail (VerifyEmailRequest) returns (VerifyEmailResponse) {
        option (google.api.http) = {
            get: "/v1/verify_email"
        };
        option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
            description: "Use this API to verify user's email address";
            summary: "Verify email";
        };
    }
}
```

### Message Definitions

#### User Message
**File**: `proto/user.proto`

```protobuf
syntax = "proto3";

package pb;

import "google/protobuf/timestamp.proto";

option go_package = "github.com/Monthlyaway/simplebank/pb";

message User {
    string username = 1;
    string full_name = 2;
    string email = 3;
    google.protobuf.Timestamp password_changed_at = 4;
    google.protobuf.Timestamp created_at = 5;
}
```

#### Create User Messages
**File**: `proto/rpc_create_user.proto`

```protobuf
syntax = "proto3";

package pb;

import "user.proto";

option go_package = "github.com/Monthlyaway/simplebank/pb";

message CreateUserRequest {
    string username = 1;
    string full_name = 2;
    string email = 3;
    string password = 4;
}

message CreateUserResponse {
    User user = 1;
}
```

#### Update User Messages
**File**: `proto/rpc_update_user.proto`

```protobuf
syntax = "proto3";

package pb;

import "user.proto";

option go_package = "github.com/Monthlyaway/simplebank/pb";

message UpdateUserRequest {
    string username = 1;
    optional string full_name = 2;
    optional string email = 3;
    optional string password = 4;
}

message UpdateUserResponse {
    User user = 1;
}
```

#### Login User Messages
**File**: `proto/rpc_login_user.proto`

```protobuf
syntax = "proto3";

package pb;

import "user.proto";
import "google/protobuf/timestamp.proto";

option go_package = "github.com/Monthlyaway/simplebank/pb";

message LoginUserRequest {
    string username = 1;
    string password = 2;
}

message LoginUserResponse {
    User user = 1;
    string session_id = 2;
    string access_token = 3;
    string refresh_token = 4;
    google.protobuf.Timestamp access_token_expires_at = 5;
    google.protobuf.Timestamp refresh_token_expires_at = 6;
}
```

#### Verify Email Messages
**File**: `proto/rpc_verify_email.proto`

```protobuf
syntax = "proto3";

package pb;

option go_package = "github.com/Monthlyaway/simplebank/pb";

message VerifyEmailRequest {
    int64 email_id = 1;
    string secret_code = 2;
}

message VerifyEmailResponse {
    bool is_verified = 1;
}
```

---

## Generated Code

The Protocol Buffer compiler (`protoc`) generates the following files:

### 1. gRPC Server/Client Code

**File**: `pb/service_simple_bank_grpc.pb.go`

This file contains:

#### Server Interface
```go
// SimpleBankServer is the server API for SimpleBank service.
type SimpleBankServer interface {
    CreateUser(context.Context, *CreateUserRequest) (*CreateUserResponse, error)
    UpdateUser(context.Context, *UpdateUserRequest) (*UpdateUserResponse, error)
    LoginUser(context.Context, *LoginUserRequest) (*LoginUserResponse, error)
    VerifyEmail(context.Context, *VerifyEmailRequest) (*VerifyEmailResponse, error)
    mustEmbedUnimplementedSimpleBankServer()
}
```

#### Client Interface
```go
// SimpleBankClient is the client API for SimpleBank service.
type SimpleBankClient interface {
    CreateUser(ctx context.Context, in *CreateUserRequest, opts ...grpc.CallOption) (*CreateUserResponse, error)
    UpdateUser(ctx context.Context, in *UpdateUserRequest, opts ...grpc.CallOption) (*UpdateUserResponse, error)
    LoginUser(ctx context.Context, in *LoginUserRequest, opts ...grpc.CallOption) (*LoginUserResponse, error)
    VerifyEmail(ctx context.Context, in *VerifyEmailRequest, opts ...grpc.CallOption) (*VerifyEmailResponse, error)
}
```

#### Service Registration
```go
func RegisterSimpleBankServer(s grpc.ServiceRegistrar, srv SimpleBankServer) {
    s.RegisterService(&SimpleBank_ServiceDesc, srv)
}
```

#### Service Descriptor
```go
var SimpleBank_ServiceDesc = grpc.ServiceDesc{
    ServiceName: "pb.SimpleBank",
    HandlerType: (*SimpleBankServer)(nil),
    Methods: []grpc.MethodDesc{
        {
            MethodName: "CreateUser",
            Handler:    _SimpleBank_CreateUser_Handler,
        },
        {
            MethodName: "UpdateUser",
            Handler:    _SimpleBank_UpdateUser_Handler,
        },
        {
            MethodName: "LoginUser",
            Handler:    _SimpleBank_LoginUser_Handler,
        },
        {
            MethodName: "VerifyEmail",
            Handler:    _SimpleBank_VerifyEmail_Handler,
        },
    },
    Streams:  []grpc.StreamDesc{},
    Metadata: "service_simple_bank.proto",
}
```

### 2. gRPC Gateway Code

**File**: `pb/service_simple_bank.pb.gw.go`

This file contains the HTTP→gRPC translation layer:

#### Gateway Registration Functions
```go
// RegisterSimpleBankHandlerServer registers the http handlers for service SimpleBank to "mux".
// UnaryRPC: call SimpleBankServer directly.
func RegisterSimpleBankHandlerServer(ctx context.Context, mux *runtime.ServeMux, server SimpleBankServer) error {

    mux.Handle("POST", pattern_SimpleBank_CreateUser_0, func(w http.ResponseWriter, req *http.Request, pathParams map[string]string) {
        ctx, cancel := context.WithCancel(req.Context())
        defer cancel()
        // ... request handling
        resp, md, err := local_request_SimpleBank_CreateUser_0(ctx, inboundMarshaler, server, req, pathParams)
        // ... response handling
    })

    mux.Handle("PATCH", pattern_SimpleBank_UpdateUser_0, ...)
    mux.Handle("POST", pattern_SimpleBank_LoginUser_0, ...)
    mux.Handle("GET", pattern_SimpleBank_VerifyEmail_0, ...)

    return nil
}
```

#### URL Patterns
```go
var (
    pattern_SimpleBank_CreateUser_0 = runtime.MustPattern(runtime.NewPattern(1, []int{2, 0, 2, 1}, []string{"v1", "create_user"}, ""))
    pattern_SimpleBank_UpdateUser_0 = runtime.MustPattern(runtime.NewPattern(1, []int{2, 0, 2, 1}, []string{"v1", "update_user"}, ""))
    pattern_SimpleBank_LoginUser_0 = runtime.MustPattern(runtime.NewPattern(1, []int{2, 0, 2, 1}, []string{"v1", "login_user"}, ""))
    pattern_SimpleBank_VerifyEmail_0 = runtime.MustPattern(runtime.NewPattern(1, []int{2, 0, 2, 1}, []string{"v1", "verify_email"}, ""))
)
```

#### Request Translation
```go
// Example: CreateUser request translation
func request_SimpleBank_CreateUser_0(ctx context.Context, marshaler runtime.Marshaler, client SimpleBankClient, req *http.Request, pathParams map[string]string) (proto.Message, runtime.ServerMetadata, error) {
    var protoReq CreateUserRequest
    var metadata runtime.ServerMetadata

    newReader, berr := utilities.IOReaderFactory(req.Body)
    if berr != nil {
        return nil, metadata, status.Errorf(codes.InvalidArgument, "%v", berr)
    }
    if err := marshaler.NewDecoder(newReader()).Decode(&protoReq); err != nil && err != io.EOF {
        return nil, metadata, status.Errorf(codes.InvalidArgument, "%v", err)
    }

    msg, err := client.CreateUser(ctx, &protoReq, grpc.Header(&metadata.HeaderMD), grpc.Trailer(&metadata.TrailerMD))
    return msg, metadata, err
}
```

---

## Server Implementation

### Server Structure

**File**: `gapi/server.go`

```go
package gapi

import (
    "fmt"

    db "github.com/Monthlyaway/simplebank/db/sqlc"
    "github.com/Monthlyaway/simplebank/pb"
    "github.com/Monthlyaway/simplebank/token"
    "github.com/Monthlyaway/simplebank/util"
    "github.com/Monthlyaway/simplebank/worker"
)

// Server serves gRPC requests for our banking service.
type Server struct {
    pb.UnimplementedSimpleBankServer
    config          util.Config
    store           db.Store
    tokenMaker      token.Maker
    taskDistributor worker.TaskDistributor
}

// NewServer creates a new gRPC server.
func NewServer(config util.Config, store db.Store, taskDistributor worker.TaskDistributor) (*Server, error) {
    tokenMaker, err := token.NewPasetoMaker(config.TokenSymmetricKey)
    if err != nil {
        return nil, fmt.Errorf("cannot create token maker: %w", err)
    }

    server := &Server{
        config:          config,
        store:           store,
        tokenMaker:      tokenMaker,
        taskDistributor: taskDistributor,
    }

    return server, nil
}
```

### RPC Handlers

#### CreateUser RPC
**File**: `gapi/rpc_create_user.go`

```go
func (server *Server) CreateUser(ctx context.Context, req *pb.CreateUserRequest) (*pb.CreateUserResponse, error) {
    violations := validateCreateUserRequest(req)
    if violations != nil {
        return nil, invalidArgumentError(violations)
    }

    hashedPassword, err := util.HashPassword(req.GetPassword())
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to hash password: %s", err)
    }

    arg := db.CreateUserTxParams{
        CreateUserParams: db.CreateUserParams{
            Username:       req.GetUsername(),
            HashedPassword: hashedPassword,
            FullName:       req.GetFullName(),
            Email:          req.GetEmail(),
        },
        AfterCreate: func(user db.User) error {
            taskPayload := &worker.PayloadSendVerifyEmail{
                Username: user.Username,
            }
            opts := []asynq.Option{
                asynq.MaxRetry(10),
                asynq.ProcessIn(10 * time.Second),
                asynq.Queue(worker.QueueCritical),
            }

            return server.taskDistributor.DistributeTaskSendVerifyEmail(ctx, taskPayload, opts...)
        },
    }

    txResult, err := server.store.CreateUserTx(ctx, arg)
    if err != nil {
        if db.ErrorCode(err) == db.UniqueViolation {
            return nil, status.Error(codes.AlreadyExists, err.Error())
        }
        return nil, status.Errorf(codes.Internal, "failed to create user: %s", err)
    }

    rsp := &pb.CreateUserResponse{
        User: convertUser(txResult.User),
    }
    return rsp, nil
}

func validateCreateUserRequest(req *pb.CreateUserRequest) (violations []*errdetails.BadRequest_FieldViolation) {
    if err := val.ValidateUsername(req.GetUsername()); err != nil {
        violations = append(violations, fieldViolation("username", err))
    }

    if err := val.ValidatePassword(req.GetPassword()); err != nil {
        violations = append(violations, fieldViolation("password", err))
    }

    if err := val.ValidateFullName(req.GetFullName()); err != nil {
        violations = append(violations, fieldViolation("full_name", err))
    }

    if err := val.ValidateEmail(req.GetEmail()); err != nil {
        violations = append(violations, fieldViolation("email", err))
    }

    return violations
}
```

#### LoginUser RPC
**File**: `gapi/rpc_login_user.go`

```go
func (server *Server) LoginUser(ctx context.Context, req *pb.LoginUserRequest) (*pb.LoginUserResponse, error) {
    violations := validateLoginUserRequest(req)
    if violations != nil {
        return nil, invalidArgumentError(violations)
    }

    user, err := server.store.GetUser(ctx, req.GetUsername())
    if err != nil {
        if errors.Is(err, db.ErrRecordNotFound) {
            return nil, status.Errorf(codes.NotFound, "user not found")
        }
        return nil, status.Errorf(codes.Internal, "failed to find user")
    }

    err = util.CheckPassword(req.Password, user.HashedPassword)
    if err != nil {
        return nil, status.Errorf(codes.NotFound, "incorrect password")
    }

    accessToken, accessPayload, err := server.tokenMaker.CreateToken(
        user.Username,
        user.Role,
        server.config.AccessTokenDuration,
        token.TokenTypeAccessToken,
    )
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to create access token")
    }

    refreshToken, refreshPayload, err := server.tokenMaker.CreateToken(
        user.Username,
        user.Role,
        server.config.RefreshTokenDuration,
        token.TokenTypeRefreshToken,
    )
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to create refresh token")
    }

    mtdt := server.extractMetadata(ctx)
    session, err := server.store.CreateSession(ctx, db.CreateSessionParams{
        ID:           refreshPayload.ID,
        Username:     user.Username,
        RefreshToken: refreshToken,
        UserAgent:    mtdt.UserAgent,
        ClientIp:     mtdt.ClientIP,
        IsBlocked:    false,
        ExpiresAt:    refreshPayload.ExpiredAt,
    })
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to create session")
    }

    rsp := &pb.LoginUserResponse{
        User:                  convertUser(user),
        SessionId:             session.ID.String(),
        AccessToken:           accessToken,
        RefreshToken:          refreshToken,
        AccessTokenExpiresAt:  timestamppb.New(accessPayload.ExpiredAt),
        RefreshTokenExpiresAt: timestamppb.New(refreshPayload.ExpiredAt),
    }
    return rsp, nil
}
```

#### UpdateUser RPC
**File**: `gapi/rpc_update_user.go`

```go
func (server *Server) UpdateUser(ctx context.Context, req *pb.UpdateUserRequest) (*pb.UpdateUserResponse, error) {
    authPayload, err := server.authorizeUser(ctx, []string{util.BankerRole, util.DepositorRole})
    if err != nil {
        return nil, unauthenticatedError(err)
    }

    violations := validateUpdateUserRequest(req)
    if violations != nil {
        return nil, invalidArgumentError(violations)
    }

    if authPayload.Role != util.BankerRole && authPayload.Username != req.GetUsername() {
        return nil, status.Errorf(codes.PermissionDenied, "cannot update other user's info")
    }

    arg := db.UpdateUserParams{
        Username: req.GetUsername(),
        FullName: pgtype.Text{
            String: req.GetFullName(),
            Valid:  req.FullName != nil,
        },
        Email: pgtype.Text{
            String: req.GetEmail(),
            Valid:  req.Email != nil,
        },
    }

    if req.Password != nil {
        hashedPassword, err := util.HashPassword(req.GetPassword())
        if err != nil {
            return nil, status.Errorf(codes.Internal, "failed to hash password: %s", err)
        }

        arg.HashedPassword = pgtype.Text{
            String: hashedPassword,
            Valid:  true,
        }

        arg.PasswordChangedAt = pgtype.Timestamptz{
            Time:  time.Now(),
            Valid: true,
        }
    }

    user, err := server.store.UpdateUser(ctx, arg)
    if err != nil {
        if errors.Is(err, db.ErrRecordNotFound) {
            return nil, status.Errorf(codes.NotFound, "user not found")
        }
        return nil, status.Errorf(codes.Internal, "failed to update user: %s", err)
    }

    rsp := &pb.UpdateUserResponse{
        User: convertUser(user),
    }
    return rsp, nil
}
```

#### VerifyEmail RPC
**File**: `gapi/rpc_verify_email.go`

```go
func (server *Server) VerifyEmail(ctx context.Context, req *pb.VerifyEmailRequest) (*pb.VerifyEmailResponse, error) {
    violations := validateVerifyEmailRequest(req)
    if violations != nil {
        return nil, invalidArgumentError(violations)
    }

    txResult, err := server.store.VerifyEmailTx(ctx, db.VerifyEmailTxParams{
        EmailId:    req.GetEmailId(),
        SecretCode: req.GetSecretCode(),
    })
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to verify email")
    }

    rsp := &pb.VerifyEmailResponse{
        IsVerified: txResult.User.IsEmailVerified,
    }
    return rsp, nil
}
```

### Helper Functions

#### Data Converter
**File**: `gapi/converter.go`

```go
func convertUser(user db.User) *pb.User {
    return &pb.User{
        Username:          user.Username,
        FullName:          user.FullName,
        Email:             user.Email,
        PasswordChangedAt: timestamppb.New(user.PasswordChangedAt),
        CreatedAt:         timestamppb.New(user.CreatedAt),
    }
}
```

#### Error Handlers
**File**: `gapi/error.go`

```go
func fieldViolation(field string, err error) *errdetails.BadRequest_FieldViolation {
    return &errdetails.BadRequest_FieldViolation{
        Field:       field,
        Description: err.Error(),
    }
}

func invalidArgumentError(violations []*errdetails.BadRequest_FieldViolation) error {
    badRequest := &errdetails.BadRequest{FieldViolations: violations}
    statusInvalid := status.New(codes.InvalidArgument, "invalid parameters")

    statusDetails, err := statusInvalid.WithDetails(badRequest)
    if err != nil {
        return statusInvalid.Err()
    }

    return statusDetails.Err()
}

func unauthenticatedError(err error) error {
    return status.Errorf(codes.Unauthenticated, "unauthorized: %s", err)
}
```

---

## gRPC Gateway Configuration

### Gateway Setup in Main

**File**: `main.go` (runGatewayServer function)

```go
func runGatewayServer(
    ctx context.Context,
    waitGroup *errgroup.Group,
    config util.Config,
    store db.Store,
    taskDistributor worker.TaskDistributor,
) {
    server, err := gapi.NewServer(config, store, taskDistributor)
    if err != nil {
        log.Fatal().Err(err).Msg("cannot create server")
    }

    // Configure JSON marshaling options
    jsonOption := runtime.WithMarshalerOption(runtime.MIMEWildcard, &runtime.JSONPb{
        MarshalOptions: protojson.MarshalOptions{
            UseProtoNames: true,  // Use proto field names in JSON
        },
        UnmarshalOptions: protojson.UnmarshalOptions{
            DiscardUnknown: true,  // Ignore unknown fields in requests
        },
    })

    // Create gRPC Gateway mux
    grpcMux := runtime.NewServeMux(jsonOption)

    // Register the gRPC service handlers
    err = pb.RegisterSimpleBankHandlerServer(ctx, grpcMux, server)
    if err != nil {
        log.Fatal().Err(err).Msg("cannot register handler server")
    }

    // Create HTTP mux and mount gRPC Gateway
    mux := http.NewServeMux()
    mux.Handle("/", grpcMux)

    // Serve Swagger documentation
    statikFS, err := fs.New()
    if err != nil {
        log.Fatal().Err(err).Msg("cannot create statik fs")
    }

    swaggerHandler := http.StripPrefix("/swagger/", http.FileServer(statikFS))
    mux.Handle("/swagger/", swaggerHandler)

    // Configure CORS
    c := cors.New(cors.Options{
        AllowedOrigins: config.AllowedOrigins,
        AllowedMethods: []string{
            http.MethodHead,
            http.MethodOptions,
            http.MethodGet,
            http.MethodPost,
            http.MethodPut,
            http.MethodPatch,
            http.MethodDelete,
        },
        AllowedHeaders: []string{
            "Content-Type",
            "Authorization",
        },
        AllowCredentials: true,
    })

    // Wrap with HTTP logger and CORS middleware
    handler := c.Handler(gapi.HttpLogger(mux))

    // Create HTTP server
    httpServer := &http.Server{
        Handler: handler,
        Addr:    config.HTTPServerAddress,
    }

    // Start server in goroutine
    waitGroup.Go(func() error {
        log.Info().Msgf("start HTTP gateway server at %s", httpServer.Addr)
        err = httpServer.ListenAndServe()
        if err != nil {
            if errors.Is(err, http.ErrServerClosed) {
                return nil
            }
            log.Error().Err(err).Msg("HTTP gateway server failed to serve")
            return err
        }
        return nil
    })

    // Graceful shutdown
    waitGroup.Go(func() error {
        <-ctx.Done()
        log.Info().Msg("graceful shutdown HTTP gateway server")

        err := httpServer.Shutdown(context.Background())
        if err != nil {
            log.Error().Err(err).Msg("failed to shutdown HTTP gateway server")
            return err
        }

        log.Info().Msg("HTTP gateway server is stopped")
        return nil
    })
}
```

### Key Gateway Features

1. **JSON Marshaling Configuration**:
   - `UseProtoNames: true` - Uses snake_case field names from proto definitions
   - `DiscardUnknown: true` - Ignores unknown JSON fields in requests

2. **URL Routing**:
   - `/v1/create_user` → POST → CreateUser RPC
   - `/v1/update_user` → PATCH → UpdateUser RPC
   - `/v1/login_user` → POST → LoginUser RPC
   - `/v1/verify_email` → GET → VerifyEmail RPC

3. **Additional Routes**:
   - `/swagger/` - Swagger UI documentation

4. **CORS Support**: Configured for cross-origin requests

---

## Interceptors and Middleware

### 1. gRPC Logger Interceptor

**File**: `gapi/logger.go`

```go
func GrpcLogger(
    ctx context.Context,
    req interface{},
    info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler,
) (resp interface{}, err error) {
    startTime := time.Now()
    result, err := handler(ctx, req)
    duration := time.Since(startTime)

    statusCode := codes.Unknown
    if st, ok := status.FromError(err); ok {
        statusCode = st.Code()
    }

    logger := log.Info()
    if err != nil {
        logger = log.Error().Err(err)
    }

    logger.Str("protocol", "grpc").
        Str("method", info.FullMethod).
        Int("status_code", int(statusCode)).
        Str("status_text", statusCode.String()).
        Dur("duration", duration).
        Msg("received a gRPC request")

    return result, err
}
```

### 2. HTTP Logger Middleware

**File**: `gapi/logger.go`

```go
type ResponseRecorder struct {
    http.ResponseWriter
    StatusCode int
    Body       []byte
}

func (rec *ResponseRecorder) WriteHeader(statusCode int) {
    rec.StatusCode = statusCode
    rec.ResponseWriter.WriteHeader(statusCode)
}

func (rec *ResponseRecorder) Write(body []byte) (int, error) {
    rec.Body = body
    return rec.ResponseWriter.Write(body)
}

func HttpLogger(handler http.Handler) http.Handler {
    return http.HandlerFunc(func(res http.ResponseWriter, req *http.Request) {
        startTime := time.Now()
        rec := &ResponseRecorder{
            ResponseWriter: res,
            StatusCode:     http.StatusOK,
        }
        handler.ServeHTTP(rec, req)
        duration := time.Since(startTime)

        logger := log.Info()
        if rec.StatusCode != http.StatusOK {
            logger = log.Error().Bytes("body", rec.Body)
        }

        logger.Str("protocol", "http").
            Str("method", req.Method).
            Str("path", req.RequestURI).
            Int("status_code", rec.StatusCode).
            Str("status_text", http.StatusText(rec.StatusCode)).
            Dur("duration", duration).
            Msg("received a HTTP request")
    })
}
```

### 3. Authorization

**File**: `gapi/authorization.go`

```go
const (
    authorizationHeader = "authorization"
    authorizationBearer = "bearer"
)

func (server *Server) authorizeUser(ctx context.Context, accessibleRoles []string) (*token.Payload, error) {
    md, ok := metadata.FromIncomingContext(ctx)
    if !ok {
        return nil, fmt.Errorf("missing metadata")
    }

    values := md.Get(authorizationHeader)
    if len(values) == 0 {
        return nil, fmt.Errorf("missing authorization header")
    }

    authHeader := values[0]
    fields := strings.Fields(authHeader)
    if len(fields) < 2 {
        return nil, fmt.Errorf("invalid authorization header format")
    }

    authType := strings.ToLower(fields[0])
    if authType != authorizationBearer {
        return nil, fmt.Errorf("unsupported authorization type: %s", authType)
    }

    accessToken := fields[1]
    payload, err := server.tokenMaker.VerifyToken(accessToken, token.TokenTypeAccessToken)
    if err != nil {
        return nil, fmt.Errorf("invalid access token: %s", err)
    }

    if !hasPermission(payload.Role, accessibleRoles) {
        return nil, fmt.Errorf("permission denied")
    }

    return payload, nil
}

func hasPermission(userRole string, accessibleRoles []string) bool {
    for _, role := range accessibleRoles {
        if userRole == role {
            return true
        }
    }
    return false
}
```

### 4. Metadata Extraction

**File**: `gapi/metadata.go`

```go
const (
    grpcGatewayUserAgentHeader = "grpcgateway-user-agent"
    userAgentHeader            = "user-agent"
    xForwardedForHeader        = "x-forwarded-for"
)

type Metadata struct {
    UserAgent string
    ClientIP  string
}

func (server *Server) extractMetadata(ctx context.Context) *Metadata {
    mtdt := &Metadata{}

    if md, ok := metadata.FromIncomingContext(ctx); ok {
        if userAgents := md.Get(grpcGatewayUserAgentHeader); len(userAgents) > 0 {
            mtdt.UserAgent = userAgents[0]
        }

        if userAgents := md.Get(userAgentHeader); len(userAgents) > 0 {
            mtdt.UserAgent = userAgents[0]
        }

        if clientIPs := md.Get(xForwardedForHeader); len(clientIPs) > 0 {
            mtdt.ClientIP = clientIPs[0]
        }
    }

    if p, ok := peer.FromContext(ctx); ok {
        mtdt.ClientIP = p.Addr.String()
    }

    return mtdt
}
```

---

## Main Application Setup

### Application Entry Point

**File**: `main.go`

```go
func main() {
    config, err := util.LoadConfig(".")
    if err != nil {
        log.Fatal().Err(err).Msg("cannot load config")
    }

    if config.Environment == "development" {
        log.Logger = log.Output(zerolog.ConsoleWriter{Out: os.Stderr})
    }

    ctx, stop := signal.NotifyContext(context.Background(), interruptSignals...)
    defer stop()

    connPool, err := pgxpool.New(ctx, config.DBSource)
    if err != nil {
        log.Fatal().Err(err).Msg("cannot connect to db")
    }

    runDBMigration(config.MigrationURL, config.DBSource)

    store := db.NewStore(connPool)

    redisOpt := asynq.RedisClientOpt{
        Addr: config.RedisAddress,
    }

    taskDistributor := worker.NewRedisTaskDistributor(redisOpt)

    waitGroup, ctx := errgroup.WithContext(ctx)

    runTaskProcessor(ctx, waitGroup, config, redisOpt, store)
    runGatewayServer(ctx, waitGroup, config, store, taskDistributor)
    runGrpcServer(ctx, waitGroup, config, store, taskDistributor)

    err = waitGroup.Wait()
    if err != nil {
        log.Fatal().Err(err).Msg("error from wait group")
    }
}
```

### gRPC Server Setup

```go
func runGrpcServer(
    ctx context.Context,
    waitGroup *errgroup.Group,
    config util.Config,
    store db.Store,
    taskDistributor worker.TaskDistributor,
) {
    server, err := gapi.NewServer(config, store, taskDistributor)
    if err != nil {
        log.Fatal().Err(err).Msg("cannot create server")
    }

    // Add gRPC logger interceptor
    gprcLogger := grpc.UnaryInterceptor(gapi.GrpcLogger)
    grpcServer := grpc.NewServer(gprcLogger)

    // Register service
    pb.RegisterSimpleBankServer(grpcServer, server)

    // Enable reflection for tools like Evans
    reflection.Register(grpcServer)

    listener, err := net.Listen("tcp", config.GRPCServerAddress)
    if err != nil {
        log.Fatal().Err(err).Msg("cannot create listener")
    }

    // Start server
    waitGroup.Go(func() error {
        log.Info().Msgf("start gRPC server at %s", listener.Addr().String())

        err = grpcServer.Serve(listener)
        if err != nil {
            if errors.Is(err, grpc.ErrServerStopped) {
                return nil
            }
            log.Error().Err(err).Msg("gRPC server failed to serve")
            return err
        }

        return nil
    })

    // Graceful shutdown
    waitGroup.Go(func() error {
        <-ctx.Done()
        log.Info().Msg("graceful shutdown gRPC server")

        grpcServer.GracefulStop()
        log.Info().Msg("gRPC server is stopped")

        return nil
    })
}
```

### Configuration

**File**: `app.env`

```env
ENVIRONMENT=development
ALLOWED_ORIGINS=http://localhost:3000,https://simplebank.com
DB_SOURCE=postgresql://root:secret@localhost:5432/simple_bank?sslmode=disable
MIGRATION_URL=file://db/migration
HTTP_SERVER_ADDRESS=0.0.0.0:8080
GRPC_SERVER_ADDRESS=0.0.0.0:9090
TOKEN_SYMMETRIC_KEY=12345678901234567890123456789012
ACCESS_TOKEN_DURATION=1m
REFRESH_TOKEN_DURATION=24h
REDIS_ADDRESS=0.0.0.0:6379
EMAIL_SENDER_NAME=Simple Bank
EMAIL_SENDER_ADDRESS=simplebanktest@gmail.com
EMAIL_SENDER_PASSWORD=jekfcygyenvzekke
```

---

## API Endpoints

### gRPC Endpoints (port 9090)

| RPC Method | Request | Response | Description |
|------------|---------|----------|-------------|
| `CreateUser` | `CreateUserRequest` | `CreateUserResponse` | Create a new user account |
| `UpdateUser` | `UpdateUserRequest` | `UpdateUserResponse` | Update user information |
| `LoginUser` | `LoginUserRequest` | `LoginUserResponse` | Authenticate and get tokens |
| `VerifyEmail` | `VerifyEmailRequest` | `VerifyEmailResponse` | Verify user email address |

### HTTP Gateway Endpoints (port 8080)

| Method | Path | Description | Request Body |
|--------|------|-------------|--------------|
| POST | `/v1/create_user` | Create new user | `{"username": "...", "full_name": "...", "email": "...", "password": "..."}` |
| PATCH | `/v1/update_user` | Update user | `{"username": "...", "full_name": "...", "email": "...", "password": "..."}` |
| POST | `/v1/login_user` | Login user | `{"username": "...", "password": "..."}` |
| GET | `/v1/verify_email?email_id=...&secret_code=...` | Verify email | Query parameters |

### Additional HTTP Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/swagger/` | Swagger UI documentation |

### Example Requests

#### Create User (HTTP)
```bash
curl -X POST http://localhost:8080/v1/create_user \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "full_name": "John Doe",
    "email": "john@example.com",
    "password": "secret123"
  }'
```

#### Login User (HTTP)
```bash
curl -X POST http://localhost:8080/v1/login_user \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "password": "secret123"
  }'
```

#### Update User (HTTP with Auth)
```bash
curl -X PATCH http://localhost:8080/v1/update_user \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{
    "username": "johndoe",
    "full_name": "John Smith"
  }'
```

#### Create User (gRPC with Evans)
```bash
evans --host localhost --port 9090 -r repl

# In Evans REPL
call CreateUser
username (TYPE_STRING) => johndoe
full_name (TYPE_STRING) => John Doe
email (TYPE_STRING) => john@example.com
password (TYPE_STRING) => secret123
```

---

## Build and Run

### Prerequisites

```bash
# Install Protocol Buffer compiler
# Install Go plugins
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-grpc-gateway@latest
go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-openapiv2@latest
go install github.com/rakyll/statik@latest
```

### Makefile Commands

**File**: `Makefile`

```makefile
# Generate code from proto files
proto:
	rm -f pb/*.go
	rm -f doc/swagger/*.swagger.json
	protoc --proto_path=proto --go_out=pb --go_opt=paths=source_relative \
	--go-grpc_out=pb --go-grpc_opt=paths=source_relative \
	--grpc-gateway_out=pb --grpc-gateway_opt=paths=source_relative \
	--openapiv2_out=doc/swagger --openapiv2_opt=allow_merge=true,merge_file_name=simple_bank \
	proto/*.proto
	statik -src=./doc/swagger -dest=./doc

# Run the server
server:
	go run main.go

# Test gRPC with Evans
evans:
	evans --host localhost --port 9090 -r repl
```

### Build Process

1. **Generate Code from Proto Files**:
   ```bash
   make proto
   ```
   This generates:
   - `pb/*.pb.go` - Protocol Buffer messages
   - `pb/*_grpc.pb.go` - gRPC server/client code
   - `pb/*.pb.gw.go` - gRPC Gateway reverse proxy
   - `doc/swagger/*.swagger.json` - OpenAPI/Swagger spec
   - `doc/statik/` - Embedded Swagger UI files

2. **Run Database Migrations**:
   ```bash
   make migrateup
   ```

3. **Start Redis** (for background tasks):
   ```bash
   make redis
   ```

4. **Run the Server**:
   ```bash
   make server
   ```

### Server Startup Sequence

1. Load configuration from `app.env`
2. Connect to PostgreSQL database
3. Run database migrations
4. Initialize Redis task distributor
5. Start task processor (background jobs)
6. Start HTTP Gateway server (port 8080)
7. Start gRPC server (port 9090)
8. Wait for interrupt signal for graceful shutdown

### Testing

#### Test with Evans (gRPC CLI)
```bash
make evans
```

#### Test with cURL (HTTP Gateway)
```bash
# Create user
curl -X POST http://localhost:8080/v1/create_user \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","full_name":"Alice Smith","email":"alice@example.com","password":"password123"}'

# Login
curl -X POST http://localhost:8080/v1/login_user \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"password123"}'
```

#### Access Swagger Documentation
```
http://localhost:8080/swagger/
```

---

## Summary

This project demonstrates a complete gRPC implementation with HTTP Gateway:

### Key Components

1. **Proto Definitions**: Define service contract and messages
2. **Code Generation**: Auto-generate gRPC and Gateway code
3. **Server Implementation**: Business logic in `gapi/` package
4. **Gateway Layer**: HTTP→gRPC translation
5. **Middleware**: Logging, authentication, metadata extraction
6. **Dual Protocol Support**: Same service accessible via gRPC and HTTP/JSON

### Advantages

- **Type Safety**: Protocol Buffers ensure strong typing
- **Performance**: gRPC for internal services (binary, HTTP/2)
- **Compatibility**: HTTP/JSON for web clients and external integrations
- **Documentation**: Auto-generated Swagger/OpenAPI specs
- **Maintainability**: Single source of truth (proto files) for API contract
- **Tooling**: Rich ecosystem (Evans, grpcurl, Swagger UI)

### Request Flow

```
HTTP Client → Gateway (port 8080) → gRPC Server → Database
gRPC Client → gRPC Server (port 9090) → Database
```

Both paths use the same server implementation, ensuring consistent behavior across protocols.
