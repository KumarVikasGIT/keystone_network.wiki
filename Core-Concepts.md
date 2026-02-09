# 🧠 Core Concepts

Understanding Network Kit's architecture will help you use it effectively.

## 📐 Architecture Overview

Network Kit is built on three core pillars:
┌─────────────────────────────────────────────┐
│           Your Application                   │
└─────────────────┬───────────────────────────┘
│
┌─────────▼──────────┐
│   ApiExecutor      │  ← Execute requests
└─────────┬──────────┘
│
┌─────────▼──────────┐
│    ApiState<T,E>   │  ← Type-safe states
└─────────┬──────────┘
│
┌─────────▼──────────┐
│  Error Handler     │  ← Automatic errors
└─────────┬──────────┘
│
┌─────────▼──────────┐
│    Interceptors    │  ← Auth, Retry, Logs
└─────────┬──────────┘
│
┌─────────▼──────────┐
│       Dio          │  ← HTTP client
└────────────────────┘

## 🎯 1. ApiState - Type-Safe State Management

`ApiState<T, E>` is a **sealed class** that represents all possible states of an API request.

### The Five States
```dart
sealed class ApiState<T, E> {
  // 1. idle - Initial state, no request made
  ApiState.idle()
  
  // 2. loading - Request in progress
  ApiState.loading()
  
  // 3. success - Request succeeded with data
  ApiState.success(T data)
  
  // 4. failed - Request failed with error
  ApiState.failed(FailureResponse<E> error)
  
  // 5. networkError - Network-related failure
  ApiState.networkError(FailureResponse<E> error)
}
```

### Why Sealed Classes?

Sealed classes provide **exhaustive pattern matching**:
```dart
// ✅ Compiler ensures you handle ALL cases
result.when(
  idle: () => ...,
  loading: () => ...,
  success: (data) => ...,
  failed: (error) => ...,
  networkError: (error) => ..., // Can't forget this!
);

// ❌ This won't compile if you miss a case
result.when(
  idle: () => ...,
  success: (data) => ...,
  // Error: Missing handlers for loading, failed, networkError
);
```

### Pattern Matching Options
```dart
// 1. when - Handle all states (required)
state.when(
  idle: () => Text('Ready'),
  loading: () => Loader(),
  success: (data) => DataView(data),
  failed: (error) => ErrorView(error),
  networkError: (error) => NoInternetView(),
);

// 2. maybeWhen - Handle some states
state.maybeWhen(
  success: (data) => DataView(data),
  orElse: () => Loader(), // Fallback for all other states
);

// 3. map - Transform success data
ApiState<String, dynamic> nameState = userState.map(
  (user) => user.name,
);
```

### Type Parameters
```dart
// T = Success data type
// E = Custom error type (optional)

ApiState<User, dynamic> userState;          // No custom error
ApiState<User, LoginError> loginState;      // With custom error
ApiState<List<Post>, ApiError> postsState;  // List with custom error
```

## ⚙️ 2. ApiExecutor - Request Execution

`ApiExecutor` handles the execution of network requests and automatic error mapping.

### Three Execution Methods

#### Method 1: `execute` - Future-based

Returns final state (no loading emission):
```dart
Future<ApiState<T, E>> execute<T, E>({
  required Future<Response> Function() request,
  required T Function(dynamic json) parser,
  E Function(Map<String, dynamic> json)? errorParser,
  CancelToken? cancelToken,
})

// Usage
final result = await ApiExecutor.execute<User, dynamic>(
  request: () => dio.get('/user'),
  parser: (json) => User.fromJson(json),
);

// Result is immediately success/failed/networkError
```

#### Method 2: `executeAsStateStream` - Stream-based

