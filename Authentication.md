# 🔐 Authentication Guide

Complete guide to implementing authentication with Keystone Network.

## 📋 Table of Contents

- [[TokenManager Interface](https://claude.ai/chat/d236d438-76e7-435b-9e07-a0c4839fa61c#tokenmanager-interface)](#tokenmanager-interface)
- [[Basic Authentication Setup](https://claude.ai/chat/d236d438-76e7-435b-9e07-a0c4839fa61c#basic-authentication-setup)](#basic-authentication-setup)
- [[AuthInterceptor Configuration](https://claude.ai/chat/d236d438-76e7-435b-9e07-a0c4839fa61c#authinterceptor-configuration)](#authinterceptor-configuration)
- [[Token Refresh Logic](https://claude.ai/chat/d236d438-76e7-435b-9e07-a0c4839fa61c#token-refresh-logic)](#token-refresh-logic)
- [[Common Patterns](https://claude.ai/chat/d236d438-76e7-435b-9e07-a0c4839fa61c#common-patterns)](#common-patterns)
- [[Best Practices](https://claude.ai/chat/d236d438-76e7-435b-9e07-a0c4839fa61c#best-practices)](#best-practices)
- [[Troubleshooting](https://claude.ai/chat/d236d438-76e7-435b-9e07-a0c4839fa61c#troubleshooting)](#troubleshooting)

---

## TokenManager Interface

The `TokenManager` interface is the contract for managing authentication tokens.

### Interface Definition

```dart
abstract class TokenManager {
  /// Get the current access token
  Future<String?> getAccessToken();

  /// Get the current refresh token
  Future<String?> getRefreshToken();

  /// Refresh the access token using the refresh token
  /// Returns true if refresh was successful
  Future<bool> refreshToken();

  /// Clear all stored tokens (logout)
  Future<void> clearTokens();

  /// Check if user is authenticated (optional override)
  Future<bool> isAuthenticated() async {
    final token = await getAccessToken();
    return token != null && token.isNotEmpty;
  }
}
```

### Implementation Example

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import 'package:keystone_network/keystone_network.dart';

class SecureTokenManager implements TokenManager {
  final FlutterSecureStorage _storage;
  final Dio _authDio; // ✅ Dedicated Dio for auth endpoints
  
  SecureTokenManager(this._storage, this._authDio);

  @override
  Future<String?> getAccessToken() async {
    return await _storage.read(key: 'access_token');
  }

  @override
  Future<String?> getRefreshToken() async {
    return await _storage.read(key: 'refresh_token');
  }

  @override
  Future<bool> refreshToken() async {
    try {
      final refreshToken = await getRefreshToken();
      if (refreshToken == null || refreshToken.isEmpty) {
        return false;
      }

      // ✅ Use dedicated auth Dio (not KeystoneNetwork.dio)
      // This prevents infinite loop with AuthInterceptor
      final response = await _authDio.post(
        '/auth/refresh',
        data: {'refresh_token': refreshToken},
      );

      final newAccessToken = response.data['access_token'] as String;
      final newRefreshToken = response.data['refresh_token'] as String?;

      // Store new tokens
      await _storage.write(key: 'access_token', value: newAccessToken);
      
      if (newRefreshToken != null) {
        await _storage.write(key: 'refresh_token', value: newRefreshToken);
      }

      return true;
    } catch (e) {
      print('Token refresh failed: $e');
      return false;
    }
  }

  @override
  Future<void> clearTokens() async {
    await _storage.delete(key: 'access_token');
    await _storage.delete(key: 'refresh_token');
  }

  // Helper method for login
  Future<void> saveTokens({
    required String accessToken,
    required String refreshToken,
  }) async {
    await _storage.write(key: 'access_token', value: accessToken);
    await _storage.write(key: 'refresh_token', value: refreshToken);
  }
}
```

---

## Basic Authentication Setup

### Step 1: Create Auth Dio Instance

**⚠️ CRITICAL:** Create a separate Dio instance for authentication endpoints to avoid infinite loops.

```dart
import 'package:keystone_network/keystone_network.dart';

// Create dedicated Dio for auth endpoints
final authDio = KeystoneNetwork.createInstance(
  baseUrl: 'https://api.example.com',
  interceptors: [
    // ✅ Can add logging
    LoggingInterceptor(level: LogLevel.body),
    
    // ❌ DON'T add AuthInterceptor here (causes infinite loop)
  ],
);
```

### Step 2: Create TokenManager

```dart
final storage = FlutterSecureStorage();
final tokenManager = SecureTokenManager(storage, authDio);
```

### Step 3: Initialize KeystoneNetwork with AuthInterceptor

```dart
void initializeNetwork() {
  KeystoneNetwork.initialize(
    baseUrl: 'https://api.example.com',
    interceptors: [
      // ✅ AuthInterceptor with DioProvider
      AuthInterceptor(
        tokenManager: tokenManager,
        dioProvider: KeystoneNetwork.dioProvider, // ✅ Required!
      ),
      
      // Other interceptors
      RetryInterceptor(
        dioProvider: KeystoneNetwork.dioProvider, // ✅ Required after v0.1.2
      ),
      LoggingInterceptor(level: LogLevel.body),
    ],
  );
}
```

### Step 4: Login Flow

```dart
class LoginError {
  final String? email;
  final String? password;
  final String? message;

  LoginError({this.email, this.password, this.message});

  factory LoginError.fromJson(Map<String, dynamic> json) {
    return LoginError(
      email: json['errors']?['email'],
      password: json['errors']?['password'],
      message: json['message'],
    );
  }
}

class AuthResponse {
  final User user;
  final String accessToken;
  final String refreshToken;

  AuthResponse({
    required this.user,
    required this.accessToken,
    required this.refreshToken,
  });

  factory AuthResponse.fromJson(Map<String, dynamic> json) {
    return AuthResponse(
      user: User.fromJson(json['user']),
      accessToken: json['access_token'],
      refreshToken: json['refresh_token'],
    );
  }
}

Future<void> login(String email, String password) async {
  final result = await ApiExecutor.execute<AuthResponse, LoginError>(
    // Use authDio for login (no AuthInterceptor needed)
    request: () => authDio.post(
      '/auth/login',
      data: {
        'email': email,
        'password': password,
      },
    ),
    parser: (json) => AuthResponse.fromJson(json),
    errorParser: (json) => LoginError.fromJson(json),
  );

  result.when(
    idle: () {},
    loading: () {},
    success: (authResponse) async {
      // Save tokens
      await tokenManager.saveTokens(
        accessToken: authResponse.accessToken,
        refreshToken: authResponse.refreshToken,
      );
      
      // Navigate to home
      navigateToHome(authResponse.user);
    },
    failed: (error) {
      if (error.errorData?.email != null) {
        showFieldError('email', error.errorData!.email!);
      }
      if (error.errorData?.password != null) {
        showFieldError('password', error.errorData!.password!);
      }
      if (error.errorData?.message != null) {
        showError(error.errorData!.message!);
      }
    },
    networkError: (error) {
      showNoInternetDialog();
    },
  );
}
```

### Step 5: Make Authenticated Requests

```dart
Future<void> getProfile() async {
  // Token is automatically added by AuthInterceptor
  final result = await ApiExecutor.execute<User, dynamic>(
    request: () => KeystoneNetwork.dio.get('/user/me'),
    parser: (json) => User.fromJson(json),
  );

  result.when(
    idle: () {},
    loading: () {},
    success: (user) => showProfile(user),
    failed: (error) {
      if (error.isAuthError) {
        // Token refresh failed, redirect to login
        navigateToLogin();
      } else {
        showError(error.message);
      }
    },
    networkError: (error) => showNoInternet(),
  );
}
```

### Step 6: Logout

```dart
Future<void> logout() async {
  // Clear tokens
  await tokenManager.clearTokens();
  
  // Optional: Notify server
  try {
    await authDio.post('/auth/logout');
  } catch (e) {
    // Ignore logout errors
  }
  
  // Navigate to login
  navigateToLogin();
}
```

---

## AuthInterceptor Configuration

### Basic Configuration

```dart
AuthInterceptor(
  tokenManager: myTokenManager,
  dioProvider: KeystoneNetwork.dioProvider,
)
```

### Custom Header Key

```dart
AuthInterceptor(
  tokenManager: myTokenManager,
  dioProvider: KeystoneNetwork.dioProvider,
  authHeaderKey: 'X-Auth-Token', // Default: 'Authorization'
)
```

### Custom Token Format

```dart
AuthInterceptor(
  tokenManager: myTokenManager,
  dioProvider: KeystoneNetwork.dioProvider,
  tokenFormatter: (token) => 'Token $token', // Default: 'Bearer $token'
)
```

### Custom Refresh Trigger

```dart
AuthInterceptor(
  tokenManager: myTokenManager,
  dioProvider: KeystoneNetwork.dioProvider,
  shouldRefreshToken: (statusCode) {
    // Refresh on 401 or 403
    return statusCode == 401 || statusCode == 403;
  },
)
```

### Complete Configuration

```dart
AuthInterceptor(
  tokenManager: myTokenManager,
  dioProvider: KeystoneNetwork.dioProvider,
  authHeaderKey: 'Authorization',
  tokenFormatter: (token) => 'Bearer $token',
  shouldRefreshToken: (statusCode) => statusCode == 401,
)
```

---

## Token Refresh Logic

### How Token Refresh Works

```
1. Request fails with 401
   ↓
2. AuthInterceptor catches error
   ↓
3. Check if already refreshing
   │  Yes → Queue request
   │  No  → Start refresh
   ↓
4. Call tokenManager.refreshToken()
   ↓
5. Success?
   │  Yes → Retry all queued requests
   │  No  → Fail all queued requests
   ↓
6. Clear refresh flag
```

### Race Condition Prevention

AuthInterceptor prevents multiple simultaneous refresh attempts:

```dart
class AuthInterceptor {
  bool _isRefreshing = false;
  final List<_RequestQueueItem> _requestQueue = [];

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    if (shouldRefresh(err)) {
      if (_isRefreshing) {
        // ✅ Queue request instead of starting new refresh
        _queueRequest(err.requestOptions, handler);
        return;
      }

      _isRefreshing = true;
      final refreshed = await tokenManager.refreshToken();
      _isRefreshing = false;

      if (refreshed) {
        // Retry all queued requests
        await _retryQueuedRequests();
        final response = await _retryRequest(err.requestOptions);
        return handler.resolve(response);
      } else {
        // Fail all queued requests
        _failQueuedRequests(err);
        return handler.next(err);
      }
    }
  }
}
```

### Refresh Token Example

```dart
@override
Future<bool> refreshToken() async {
  try {
    final refreshToken = await getRefreshToken();
    if (refreshToken == null) return false;

    // ✅ Use dedicated auth Dio instance
    final response = await _authDio.post(
      '/auth/refresh',
      data: {'refresh_token': refreshToken},
    );

    // Handle different response formats
    final newAccessToken = response.data['access_token'] as String;
    
    // Some APIs return new refresh token
    final newRefreshToken = response.data['refresh_token'] as String?;

    // Save tokens
    await _storage.write(key: 'access_token', value: newAccessToken);
    if (newRefreshToken != null) {
      await _storage.write(key: 'refresh_token', value: newRefreshToken);
    }

    return true;
  } on DioException catch (e) {
    // Refresh failed (invalid token, expired, etc.)
    print('Refresh failed: ${e.message}');
    return false;
  } catch (e) {
    print('Unexpected error during refresh: $e');
    return false;
  }
}
```

---

## Common Patterns

### Pattern 1: Skip Auth for Public Endpoints

```dart
// Public endpoint (no auth needed)
await KeystoneNetwork.dio.get(
  '/public/news',
  options: Options(
    extra: {'skipAuth': true}, // ✅ Skip AuthInterceptor
  ),
);
```

### Pattern 2: Manual Token Check

```dart
Future<void> checkAuthStatus() async {
  final isAuthenticated = await tokenManager.isAuthenticated();
  
  if (!isAuthenticated) {
    navigateToLogin();
    return;
  }

  // Proceed with authenticated flow
  loadUserData();
}
```

### Pattern 3: Refresh on App Startup

```dart
Future<void> initializeApp() async {
  final isAuthenticated = await tokenManager.isAuthenticated();
  
  if (isAuthenticated) {
    // Try to refresh token on startup
    final refreshed = await tokenManager.refreshToken();
    
    if (refreshed) {
      navigateToHome();
    } else {
      // Refresh failed, clear tokens
      await tokenManager.clearTokens();
      navigateToLogin();
    }
  } else {
    navigateToLogin();
  }
}
```

### Pattern 4: Biometric Authentication

```dart
class BiometricTokenManager implements TokenManager {
  final FlutterSecureStorage _storage;
  final LocalAuthentication _localAuth;
  final Dio _authDio;

  BiometricTokenManager(this._storage, this._localAuth, this._authDio);

  @override
  Future<String?> getAccessToken() async {
    // Require biometric authentication before returning token
    final authenticated = await _localAuth.authenticate(
      localizedReason: 'Authenticate to access your account',
    );

    if (!authenticated) {
      throw Exception('Biometric authentication failed');
    }

    return await _storage.read(key: 'access_token');
  }

  // ... rest of implementation
}
```

### Pattern 5: Multiple Token Types

```dart
class MultiTokenManager implements TokenManager {
  final FlutterSecureStorage _storage;
  final Dio _authDio;

  @override
  Future<String?> getAccessToken() async {
    // Return different tokens based on context
    final tokenType = await _storage.read(key: 'token_type');
    
    return switch (tokenType) {
      'user' => await _storage.read(key: 'user_access_token'),
      'admin' => await _storage.read(key: 'admin_access_token'),
      _ => null,
    };
  }

  Future<void> switchToAdminMode() async {
    await _storage.write(key: 'token_type', value: 'admin');
  }

  Future<void> switchToUserMode() async {
    await _storage.write(key: 'token_type', value: 'user');
  }

  // ... rest of implementation
}
```

---

## Best Practices

### ✅ DO

1. **Use FlutterSecureStorage for tokens**
   ```dart
   final storage = FlutterSecureStorage();
   await storage.write(key: 'access_token', value: token);
   ```

2. **Create dedicated auth Dio instance**
   ```dart
   final authDio = KeystoneNetwork.createInstance(
     baseUrl: 'https://api.example.com',
     interceptors: [LoggingInterceptor()], // ✅ No AuthInterceptor
   );
   ```

3. **Always pass DioProvider to AuthInterceptor**
   ```dart
   AuthInterceptor(
     tokenManager: tokenManager,
     dioProvider: KeystoneNetwork.dioProvider, // ✅ Required!
   )
   ```

4. **Handle refresh failures gracefully**
   ```dart
   Future<bool> refreshToken() async {
     try {
       // ... refresh logic
       return true;
     } catch (e) {
       return false; // ✅ Don't throw, return false
     }
   }
   ```

5. **Clear tokens on logout**
   ```dart
   await tokenManager.clearTokens();
   navigateToLogin();
   ```

### ❌ DON'T

1. **Don't use SharedPreferences for tokens**
   ```dart
   // ❌ Tokens are not encrypted!
   await prefs.setString('access_token', token);
   ```

2. **Don't add AuthInterceptor to auth Dio**
   ```dart
   // ❌ Infinite loop!
   final authDio = Dio(...)..interceptors.add(AuthInterceptor(...));
   ```

3. **Don't use KeystoneNetwork.dio in refreshToken()**
   ```dart
   // ❌ Will trigger AuthInterceptor again!
   await KeystoneNetwork.dio.post('/auth/refresh', ...);
   ```

4. **Don't forget DioProvider parameter**
   ```dart
   // ❌ Loses configuration during retry!
   AuthInterceptor(tokenManager: tokenManager)
   ```

5. **Don't expose tokens in logs**
   ```dart
   // ❌ Security risk!
   print('Access token: $token');
   
   // ✅ Use LoggingInterceptor with redaction
   LoggingInterceptor(redactHeaders: ['authorization'])
   ```

---

## Troubleshooting

### Problem: Infinite refresh loop

**Symptom:** Token refresh keeps triggering repeatedly

**Cause:** AuthInterceptor added to auth Dio instance

**Solution:**
```dart
// ✅ Correct
final authDio = KeystoneNetwork.createInstance(
  baseUrl: 'https://api.example.com',
  interceptors: [LoggingInterceptor()], // No AuthInterceptor
);

final tokenManager = SecureTokenManager(storage, authDio);
```

### Problem: Requests lose authentication

**Symptom:** Retried requests don't have auth token

**Cause:** Missing DioProvider parameter in AuthInterceptor (v0.1.2+)

**Solution:**
```dart
// ✅ Add dioProvider parameter
AuthInterceptor(
  tokenManager: tokenManager,
  dioProvider: KeystoneNetwork.dioProvider, // Required!
)
```

### Problem: Token not persisting

**Symptom:** User logged out after app restart

**Cause:** Not saving tokens to persistent storage

**Solution:**
```dart
// ✅ Use FlutterSecureStorage
final storage = FlutterSecureStorage();
await storage.write(key: 'access_token', value: token);
await storage.write(key: 'refresh_token', value: refreshToken);
```

### Problem: 401 error not triggering refresh

**Symptom:** Getting 401 errors but refresh not happening

**Cause:** Custom `shouldRefreshToken` logic or error parsing

**Solution:**
```dart
// ✅ Check configuration
AuthInterceptor(
  tokenManager: tokenManager,
  dioProvider: KeystoneNetwork.dioProvider,
  shouldRefreshToken: (statusCode) {
    print('Status code: $statusCode'); // Debug
    return statusCode == 401;
  },
)
```

### Problem: Concurrent requests triggering multiple refreshes

**Symptom:** Multiple refresh API calls happening simultaneously

**Cause:** This shouldn't happen - AuthInterceptor prevents this

**Check:**
```dart
// Verify you're using the SAME AuthInterceptor instance
final authInterceptor = AuthInterceptor(...);

KeystoneNetwork.initialize(
  interceptors: [
    authInterceptor, // ✅ Same instance
  ],
);

// ❌ Don't create multiple AuthInterceptor instances
```

---

## Complete Example

Here's a complete authentication implementation:

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import 'package:keystone_network/keystone_network.dart';

// 1. Token Manager
class SecureTokenManager implements TokenManager {
  final FlutterSecureStorage _storage;
  final Dio _authDio;

  SecureTokenManager(this._storage, this._authDio);

  @override
  Future<String?> getAccessToken() =>
      _storage.read(key: 'access_token');

  @override
  Future<String?> getRefreshToken() =>
      _storage.read(key: 'refresh_token');

  @override
  Future<bool> refreshToken() async {
    try {
      final refreshToken = await getRefreshToken();
      if (refreshToken == null) return false;

      final response = await _authDio.post(
        '/auth/refresh',
        data: {'refresh_token': refreshToken},
      );

      await _storage.write(
        key: 'access_token',
        value: response.data['access_token'],
      );

      return true;
    } catch (e) {
      return false;
    }
  }

  @override
  Future<void> clearTokens() async {
    await _storage.delete(key: 'access_token');
    await _storage.delete(key: 'refresh_token');
  }

  Future<void> saveTokens(String access, String refresh) async {
    await _storage.write(key: 'access_token', value: access);
    await _storage.write(key: 'refresh_token', value: refresh);
  }
}

// 2. Initialize
void initializeAuth() {
  final storage = FlutterSecureStorage();
  
  final authDio = KeystoneNetwork.createInstance(
    baseUrl: 'https://api.example.com',
    interceptors: [LoggingInterceptor()],
  );

  final tokenManager = SecureTokenManager(storage, authDio);

  KeystoneNetwork.initialize(
    baseUrl: 'https://api.example.com',
    interceptors: [
      AuthInterceptor(
        tokenManager: tokenManager,
        dioProvider: KeystoneNetwork.dioProvider,
      ),
      RetryInterceptor(dioProvider: KeystoneNetwork.dioProvider),
      LoggingInterceptor(level: LogLevel.body),
    ],
  );
}

// 3. Use in app
void main() {
  initializeAuth();
  runApp(MyApp());
}
```

---

**Next:** [[Error Handling Guide →](https://claude.ai/chat/Error-Handling)](Error-Handling)