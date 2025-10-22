# API Test Documentation - Slot Game Backend

## Overview
This document provides detailed guidance for testers to validate inputs and expect error codes for the Slot Game Backend API.

## Base URL
```
http://localhost:3000/api
```

## Authentication
Most endpoints require JWT token in the header:
```
Authorization: Bearer <jwt_token>
```

## Response Format
All responses follow the standard format:
```json
{
  "success": boolean,
  "statusCode": number,
  "message": string,
  "data": any,
  "error": {
    "code": string,
    "details": any,
    "timestamp": string
  },
  "meta": {
    "timestamp": string,
    "requestId": string,
    "version": string,
    "pagination": {
      "page": number,
      "limit": number,
      "total": number,
      "totalPages": number
    }
  }
}
```

## Error Codes Reference
- `BAD_REQUEST` - Invalid request data
- `UNAUTHORIZED` - Authentication required
- `FORBIDDEN` - Access denied
- `NOT_FOUND` - Resource not found
- `CONFLICT` - Resource conflict (e.g., duplicate email)
- `VALIDATION_ERROR` - Input validation failed
- `INTERNAL_SERVER_ERROR` - Server error
- `TOO_MANY_REQUESTS` - Rate limit exceeded
- `SERVICE_UNAVAILABLE` - Service temporarily unavailable

---

## 1. Authentication Module (`/auth`)

### 1.1 Register User
**Endpoint:** `POST /auth/register`  
**Authentication:** Not required (Public)

#### Valid Input
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "johndoe",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!",
  "acceptTerms": true
}
```

#### Validation Rules
- `name`: Required, string, 2-50 characters
- `email`: Required, valid email format
- `username`: Required, string, 3-20 characters, only letters/numbers/underscores
- `password`: Required, string, 8-100 characters
- `confirmPassword`: Required, string, must match password
- `acceptTerms`: Optional, boolean

#### Test Cases

**✅ Valid Registration**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "johndoe",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!",
  "acceptTerms": true
}
```
**Expected:** `201 Created`