Emits loading → success/error:
```dart
Stream<ApiState<T, E>> executeAsStateStream<T, E>({
  required Future<Response> Function() request,
  required T Function(dynamic json) parser,
  E Function(Map<String, dynamic> json)? errorParser,
  CancelToken? cancelToken,
})

// Usage
ApiExecutor.executeAsStateStream<User, dynamic>(
  request: () => dio.get('/user'),
  parser: (json) => User.fromJson(json),
).listen((state) {
  // First emission: ApiState.loading()
  // Second emission: ApiState.success(user) or ApiState.failed(...)
});
```

#### Method 3: `executeRaw` - No state wrapping

Returns raw data or throws:
```dart
Future<T> executeRaw<T, E>({
  required Future<Response> Function() request,
  required T Function(dynamic json) parser,
  E Function(Map<String, dynamic> json)? errorParser,
  CancelToken? cancelToken,
})

// Usage (advanced)
try {
  final user = await ApiExecutor.executeRaw<User, dynamic>(
    request: () => dio.get('/user'),
    parser: (json) => User.fromJson(json),
  );
  // user is User, not ApiState
} on ErrorHandler catch (e) {
  // Handle error
}
```

### Parser Functions

The `parser` function transforms raw JSON into your models:
```dart
// Simple object
parser: (json) => User.fromJson(json)

// List of objects
parser: (json) => (json as List)
    .map((e) => User.fromJson(e))
    .toList()

// Nested data
parser: (json) => User.fromJson(json['data']['user'])

// Custom transformation
parser: (json) {
  final userData = json['user'];
  final postsData = json['posts'] as List;
  
  return UserWithPosts(
    user: User.fromJson(userData),
    posts: postsData.map((e) => Post.fromJson(e)).toList(),
  );
}
```

## 🚨 3. Error Handling

Network Kit automatically maps all errors to `FailureResponse<E>`.

### Error Flow
Dio throws exception
↓
ErrorHandler catches it
↓
Maps to FailureResponse<E>
↓
Wrapped in ApiState.failed() or ApiState.networkError()
↓
Your UI handles it

### Error Types
```dart
class FailureResponse<E> {
  final int code;           // HTTP status or error code
  final String message;     // Human-readable message
  final E? errorData;       // Custom typed error (optional)
}
```

### Network vs Failed
```dart
// Network errors (connection issues)
ApiState.networkError(FailureResponse(
  code: -2,  // NO_INTERNET_CONNECTION
  message: 'No internet connection',
))

// Business errors (API returned error)
ApiState.failed(FailureResponse(
  code: 400,
  message: 'Validation failed',
  errorData: ValidationError(...),
))
```

### Custom Error Types
```dart
// Define your error model
class LoginError {
  final String? email;
  final String? password;
  
  LoginError.fromJson(Map<String, dynamic> json)
    : email = json['errors']?['email'],
      password = json['errors']?['password'];
}

// Use it
final result = await ApiExecutor.execute<User, LoginError>(
  request: () => dio.post('/login', data: {...}),
  parser: (json) => User.fromJson(json),
  errorParser: (json) => LoginError.fromJson(json), // ✅ Type-safe!
);

// Access typed errors
result.when(
  success: (user) => print('Welcome ${user.name}'),
  failed: (error) {
    // error.errorData is LoginError? (typed!)
    if (error.errorData?.email != null) {
      showError('Email', error.errorData!.email!);
    }
    if (error.errorData?.password != null) {
      showError('Password', error.errorData!.password!);
    }
  },
  // ...
);
```

## 🔌 4. Interceptors

Interceptors add cross-cutting functionality to all requests.

### Interceptor Chain

Request
↓
AuthInterceptor (adds token)
↓
LoggingInterceptor (logs request)
↓
Dio makes HTTP call
↓
LoggingInterceptor (logs response)
↓
RetryInterceptor (retries if needed)
↓
Response

### Built-in Interceptors

#### AuthInterceptor

Automatically handles:
- Token injection on every request
- Token refresh on 401
- Request queuing during refresh
```dart
AuthInterceptor(
  tokenManager: myTokenManager,
  dioProvider: NetworkKit.dioProvider,
)
```

