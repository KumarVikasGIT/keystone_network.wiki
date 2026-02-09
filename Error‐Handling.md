# 🚨 Error Handling Guide

Complete guide to handling errors effectively with Keystone Network.

## 📋 Table of Contents

- [Error Types](#error-types)
- [FailureResponse Structure](#failureresponse-structure)
- [Error Detection](#error-detection)
- [Custom Error Types](#custom-error-types)
- [Error Handling Patterns](#error-handling-patterns)
- [Best Practices](#best-practices)
- [Common Scenarios](#common-scenarios)

---

## Error Types

Keystone Network categorizes errors into two main types:

### 1. Network Errors (`ApiState.networkError`)

Connection-related failures that prevent communication with the server:

```dart
- Connection timeout (can't reach server)
- No internet connection
- Send timeout (request took too long)
- Receive timeout (response took too long)
```

**Example:**
```dart
result.when(
  networkError: (error) {
    // User's device has no internet
    // OR server is unreachable
    // OR request/response timed out
    showNoInternetDialog();
  },
  // ...
);
```

### 2. Failed Errors (`ApiState.failed`)

API returned an error response (4xx, 5xx):

```dart
- 400 Bad Request (validation errors)
- 401 Unauthorized (auth required)
- 403 Forbidden (no permission)
- 404 Not Found (resource doesn't exist)
- 422 Unprocessable Entity (validation)
- 500 Internal Server Error
- 503 Service Unavailable
```

**Example:**
```dart
result.when(
  failed: (error) {
    // Server returned an error
    // Could be validation, auth, permission, etc.
    showError(error.message);
  },
  // ...
);
```

---

## FailureResponse Structure

Every error is wrapped in `FailureResponse<E>`:

```dart
class FailureResponse<E> {
  final int code;           // HTTP status or error code
  final String message;     // Human-readable message
  final E? errorData;       // Custom typed error (optional)
}
```

### Error Codes

```dart
class ResponseCode {
  // Network errors (negative codes)
  static const int NO_INTERNET_CONNECTION = -2;
  static const int SEND_TIMEOUT = -5;
  static const int RECEIVE_TIMEOUT = -6;
  static const int CONNECTION_TIMEOUT = -7;
  static const int CANCEL = -8;
  static const int BAD_CERTIFICATE = -9;
  static const int UNKNOWN = -1;

  // HTTP errors (standard codes)
  static const int BAD_REQUEST = 400;
  static const int UNAUTHORISED = 401;
  static const int FORBIDDEN = 403;
  static const int NOT_FOUND = 404;
  static const int INTERNAL_SERVER_ERROR = 500;
  // ... more
}
```

### Error Messages

```dart
class ResponseMessage {
  static const String NO_INTERNET_CONNECTION =
      'No internet connection. Please check your network.';
  
  static const String BAD_REQUEST =
      'Bad request. Please check your input.';
  
  static const String UNAUTHORISED =
      'Unauthorized. Please login again.';
  
  // ... more
}
```

---

## Error Detection

Use extension methods for quick error type checking:

### Available Extensions

```dart
extension FailureResponseExtensions<E> on FailureResponse<E> {
  /// Check if network-related error
  bool get isNetworkError;

  /// Check if client error (4xx)
  bool get isClientError;

  /// Check if server error (5xx)
  bool get isServerError;

  /// Check if authentication error (401, 403)
  bool get isAuthError;

  /// Check if validation error (400)
  bool get isValidationError;
}
```

### Usage Examples

```dart
result.when(
  failed: (error) {
    if (error.isNetworkError) {
      showNoInternetDialog();
    } else if (error.isAuthError) {
      navigateToLogin();
    } else if (error.isValidationError) {
      showValidationErrors(error);
    } else if (error.isServerError) {
      showServerErrorDialog();
    } else {
      showGenericError(error.message);
    }
  },
  networkError: (error) {
    // Always network-related
    showNoInternetDialog();
  },
  // ...
);
```

---

## Custom Error Types

Define type-safe error models for your API:

### Example 1: Login Errors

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

  bool get hasFieldErrors => email != null || password != null;
}

// Usage
final result = await ApiExecutor.execute<User, LoginError>(
  request: () => dio.post('/login', data: credentials),
  parser: (json) => User.fromJson(json),
  errorParser: (json) => LoginError.fromJson(json), // ✅ Type-safe!
);

result.when(
  success: (user) => navigateHome(user),
  failed: (error) {
    // error.errorData is LoginError? (fully typed!)
    final loginError = error.errorData;
    
    if (loginError?.hasFieldErrors ?? false) {
      if (loginError!.email != null) {
        showFieldError('email', loginError.email!);
      }
      if (loginError!.password != null) {
        showFieldError('password', loginError.password!);
      }
    } else if (loginError?.message != null) {
      showError(loginError!.message!);
    } else {
      showError(error.message);
    }
  },
  // ...
);
```

### Example 2: Validation Errors

```dart
class ValidationError {
  final Map<String, List<String>> fieldErrors;
  final String? message;

  ValidationError({
    required this.fieldErrors,
    this.message,
  });

  factory ValidationError.fromJson(Map<String, dynamic> json) {
    final errors = json['errors'] as Map<String, dynamic>? ?? {};
    final fieldErrors = <String, List<String>>{};

    errors.forEach((key, value) {
      if (value is List) {
        fieldErrors[key] = value.map((e) => e.toString()).toList();
      } else if (value is String) {
        fieldErrors[key] = [value];
      }
    });

    return ValidationError(
      fieldErrors: fieldErrors,
      message: json['message'] as String?,
    );
  }

  List<String>? getErrors(String field) => fieldErrors[field];
  
  bool hasError(String field) => fieldErrors.containsKey(field);
  
  String get allErrors {
    return fieldErrors.entries
        .map((e) => '${e.key}: ${e.value.join(', ')}')
        .join('\n');
  }
}

// Usage
final result = await ApiExecutor.execute<Profile, ValidationError>(
  request: () => dio.put('/profile', data: formData),
  parser: (json) => Profile.fromJson(json),
  errorParser: (json) => ValidationError.fromJson(json),
);

result.when(
  success: (profile) => showSuccess(),
  failed: (error) {
    final validation = error.errorData;
    
    if (validation != null) {
      // Show all field errors
      validation.fieldErrors.forEach((field, errors) {
        showFieldError(field, errors.first);
      });
      
      // Or show specific fields
      if (validation.hasError('email')) {
        emailController.error = validation.getErrors('email')!.first;
      }
    }
  },
  // ...
);
```

### Example 3: Payment Errors

```dart
class PaymentError {
  final String code;
  final String message;
  final String? declineReason;
  final Map<String, dynamic>? metadata;

  PaymentError({
    required this.code,
    required this.message,
    this.declineReason,
    this.metadata,
  });

  factory PaymentError.fromJson(Map<String, dynamic> json) {
    return PaymentError(
      code: json['error_code'] as String,
      message: json['message'] as String,
      declineReason: json['decline_reason'] as String?,
      metadata: json['metadata'] as Map<String, dynamic>?,
    );
  }

  // Typed error checks
  bool get isInsufficientFunds => code == 'insufficient_funds';
  bool get isCardExpired => code == 'card_expired';
  bool get isCardDeclined => code == 'card_declined';
  bool get isFraudDetected => code == 'fraud_detected';
  bool get isInvalidCard => code == 'invalid_card';
}

// Usage
final result = await ApiExecutor.execute<Payment, PaymentError>(
  request: () => dio.post('/payments', data: paymentData),
  parser: (json) => Payment.fromJson(json),
  errorParser: (json) => PaymentError.fromJson(json),
);

result.when(
  success: (payment) => showPaymentSuccess(payment),
  failed: (error) {
    final paymentError = error.errorData;
    
    if (paymentError != null) {
      if (paymentError.isInsufficientFunds) {
        showInsufficientFundsDialog();
      } else if (paymentError.isCardExpired) {
        showUpdateCardDialog();
      } else if (paymentError.isFraudDetected) {
        showFraudAlert();
      } else {
        showPaymentError(paymentError.message);
      }
    }
  },
  // ...
);
```

---

## Error Handling Patterns

### Pattern 1: Centralized Error Handler

```dart
class ErrorHandler {
  static void handle(ApiState<dynamic, dynamic> state) {
    state.when(
      idle: () {},
      loading: () {},
      success: (_) {},
      failed: (error) {
        if (error.isNetworkError) {
          _showNoInternet();
        } else if (error.isAuthError) {
          _navigateToLogin();
        } else if (error.isServerError) {
          _showServerError();
        } else {
          _showGenericError(error.message);
        }
      },
      networkError: (error) {
        _showNoInternet();
      },
    );
  }

  static void _showNoInternet() {
    Get.snackbar(
      'No Internet',
      'Please check your connection',
      snackPosition: SnackPosition.BOTTOM,
    );
  }

  static void _navigateToLogin() {
    Get.offAll(() => LoginScreen());
  }

  static void _showServerError() {
    Get.dialog(
      AlertDialog(
        title: Text('Server Error'),
        content: Text('Please try again later'),
        actions: [
          TextButton(
            onPressed: () => Get.back(),
            child: Text('OK'),
          ),
        ],
      ),
    );
  }

  static void _showGenericError(String message) {
    Get.snackbar('Error', message);
  }
}

// Usage
ErrorHandler.handle(result);
```

### Pattern 2: Error State Widget

```dart
class ErrorStateWidget extends StatelessWidget {
  final FailureResponse error;
  final VoidCallback? onRetry;

  const ErrorStateWidget({
    required this.error,
    this.onRetry,
  });

  @override
  Widget build(BuildContext context) {
    if (error.isNetworkError) {
      return NoInternetWidget(onRetry: onRetry);
    }

    if (error.isServerError) {
      return ServerErrorWidget(onRetry: onRetry);
    }

    if (error.code == 404) {
      return NotFoundWidget();
    }

    return GenericErrorWidget(
      message: error.message,
      onRetry: onRetry,
    );
  }
}

// Usage
result.when(
  success: (data) => DataView(data),
  failed: (error) => ErrorStateWidget(
    error: error,
    onRetry: () => _loadData(),
  ),
  networkError: (error) => ErrorStateWidget(
    error: error,
    onRetry: () => _loadData(),
  ),
  // ...
);
```

### Pattern 3: Form Validation Display

```dart
class FormErrorDisplay extends StatelessWidget {
  final ValidationError? error;
  final Map<String, TextEditingController> controllers;

  const FormErrorDisplay({
    required this.error,
    required this.controllers,
  });

  @override
  Widget build(BuildContext context) {
    if (error == null) return SizedBox.shrink();

    return Column(
      children: error!.fieldErrors.entries.map((entry) {
        final field = entry.key;
        final errors = entry.value;
        final controller = controllers[field];

        return Padding(
          padding: EdgeInsets.symmetric(vertical: 4),
          child: Row(
            children: [
              Icon(Icons.error, color: Colors.red, size: 16),
              SizedBox(width: 8),
              Expanded(
                child: Text(
                  '${field}: ${errors.first}',
                  style: TextStyle(color: Colors.red),
                ),
              ),
            ],
          ),
        );
      }).toList(),
    );
  }
}
```

### Pattern 4: Retry with Exponential Backoff

```dart
class RetryableRequest<T, E> {
  final Future<ApiState<T, E>> Function() request;
  final int maxAttempts;
  final Duration initialDelay;

  RetryableRequest({
    required this.request,
    this.maxAttempts = 3,
    this.initialDelay = const Duration(seconds: 1),
  });

  Future<ApiState<T, E>> execute() async {
    int attempt = 0;
    Duration delay = initialDelay;

    while (attempt < maxAttempts) {
      final result = await request();

      if (result.isSuccess || result.isFailed) {
        return result; // Success or business error, don't retry
      }

      if (result.isNetworkError) {
        attempt++;
        if (attempt < maxAttempts) {
          await Future.delayed(delay);
          delay *= 2; // Exponential backoff
        } else {
          return result; // Max attempts reached
        }
      }
    }

    return await request(); // Final attempt
  }
}

// Usage
final retryable = RetryableRequest(
  request: () => ApiExecutor.execute<User, dynamic>(
    request: () => KeystoneNetwork.dio.get('/user/me'),
    parser: (json) => User.fromJson(json),
  ),
  maxAttempts: 3,
);

final result = await retryable.execute();
```

---

## Best Practices

### ✅ DO

1. **Use type-safe custom errors**
   ```dart
   ApiExecutor.execute<User, LoginError>(
     errorParser: (json) => LoginError.fromJson(json),
   )
   ```

2. **Check error types before handling**
   ```dart
   if (error.isNetworkError) {
     showNoInternet();
   } else if (error.isAuthError) {
     navigateToLogin();
   }
   ```

3. **Provide user-friendly messages**
   ```dart
   failed: (error) {
     if (error.code == 404) {
       showError('User not found');
     } else {
       showError(error.message);
     }
   }
   ```

4. **Log errors for debugging**
   ```dart
   failed: (error) {
     debugPrint('Error: ${error.code} - ${error.message}');
     if (error.errorData != null) {
       debugPrint('Details: ${error.errorData}');
     }
     showError(error.message);
   }
   ```

5. **Implement custom error equality**
   ```dart
   class LoginError {
     final String? email;
     final String? password;
     
     // ✅ Implement for proper comparison
     @override
     bool operator ==(Object other) =>
       identical(this, other) ||
       other is LoginError &&
       email == other.email &&
       password == other.password;
     
     @override
     int get hashCode => email.hashCode ^ password.hashCode;
   }
   ```

### ❌ DON'T

1. **Don't ignore network errors**
   ```dart
   // ❌ Bad
   result.when(
     success: (data) => show(data),
     failed: (error) => showError(error.message),
     networkError: (_) {}, // Ignored!
     // ...
   );
   ```

2. **Don't expose technical errors to users**
   ```dart
   // ❌ Bad
   showError('DioException: SocketException: Connection refused');
   
   // ✅ Good
   showError('Unable to connect. Please check your internet.');
   ```

3. **Don't retry non-idempotent requests automatically**
   ```dart
   // ❌ Could cause double payment!
   if (error.isNetworkError) {
     await retryPayment();
   }
   ```

4. **Don't forget to handle all states**
   ```dart
   // ❌ Missing handlers (won't compile with sealed classes!)
   result.when(
     success: (data) => show(data),
     // Missing: idle, loading, failed, networkError
   );
   ```

---

## Common Scenarios

### Scenario 1: Handle Login Errors

```dart
Future<void> login(String email, String password) async {
  final result = await ApiExecutor.execute<User, LoginError>(
    request: () => dio.post('/login', data: {
      'email': email,
      'password': password,
    }),
    parser: (json) => User.fromJson(json),
    errorParser: (json) => LoginError.fromJson(json),
  );

  result.when(
    idle: () {},
    loading: () => showLoading(),
    success: (user) {
      hideLoading();
      navigateToHome(user);
    },
    failed: (error) {
      hideLoading();
      
      final loginError = error.errorData;
      if (loginError != null) {
        if (loginError.email != null) {
          emailController.setError(loginError.email!);
        }
        if (loginError.password != null) {
          passwordController.setError(loginError.password!);
        }
        if (loginError.message != null) {
          showError(loginError.message!);
        }
      } else {
        showError(error.message);
      }
    },
    networkError: (error) {
      hideLoading();
      showNoInternetDialog();
    },
  );
}
```

### Scenario 2: Handle Form Validation

```dart
Future<void> updateProfile(ProfileData data) async {
  final result = await ApiExecutor.execute<Profile, ValidationError>(
    request: () => dio.put('/profile', data: data.toJson()),
    parser: (json) => Profile.fromJson(json),
    errorParser: (json) => ValidationError.fromJson(json),
  );

  result.when(
    idle: () {},
    loading: () => setState(() => _loading = true),
    success: (profile) {
      setState(() => _loading = false);
      showSuccess('Profile updated successfully');
    },
    failed: (error) {
      setState(() => _loading = false);
      
      final validation = error.errorData;
      if (validation != null) {
        // Clear previous errors
        _clearFieldErrors();
        
        // Set new errors
        validation.fieldErrors.forEach((field, errors) {
          _setFieldError(field, errors.first);
        });
        
        // Show summary
        if (validation.message != null) {
          showError(validation.message!);
        }
      } else {
        showError(error.message);
      }
    },
    networkError: (error) {
      setState(() => _loading = false);
      showNoInternet();
    },
  );
}
```

### Scenario 3: Handle Payment Errors

```dart
Future<void> processPayment(PaymentData data) async {
  final result = await ApiExecutor.execute<Payment, PaymentError>(
    request: () => dio.post('/payments', data: data.toJson()),
    parser: (json) => Payment.fromJson(json),
    errorParser: (json) => PaymentError.fromJson(json),
  );

  result.when(
    idle: () {},
    loading: () => showPaymentProcessing(),
    success: (payment) {
      hidePaymentProcessing();
      showPaymentSuccess(payment);
      navigateToReceipt(payment);
    },
    failed: (error) {
      hidePaymentProcessing();
      
      final paymentError = error.errorData;
      if (paymentError != null) {
        if (paymentError.isInsufficientFunds) {
          showInsufficientFundsDialog(
            onAddFunds: () => navigateToAddFunds(),
          );
        } else if (paymentError.isCardExpired) {
          showUpdateCardDialog();
        } else if (paymentError.isFraudDetected) {
          showFraudAlert();
        } else {
          showPaymentError(paymentError.message);
        }
      } else {
        showPaymentError(error.message);
      }
    },
    networkError: (error) {
      hidePaymentProcessing();
      showNoInternetDialog(
        onRetry: () => processPayment(data),
      );
    },
  );
}
```

---

**Next:** [State Management Guide →](State-Management)