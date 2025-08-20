# RGW Authorization Process

## Overview
The RGW (RADOS Gateway) authorization process is responsible for authenticating and authorizing incoming requests. It follows a multi-stage process that verifies credentials, checks permissions, and applies security policies.

## Initialization

### 1. Strategy Registration
- **Location**: `rgw_appmain.cc` -> `cond_init_apis()`
- **Process**:
  - Registers authentication strategies during RGW service startup
  - Initializes the `auth_registry` with available authentication methods
  - Sets up default authentication strategies for different protocols (S3, Swift, etc.)

### 2. Handler Initialization
- **Location**: `rgw_rest.h` -> `RGWREST` class
- **Process**:
  - Creates appropriate request handler based on the API endpoint
  - Initializes authentication context and strategy registry
  - Sets up request processing pipeline

## Authentication Flow

### 1. Request Preprocessing
- **Location**: `rgw_process.cc` -> `process_request()`
- **Process**:
  - Extracts authentication information from request headers
  - Determines the authentication scheme (AWS4, S3, Swift, etc.)
  - Validates request signature and timestamp

### 2. Authentication Strategy Selection
- **Location**: `rgw_auth.h` -> `Engine::authenticate()`
- **Process**:
  - Iterates through registered authentication strategies
  - Selects the first strategy that can handle the request
  - Common strategies include:
    - AWS4 (v4 signature)
    - S3 (v2 signature)
    - Swift (TempURL, Keystone)
    - STS (Security Token Service)

### 3. Credential Verification
- **Location**: Various strategy implementations (e.g., `rgw_auth_s3.cc`)
- **Process**:
  - Validates access key and secret key
  - For IAM users, verifies session tokens
  - For Keystone, validates authentication tokens
  - For LDAP, performs bind operation

## Authorization Process

### 1. Policy Evaluation
- **Location**: `rgw_iam_policy.cc` -> `evaluate()`
- **Process**:
  - Loads IAM policies associated with the user/role
  - Evaluates request against policy conditions
  - Checks resource-based policies if applicable
  - Verifies bucket/object ACLs

### 2. Permission Check
- **Location**: `rgw_process.cc` -> `verify_permission()`
- **Process**:
  - Maps request operation to required permissions
  - Verifies user has necessary permissions
  - Considers bucket policies and SCPs (Service Control Policies)

### 3. Resource Access Verification
- **Location**: `rgw_op.cc` -> `verify_permission()`
- **Process**:
  - Verifies access to specific resources (buckets, objects)
  - Checks bucket policies
  - Validates object ownership and ACLs
  - Enforces S3 bucket/object ACLs

## S3 Request Authentication with Keystone EC2 Credentials

### 1. Request Flow with Keystone EC2 Auth

#### 1.1 Request Initialization
- **Location**: `rgw_process.cc` -> `process_request()`
- **Process**:
  - Receives S3 API request with EC2-style authentication
  - Extracts `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from headers
  - Identifies the request as using EC2-style credentials

#### 1.2 Keystone Authentication
- **Location**: `rgw_auth_keystone.cc` -> `KeystoneEngine::authenticate()`
- **Process**:
  - Validates EC2 credential format
  - Forwards to Keystone service for validation
  - Verifies token and retrieves user information

### 2. Key Components

#### 2.1 EC2 Credential Structure
- **Location**: `rgw_keystone.h` -> `EC2Engine`
- **Components**:
  - `access_key`: EC2-style access key
  - `secret_key`: EC2-style secret key
  - `token`: Optional security token

#### 2.2 Authentication Handler
- **Class**: `EC2Engine` (in `rgw_keystone.h`)
- **Key Methods**:
  - `authenticate()`: Main authentication method
  - `check_*()`: Various validation checks
  - `get_*()`: Credential retrieval methods

### 3. Example Request Flow

#### 3.1 Request Example
```http
GET /my-bucket/object.txt HTTP/1.1
Host: s3.example.com
Authorization: AWS4-HMAC-SHA256 
  Credential=AKIAIOSFODNN7EXAMPLE/20230820/us-east-1/s3/aws4_request,
  SignedHeaders=host;x-amz-date,
  Signature=fe5f80f77d5fa3beca038a248ff027d0445342fe2855ddc963176630326f1024