**❌ Invalid Email Format**
```json
{
  "name": "John Doe",
  "email": "invalid-email",
  "username": "johndoe",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Password Too Short**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "johndoe",
  "password": "123",
  "confirmPassword": "123"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Password Too Long**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "johndoe",
  "password": "ThisIsAVeryLongPasswordThatExceedsTheMaximumAllowedLengthOfOneHundredCharactersAndShouldTriggerValidationError",
  "confirmPassword": "ThisIsAVeryLongPasswordThatExceedsTheMaximumAllowedLengthOfOneHundredCharactersAndShouldTriggerValidationError"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Name Too Short**
```json
{
  "name": "J",
  "email": "john.doe@example.com",
  "username": "johndoe",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Name Too Long**
```json
{
  "name": "ThisIsAVeryLongNameThatExceedsTheMaximumAllowedLengthOfFiftyCharactersAndShouldTriggerValidationError",
  "email": "john.doe@example.com",
  "username": "johndoe",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Username Too Short**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "jo",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Username Too Long**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "thisusernameistoolong",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Username Invalid Characters**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "john@doe",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Password Mismatch**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "username": "johndoe",
  "password": "SecurePass123!",
  "confirmPassword": "DifferentPass456!"
}
```
**Expected:** `400 Bad Request`, Error Code: `BAD_REQUEST`

**❌ Duplicate Email**
```json
{
  "name": "Jane Doe",
  "email": "john.doe@example.com",
  "username": "janedoe",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}
```
**Expected:** `409 Conflict`, Error Code: `CONFLICT`

### 1.2 Login User
**Endpoint:** `POST /auth/login`  
**Authentication:** Not required (Public)

#### Valid Input
```json
{
  "emailOrUsername": "john.doe@example.com",
  "password": "SecurePass123!",
  "rememberMe": false,
  "twoFactorCode": "123456"
}
```

#### Validation Rules
- `emailOrUsername`: Required, string
- `password`: Required, string, minimum 8 characters
- `rememberMe`: Optional, boolean
- `twoFactorCode`: Optional, string

#### Test Cases

**✅ Valid Login with Email**
```json
{
  "emailOrUsername": "john.doe@example.com",
  "password": "SecurePass123!"
}
```
**Expected:** `200 OK`

**✅ Valid Login with Username**
```json
{
  "emailOrUsername": "johndoe",
  "password": "SecurePass123!"
}
```
**Expected:** `200 OK`

**❌ Invalid Credentials**
```json
{
  "emailOrUsername": "john.doe@example.com",
  "password": "WrongPassword123!"
}
```
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

**❌ Password Too Short**
```json
{
  "emailOrUsername": "john.doe@example.com",
  "password": "123"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Empty Email/Username**
```json
{
  "emailOrUsername": "",
  "password": "SecurePass123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Empty Password**
```json
{
  "emailOrUsername": "john.doe@example.com",
  "password": ""
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Missing Required Fields**
```json
{
  "emailOrUsername": "john.doe@example.com"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

### 1.3 Logout User
**Endpoint:** `POST /auth/logout`  
**Authentication:** Required

#### Test Cases

**✅ Valid Logout**
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Missing Token**
**Headers:** None
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

**❌ Invalid Token**
**Headers:** `Authorization: Bearer invalid_token`
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

### 1.4 Refresh Token
**Endpoint:** `POST /auth/refresh`  
**Authentication:** Not required (Public)

#### Valid Input
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Test Cases

**✅ Valid Refresh Token**
```json
{
  "refreshToken": "valid_refresh_token"
}
```
**Expected:** `200 OK`

**❌ Invalid Refresh Token**
```json
{
  "refreshToken": "invalid_token"
}
```
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

### 1.5 Change Password
**Endpoint:** `POST /auth/change-password`  
**Authentication:** Required

#### Valid Input
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```

#### Validation Rules
- `currentPassword`: Required, string
- `newPassword`: Required, string, 8-100 characters
- `confirmNewPassword`: Required, string, must match newPassword

#### Test Cases

**✅ Valid Password Change**
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Wrong Current Password**
```json
{
  "currentPassword": "WrongPassword123!",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

**❌ Password Mismatch**
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "DifferentPassword789!"
}
```
**Expected:** `400 Bad Request`, Error Code: `BAD_REQUEST`

**❌ New Password Too Short**
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "123",
  "confirmNewPassword": "123"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ New Password Too Long**
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "ThisIsAVeryLongPasswordThatExceedsTheMaximumAllowedLengthOfOneHundredCharactersAndShouldTriggerValidationError",
  "confirmNewPassword": "ThisIsAVeryLongPasswordThatExceedsTheMaximumAllowedLengthOfOneHundredCharactersAndShouldTriggerValidationError"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Empty Current Password**
```json
{
  "currentPassword": "",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Empty New Password**
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "",
  "confirmNewPassword": "NewPassword456!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Missing Required Fields**
```json
{
  "currentPassword": "OldPassword123!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

### 1.6 Forgot Password
**Endpoint:** `POST /auth/forgot-password`  
**Authentication:** Not required (Public)

#### Valid Input
```json
{
  "email": "john.doe@example.com"
}
```

#### Test Cases

**✅ Valid Email**
```json
{
  "email": "john.doe@example.com"
}
```
**Expected:** `200 OK`

**❌ Invalid Email Format**
```json
{
  "email": "invalid-email"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

### 1.7 Reset Password
**Endpoint:** `POST /auth/reset-password`  
**Authentication:** Not required (Public)

#### Valid Input
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```

#### Test Cases

**✅ Valid Reset**
```json
{
  "token": "valid_reset_token",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```
**Expected:** `200 OK`

**❌ Invalid Token**
```json
{
  "token": "invalid_token",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```
**Expected:** `400 Bad Request`, Error Code: `BAD_REQUEST`

**❌ New Password Too Short**
```json
{
  "token": "valid_reset_token",
  "newPassword": "123",
  "confirmNewPassword": "123"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ New Password Too Long**
```json
{
  "token": "valid_reset_token",
  "newPassword": "ThisIsAVeryLongPasswordThatExceedsTheMaximumAllowedLengthOfOneHundredCharactersAndShouldTriggerValidationError",
  "confirmNewPassword": "ThisIsAVeryLongPasswordThatExceedsTheMaximumAllowedLengthOfOneHundredCharactersAndShouldTriggerValidationError"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Password Mismatch**
```json
{
  "token": "valid_reset_token",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "DifferentPassword789!"
}
```
**Expected:** `400 Bad Request`, Error Code: `BAD_REQUEST`

**❌ Empty Token**
```json
{
  "token": "",
  "newPassword": "NewPassword456!",
  "confirmNewPassword": "NewPassword456!"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Missing Required Fields**
```json
{
  "token": "valid_reset_token"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

---

## 2. Game Module (`/game`)

### 2.1 Execute Spin
**Endpoint:** `POST /game/spin`  
**Authentication:** Required

#### Valid Input
```json
{
  "betAmount": 10.50
}
```

#### Validation Rules
- `betAmount`: Required, number, positive, minimum 0.01

#### Test Cases

**✅ Valid Spin**
```json
{
  "betAmount": 10.50
}
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Negative Bet Amount**
```json
{
  "betAmount": -10.50
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Zero Bet Amount**
```json
{
  "betAmount": 0
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Bet Amount Too Small**
```json
{
  "betAmount": 0.005
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Bet Amount Too Large**
```json
{
  "betAmount": 999999999.99
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Bet Amount Type**
```json
{
  "betAmount": "invalid"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Missing Bet Amount**
```json
{}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Empty Bet Amount**
```json
{
  "betAmount": null
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Insufficient Balance**
```json
{
  "betAmount": 999999.99
}
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `400 Bad Request`, Error Code: `BAD_REQUEST`

**❌ Missing Authentication**
```json
{
  "betAmount": 10.50
}
```
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

### 2.2 Get Spin History
**Endpoint:** `GET /game/history`  
**Authentication:** Required

#### Query Parameters
- `startDate`: Optional, ISO date string
- `endDate`: Optional, ISO date string
- `page`: Optional, number, minimum 1, default 1
- `limit`: Optional, number, minimum 1, default 20

#### Test Cases

**✅ Valid History Request**
```
GET /game/history?page=1&limit=10
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**✅ With Date Filter**
```
GET /game/history?startDate=2023-01-01T00:00:00.000Z&endDate=2023-12-31T23:59:59.999Z
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Invalid Date Format**
```
GET /game/history?startDate=invalid-date
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Page Number**
```
GET /game/history?page=0
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Limit**
```
GET /game/history?limit=0
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Page Too Large**
```
GET /game/history?page=999999
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Limit Too Large**
```
GET /game/history?limit=1000
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Page Type**
```
GET /game/history?page=abc
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Limit Type**
```
GET /game/history?limit=xyz
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

### 2.3 Get Spin by ID
**Endpoint:** `GET /game/history/:id`  
**Authentication:** Required

#### Test Cases

**✅ Valid Spin ID**
```
GET /game/history/123e4567-e89b-12d3-a456-426614174000
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Invalid UUID Format**
```
GET /game/history/invalid-uuid
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Non-existent Spin ID**
```
GET /game/history/123e4567-e89b-12d3-a456-426614174999
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `404 Not Found`, Error Code: `NOT_FOUND`

### 2.4 Get Latest Spins
**Endpoint:** `GET /game/latest`  
**Authentication:** Required

#### Query Parameters
- `limit`: Optional, number, default 10

#### Test Cases

**✅ Valid Latest Spins**
```
GET /game/latest?limit=5
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Invalid Limit**
```
GET /game/latest?limit=abc
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Limit Too Large**
```
GET /game/latest?limit=1000
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Negative Limit**
```
GET /game/latest?limit=-5
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Zero Limit**
```
GET /game/latest?limit=0
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

---

## 3. Wallet Module (`/wallet`)

### 3.1 Get Balance
**Endpoint:** `GET /wallet/balance`  
**Authentication:** Required

#### Test Cases

**✅ Valid Balance Request**
```
GET /wallet/balance
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Missing Authentication**
```
GET /wallet/balance
```
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

### 3.2 Get Transaction History
**Endpoint:** `GET /wallet/transactions`  
**Authentication:** Required

#### Query Parameters
- `transactionType`: Optional, enum (CREDIT, DEBIT, BET, WIN, BONUS)
- `startDate`: Optional, ISO date string
- `endDate`: Optional, ISO date string
- `page`: Optional, number, minimum 1, default 1
- `limit`: Optional, number, minimum 1, default 20

#### Test Cases

**✅ Valid Transaction History**
```
GET /wallet/transactions?page=1&limit=10
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**✅ With Transaction Type Filter**
```
GET /wallet/transactions?transactionType=CREDIT
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Invalid Transaction Type**
```
GET /wallet/transactions?transactionType=INVALID_TYPE
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Date Format**
```
GET /wallet/transactions?startDate=invalid-date
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Page Number**
```
GET /wallet/transactions?page=0
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Limit**
```
GET /wallet/transactions?limit=0
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Page Too Large**
```
GET /wallet/transactions?page=999999
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Limit Too Large**
```
GET /wallet/transactions?limit=1000
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Page Type**
```
GET /wallet/transactions?page=abc
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

**❌ Invalid Limit Type**
```
GET /wallet/transactions?limit=xyz
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

---

## 4. Jackpot Module (`/jackpot`)

### 4.1 Get Current Jackpot
**Endpoint:** `GET /jackpot`  
**Authentication:** Not required (Public)

#### Test Cases

**✅ Valid Jackpot Request**
```
GET /jackpot
```
**Expected:** `200 OK`

### 4.2 Get Jackpot Statistics
**Endpoint:** `GET /jackpot/stats`  
**Authentication:** Required

#### Test Cases

**✅ Valid Stats Request**
```
GET /jackpot/stats
```
**Headers:** `Authorization: Bearer <valid_token>`
**Expected:** `200 OK`

**❌ Missing Authentication**
```
GET /jackpot/stats
```
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

### 4.3 Upsert Jackpot
**Endpoint:** `POST /jackpot/upsert`  
**Authentication:** Not required (Public)

#### Valid Input
```json
{
  "name": "Mega Jackpot",
  "seedAmount": 10000,
  "contributionRate": 0.05,
  "winProbability": 0.001
}
```

#### Test Cases

**✅ Valid Jackpot Upsert**
```json
{
  "name": "Mega Jackpot",
  "seedAmount": 10000,
  "contributionRate": 0.05,
  "winProbability": 0.001
}
```
**Expected:** `200 OK`

---

## 5. Common Test Scenarios

### 5.1 Authentication Flow Testing
1. **Register** → Get tokens
2. **Login** → Verify tokens
3. **Use protected endpoints** → Verify access
4. **Refresh token** → Get new tokens
5. **Logout** → Verify token invalidation

### 5.2 Game Flow Testing
1. **Check balance** → Verify initial balance
2. **Execute spin** → Verify bet deduction
3. **Check balance** → Verify updated balance
4. **View history** → Verify spin recorded
5. **View latest spins** → Verify recent activity

### 5.3 Error Handling Testing
1. **Invalid input formats** → Verify validation errors
2. **Missing required fields** → Verify validation errors
3. **Invalid authentication** → Verify unauthorized errors
4. **Non-existent resources** → Verify not found errors
5. **Business logic violations** → Verify appropriate error codes

### 5.4 Edge Cases Testing
1. **Boundary values** (min/max limits)
2. **Special characters** in inputs
3. **Very large numbers** in requests
4. **Empty strings** vs null values
5. **Concurrent requests** for same user

---

## 6. Test Data Setup

### 6.1 Valid Test Users
```json
{
  "name": "Test User",
  "email": "test@example.com",
  "username": "testuser",
  "password": "TestPass123!",
  "confirmPassword": "TestPass123!"
}
```

### 6.2 Test Scenarios Data
- **Minimum bet amount:** 0.01
- **Maximum bet amount:** 1000.00
- **Valid date range:** 2023-01-01 to 2023-12-31
- **Valid pagination:** page=1, limit=20
- **Valid transaction types:** CREDIT, DEBIT, BET, WIN, BONUS

---

## 7. Performance Testing Considerations

### 7.1 Load Testing
- **Concurrent users:** Test with 10, 50, 100+ users
- **Request rate:** Test spin frequency limits
- **Database queries:** Monitor query performance
- **Memory usage:** Check for memory leaks

### 7.2 Stress Testing
- **Large bet amounts:** Test system limits
- **Rapid spin requests:** Test rate limiting
- **Large history queries:** Test pagination performance
- **Concurrent transactions:** Test wallet consistency

---

## 8. Security Testing

### 8.1 Authentication Security
- **Token expiration:** Verify token expiry handling
- **Token refresh:** Verify refresh token security
- **Password strength:** Verify password requirements
- **Account lockout:** Test failed login attempts

### 8.2 Input Security
- **SQL injection:** Test input sanitization
- **XSS prevention:** Test script injection
- **CSRF protection:** Test cross-site requests
- **Input validation:** Test malformed data handling

---

## 9. Monitoring and Logging

### 9.1 Success Metrics
- **Response times:** < 200ms for most endpoints
- **Success rates:** > 99% for valid requests
- **Error rates:** < 1% for system errors
- **Availability:** > 99.9% uptime

### 9.2 Error Monitoring
- **Error frequency:** Track error patterns
- **Error types:** Monitor error code distribution
- **User impact:** Track affected user counts
- **Recovery time:** Monitor error resolution

---

## 10. Test Automation Guidelines

### 10.1 Automated Test Categories
1. **Unit tests:** Individual function testing
2. **Integration tests:** API endpoint testing
3. **E2E tests:** Complete user flow testing
4. **Performance tests:** Load and stress testing
5. **Security tests:** Vulnerability testing

### 10.2 Test Data Management
- **Test databases:** Separate test environment
- **Data cleanup:** Reset data between tests
- **Test users:** Dedicated test accounts
- **Mock services:** External service mocking

---

## 11. Comprehensive Validation Summary

### 11.1 Input Length Validation Rules

| Field | Min Length | Max Length | Pattern | Required |
|-------|------------|------------|---------|----------|
| `name` | 2 | 50 | Any characters | Yes |
| `email` | - | - | Valid email format | Yes |
| `username` | 3 | 20 | Letters, numbers, underscores only | Yes |
| `password` | 8 | 100 | Any characters | Yes |
| `emailOrUsername` | - | - | Email or username format | Yes |
| `betAmount` | 0.01 | - | Positive number | Yes |
| `page` | 1 | - | Positive integer | No |
| `limit` | 1 | - | Positive integer | No |

### 11.2 Data Type Validation Rules

| Field | Type | Validation |
|-------|------|------------|
| `betAmount` | number | Must be positive, minimum 0.01 |
| `page` | number | Must be positive integer, minimum 1 |
| `limit` | number | Must be positive integer, minimum 1 |
| `startDate` | string | Must be valid ISO date string |
| `endDate` | string | Must be valid ISO date string |
| `transactionType` | enum | Must be one of: CREDIT, DEBIT, BET, WIN, BONUS |
| `id` | string | Must be valid UUID format |

### 11.3 Common Validation Error Scenarios

#### Empty/Null Values
- **Empty string**: `""` → `VALIDATION_ERROR`
- **Null value**: `null` → `VALIDATION_ERROR`
- **Undefined**: Missing field → `VALIDATION_ERROR`

#### Boundary Value Testing
- **Minimum values**: Test exact minimum (e.g., password length = 8)
- **Maximum values**: Test exact maximum (e.g., username length = 20)
- **Just below minimum**: Test minimum - 1 (e.g., password length = 7)
- **Just above maximum**: Test maximum + 1 (e.g., username length = 21)

#### Format Validation
- **Email format**: Must contain @ and valid domain
- **UUID format**: Must match UUID pattern
- **Date format**: Must be valid ISO 8601 format
- **Username format**: Only alphanumeric and underscore characters

#### Business Logic Validation
- **Password confirmation**: Must match original password
- **Bet amount**: Must not exceed user balance
- **Pagination**: Page and limit must be reasonable values
- **Date ranges**: End date must be after start date

### 11.4 Special Character Testing

#### Username Special Characters
```json
{
  "username": "user@domain.com"  // Contains @
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

```json
{
  "username": "user name"  // Contains space
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

```json
{
  "username": "user-name"  // Contains hyphen
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

#### Password Special Characters
```json
{
  "password": "Password123!"  // Valid special characters
}
```
**Expected:** `200 OK` or `201 Created`

```json
{
  "password": "Password123"  // No special characters (still valid)
}
```
**Expected:** `200 OK` or `201 Created`

### 11.5 Edge Case Testing

#### Very Large Numbers
```json
{
  "betAmount": 999999999999.99  // Very large bet amount
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

#### Very Small Numbers
```json
{
  "betAmount": 0.001  // Below minimum bet
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

#### Unicode Characters
```json
{
  "name": "用户名测试"  // Unicode characters
}
```
**Expected:** `200 OK` or `201 Created` (if supported)

#### SQL Injection Attempts
```json
{
  "email": "test@example.com'; DROP TABLE users; --"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

#### XSS Attempts
```json
{
  "name": "<script>alert('xss')</script>"
}
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

### 11.6 Performance Testing Scenarios

#### Large Pagination Requests
```
GET /game/history?page=1&limit=1000
```
**Expected:** `400 Bad Request`, Error Code: `VALIDATION_ERROR`

#### Rapid Sequential Requests
- Send multiple spin requests within 1 second
- Test rate limiting behavior
- Verify system stability

#### Concurrent User Testing
- Multiple users spinning simultaneously
- Test database consistency
- Verify balance accuracy

### 11.7 Security Testing Scenarios

#### Token Manipulation
```json
{
  "Authorization": "Bearer invalid_token_format"
}
```
**Expected:** `401 Unauthorized`, Error Code: `UNAUTHORIZED`

#### Token Expiration
- Use expired token
- Verify proper error handling
- Test refresh token flow

#### Cross-User Access
- Try to access another user's data
- Verify proper authorization checks
- Test data isolation

### 11.8 Integration Testing Scenarios

#### Database Connection Issues
- Test behavior when database is unavailable
- Verify error handling and recovery
- Test connection pooling

#### External Service Dependencies
- Test email service failures
- Verify graceful degradation
- Test retry mechanisms

### 11.9 Test Data Management

#### Test User Accounts
```json
{
  "testUser1": {
    "name": "Test User 1",
    "email": "test1@example.com",
    "username": "testuser1",
    "password": "TestPass123!"
  },
  "testUser2": {
    "name": "Test User 2", 
    "email": "test2@example.com",
    "username": "testuser2",
    "password": "TestPass123!"
  }
}
```

#### Test Transaction Data
- **Initial balance**: 1000.00
- **Test bet amounts**: 0.01, 1.00, 10.00, 100.00
- **Test win amounts**: Various payout scenarios
- **Test transaction types**: All supported types

### 11.10 Automated Test Checklist

#### Pre-Test Setup
- [ ] Clear test database
- [ ] Create test user accounts
- [ ] Set up test data
- [ ] Verify API endpoints are accessible

#### Test Execution
- [ ] Run validation tests
- [ ] Run authentication tests
- [ ] Run business logic tests
- [ ] Run edge case tests
- [ ] Run performance tests
- [ ] Run security tests

#### Post-Test Cleanup
- [ ] Clean up test data
- [ ] Reset database state
- [ ] Generate test reports
- [ ] Document any issues found

### 11.11 Error Response Validation

#### Standard Error Format
```json
{
  "success": false,
  "statusCode": 400,
  "message": "Validation failed",
  "error": {
    "code": "VALIDATION_ERROR",
    "details": {
      "field": "password",
      "message": "Password must be at least 8 characters long"
    },
    "timestamp": "2023-10-27T10:00:00.000Z"
  },
  "meta": {
    "timestamp": "2023-10-27T10:00:00.000Z",
    "requestId": "req_123456789"
  }
}
```

#### Error Code Mapping
- `VALIDATION_ERROR` → Input validation failures
- `BAD_REQUEST` → Business logic violations
- `UNAUTHORIZED` → Authentication failures
- `FORBIDDEN` → Authorization failures
- `NOT_FOUND` → Resource not found
- `CONFLICT` → Resource conflicts
- `INTERNAL_SERVER_ERROR` → System errors

---

## 12. Test Execution Guidelines

### 12.1 Manual Testing Process
1. **Setup**: Prepare test environment and data
2. **Execute**: Run test cases systematically
3. **Verify**: Check responses against expected results
4. **Document**: Record any deviations or issues
5. **Cleanup**: Reset environment for next test

### 12.2 Automated Testing Process
1. **Unit Tests**: Test individual functions
2. **Integration Tests**: Test API endpoints
3. **E2E Tests**: Test complete user flows
4. **Performance Tests**: Test under load
5. **Security Tests**: Test vulnerabilities

### 12.3 Test Reporting
- **Pass/Fail Status**: Clear indication of test results
- **Error Details**: Specific error messages and codes
- **Performance Metrics**: Response times and throughput
- **Coverage Analysis**: Which code paths were tested

---

*This document was automatically generated based on codebase analysis. Update when API changes occur.*