#### RetryInterceptor

Automatically retries:
- Connection timeouts
- Server errors (5xx)
- With exponential backoff
```dart
RetryInterceptor(
  dioProvider: NetworkKit.dioProvider,
  config: RetryConfig(
    maxAttempts: 3,
    initialDelay: Duration(seconds: 1),
  ),
)
```

#### LoggingInterceptor

Logs:
- Request/response details
- Headers
- Bodies
- With sensitive data redaction
```dart
LoggingInterceptor(
  level: LogLevel.body,
  redactHeaders: ['authorization'],
  redactFields: ['password', 'token'],
)
```

## 🏗️ 5. NetworkKit - Configuration

`NetworkKit` is the main configuration class (optional to use).

### Singleton Pattern
```dart
// Initialize once
NetworkKit.initialize(
  baseUrl: 'https://api.example.com',
  interceptors: [...],
);

// Use anywhere
NetworkKit.dio.get('/endpoint');
NetworkKit.dioProvider; // For interceptors
```

### Multiple Instances

For apps with multiple APIs:
```dart
// Main API
NetworkKit.initialize(
  baseUrl: 'https://api.example.com',
  interceptors: [...],
);

// Payment API
final paymentDio = NetworkKit.createInstance(
  baseUrl: 'https://payment.example.com',
  interceptors: [PaymentAuthInterceptor()],
);

// Analytics API
final analyticsDio = NetworkKit.createInstance(
  baseUrl: 'https://analytics.example.com',
  headers: {'X-API-Key': 'xxx'},
);
```

## 🎨 Design Principles

### 1. Generic First

Works with ANY API structure:
```dart
// RESTful API
ApiExecutor.execute<User, dynamic>(
  parser: (json) => User.fromJson(json),
)

// Wrapped response
ApiExecutor.execute<User, dynamic>(
  parser: (json) => User.fromJson(json['data']),
)

// Custom structure
ApiExecutor.execute<List<Post>, dynamic>(
  parser: (json) {
    final data = json['response']['items'];
    return (data as List).map((e) => Post.fromJson(e)).toList();
  },
)
```

### 2. Zero Opinions

Doesn't force architecture:
```dart
// Use with any state management
// ✅ StatefulWidget
// ✅ Provider
// ✅ Riverpod
// ✅ Bloc/Cubit
// ✅ GetX
// ✅ MobX

// Use with any architecture
// ✅ Clean Architecture
// ✅ MVVM
// ✅ MVC
// ✅ Repository pattern
```

### 3. Minimal Core

Import only what you need:
```dart
// Minimal (core only)
import 'package:network_kit/network_kit.dart';
// ~500 lines

// With config
NetworkKit.initialize(...);
// ~650 lines

// Full featured
NetworkKit.initialize(
  interceptors: [Auth, Retry, Logging],
);
// ~900 lines
```

## 📊 Data Flow

Complete request lifecycle:

User initiates request
↓
ApiExecutor.execute() called
↓
(Optional) emit loading state
↓
Request passes through interceptors
│  → AuthInterceptor adds token
│  → LoggingInterceptor logs request
↓
Dio makes HTTP call
↓
Response comes back
│  → LoggingInterceptor logs response
│  → RetryInterceptor checks if retry needed
↓
Parser transforms JSON → Model
↓
ApiState.success(data) returned
↓
UI receives state and renders

If error occurs at any step:
↓
ErrorHandler catches exception
↓
Maps to FailureResponse
↓
ApiState.failed() or ApiState.networkError()
↓
UI handles error

## 🎓 Key Takeaways

1. **ApiState** - Type-safe state representation with exhaustive matching
2. **ApiExecutor** - Handles request execution and error mapping
3. **ErrorHandler** - Automatic error transformation
4. **Interceptors** - Cross-cutting concerns (auth, retry, logs)
5. **NetworkKit** - Optional configuration helper

---

**Next:** [Authentication Guide →](Guides/Authentication)