X-Auth-Token: gAAAAAB...
```

#### 3.2 Processing Steps
1. **Request Parsing**:
   - `rgw_rest_s3.cc` -> `RGWHandler_REST_S3::authorize()`
   - Extracts and validates the Authorization header

2. **Keystone Validation**:
   - `rgw_keystone.cc` -> `KeystoneService::validate_ec2_credential()`
   - Sends request to Keystone's EC2 credentials API
   - Validates the signature and timestamp

3. **Token Verification**:
   - `rgw_keystone.cc` -> `KeystoneService::validate_ec2token()`
   - Verifies the X-Auth-Token with Keystone
   - Retrieves user and project information

4. **Permission Mapping**:
   - `rgw_iam_policy.cc` -> `IAM::Policy::eval()`
   - Maps Keystone roles to S3 policies
   - Evaluates access permissions

### 4. Configuration Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `rgw_keystone_url` | Keystone server URL | `` |
| `rgw_keystone_admin_token` | Admin token for Keystone | `` |
| `rgw_s3_auth_use_keystone` | Enable Keystone auth | `true` |
| `rgw_keystone_accepted_roles` | Roles with S3 access | `member, admin` |
| `rgw_keystone_token_cache_size` | Token cache size | `10000` |

### 5. Error Handling

#### Common Errors
- **401 Unauthorized**:
  - Invalid EC2 credentials
  - Expired token
  - Invalid signature

- **403 Forbidden**:
  - Insufficient permissions
  - Token scope mismatch

### 6. Performance Considerations

#### Caching
- **Location**: `rgw_keystone_token_cache.h`
- **Features**:
  - Caches validated tokens
  - Implements TTL based on token expiration
  - Thread-safe operations

#### Connection Pooling
- **Location**: `rgw_keystone.h`
- **Features**:
  - Reuses HTTP connections to Keystone
  - Implements connection timeouts
  - Handles connection failures gracefully

### 7. Debugging

#### Logging
- **Location**: `rgw_keystone.cc`
- **Key Log Points**:
  - Authentication attempts
  - Token validation results
  - Permission checks

#### Debug Flags
```
debug_rgw = 20  # Enable RGW debug logging
debug_keystone = 20  # Enable Keystone-specific debug logging
```

### 8. Security Considerations

#### Token Security
- Implements token binding
- Validates token scope
- Enforces token expiration

#### Transport Security
- Requires HTTPS for Keystone communication
- Validates server certificates
- Supports client certificate authentication

## Key Components

### 1. Identity Applier
- **Purpose**: Applies identity information to the request
- **Types**:
  - `LocalApplier`: For local RGW users
  - `RemoteApplier`: For federated identities
  - `RoleApplier`: For IAM roles

### 2. Authentication Engine
- **Purpose**: Drives the authentication process
- **Components**:
  - Strategy registry
  - Authentication state machine
  - Result caching

### 3. Permission Evaluator
- **Purpose**: Evaluates IAM policies and permissions
- **Features**:
  - Policy versioning support
  - Condition evaluation
  - Policy variable expansion

## Error Handling

### Common Error Responses
- **401 Unauthorized**: Authentication failed
- **403 Forbidden**: Authentication succeeded but authorization failed
- **400 Bad Request**: Invalid authentication data
- **501 Not Implemented**: Authentication method not supported

## Configuration

### Key Parameters
| Parameter | Description | Default |
|-----------|-------------|---------|
| `rgw_use_token` | Enable token-based authentication | `true` |
| `rgw_keystone_url` | Keystone authentication URL | `` |
| `rgw_ldap_uri` | LDAP server URI | `` |
| `rgw_sts_key` | STS key for secure tokens | Randomly generated |
| `rgw_auth_default_strategy` | Default auth strategy | `aws4` |

## Security Considerations

### Token Management
- Implements token expiration and rotation
- Supports secure token generation
- Validates token signatures

### Rate Limiting
- Implements request rate limiting
- Protects against brute force attacks
- Configurable thresholds

### Logging and Auditing
- Logs authentication attempts
- Tracks permission denials
- Supports audit logging

## Performance Optimizations

### Caching
- Caches authentication results
- Implements TTL for cached entries
- Supports cache invalidation on permission changes

### Connection Pooling
- Reuses authenticated connections
- Implements connection timeouts
- Supports connection keep-alive

This document provides a high-level overview of the RGW authorization process. For more detailed implementation specifics, refer to the source code and official Ceph documentation.
