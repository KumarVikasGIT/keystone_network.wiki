# 🚀 Keystone Network

> The most developer-friendly networking library for Flutter

[![pub package](https://img.shields.io/pub/v/keystone_network.svg)](https://pub.dev/packages/keystone_network)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![style: very good analysis](https://img.shields.io/badge/style-very_good_analysis-B22C89.svg)](https://pub.dev/packages/very_good_analysis)

**Keystone Network** is a production-ready networking library built on Dio that eliminates boilerplate and provides type-safe API state management, automatic error handling, and powerful features like token refresh, retry logic, and request logging.

## ✨ Key Features

- 🎯 **Type-Safe State Management** - Elegant `ApiState<T, E>` pattern with sealed classes
- 🔐 **Automatic Token Refresh** - Built-in auth with request queuing
- ♻️ **Smart Retry Logic** - Exponential backoff with idempotency protection
- 📝 **Clean Logging** - Request/response logging with sensitive data redaction
- 🎨 **Zero Boilerplate** - Minimal setup, maximum productivity
- 🧩 **Plugin Architecture** - Use only what you need
- 📦 **Tiny Bundle Size** - Core is <500 lines
- 🧪 **100% Tested** - Production-grade reliability

## 🎬 Quick Example
```dart
// 1. Initialize once
KeystoneNetwork.initialize(
  baseUrl: 'https://api.example.com',
  interceptors: [
    AuthInterceptor(
      tokenManager: myTokenManager,
      dioProvider: KeystoneNetwork.dioProvider,
    ),
    LoggingInterceptor(),
  ],
);

// 2. Make requests
final result = await ApiExecutor.execute<User, dynamic>(
  request: () => KeystoneNetwork.dio.get('/user/me'),
  parser: (json) => User.fromJson(json),
);

// 3. Handle states elegantly
result.when(
  idle: () => Text('Ready'),
  loading: () => CircularProgressIndicator(),
  success: (user) => UserProfile(user),
  failed: (error) => ErrorWidget(error.message),
  networkError: (error) => NoInternetWidget(),
);
```

## 📚 Documentation

| Section | Description |
|---------|-------------|
| [Getting Started](Getting-Started) | Quick start guide and basic setup |
| [Core Concepts](Core-Concepts) | Understanding the architecture |
| [API Reference](API-Reference) | Complete API documentation |
| [Examples](Examples) | Real-world code examples |
| [Advanced Guides](Advanced) | Advanced patterns and techniques |

## 🆚 Why Keystone Network?

| Feature | Vanilla Dio | Other Libraries | Keystone Network |
|---------|-------------|-----------------|-------------|
| Type-safe state | ❌ | ⚠️ Partial | ✅ Full |
| Auto token refresh | ❌ | ⚠️ Manual | ✅ Built-in |
| Smart retry | ❌ | ⚠️ Basic | ✅ Advanced |
| Error handling | ❌ Manual | ⚠️ Basic | ✅ Comprehensive |
| Bundle size | Small | Large | ⚡ Tiny |
| Learning curve | High | Medium | 🎯 Low |

## 🚀 Get Started

Ready to boost your productivity? Head over to [Getting Started](Getting-Started) to begin!

## 💬 Community & Support

- 📦 [pub.dev package](https://pub.dev/packages/keystone_network)
- 🐛 [Issue tracker](https://github.com/your-username/keystone_network/issues)
- 💡 [Discussions](https://github.com/your-username/keystone_network/discussions)
- 📧 [Email support](mailto:kumarvikas18813@gmail.com)

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

**Made with ❤️ by Vikas Kumar**