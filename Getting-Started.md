# 🚀 Getting Started

Welcome to Keystone Network! This guide will get you up and running in under 5 minutes.

## 📋 Prerequisites

- Flutter SDK (>=3.0.0)
- Dart SDK (>=3.0.0)
- Basic knowledge of HTTP APIs
- Dio package familiarity (helpful but not required)

## 📦 Installation

### Step 1: Add Dependency

Add Keystone Network to your `pubspec.yaml`:
```yaml
dependencies:
  keystone_network: ^1.0.0
  dio: ^5.4.0
```

Run:
```bash
flutter pub get
```

### Step 2: Initialize Keystone Network

In your `main.dart`:
```dart
import 'package:keystone_network/keystone_network.dart';

void main() {
  // Initialize Keystone Network
  NetworkKit.initialize(
    baseUrl: 'https://api.example.com',
    connectTimeout: Duration(seconds: 30),
    receiveTimeout: Duration(seconds: 30),
  );

  runApp(MyApp());
}
```

That's it! You're ready to make requests.

## 🎯 Your First Request

### Example 1: Simple GET Request
```dart
import 'package:keystone_network/keystone_network.dart';

// Define your model
class User {
  final int id;
  final String name;
  final String email;

  User({required this.id, required this.name, required this.email});

  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'],
      name: json['name'],
      email: json['email'],
    );
  }
}

// Make the request
Future<void> fetchUser() async {
  final result = await ApiExecutor.execute<User, dynamic>(
    request: () => NetworkKit.dio.get('/user/1'),
    parser: (json) => User.fromJson(json),
  );

  // Handle the result
  result.when(
    idle: () => print('Not started'),
    loading: () => print('Loading...'),
    success: (user) => print('User: ${user.name}'),
    failed: (error) => print('Error: ${error.message}'),
    networkError: (error) => print('No internet'),
  );
}
```

### Example 2: POST Request with Data
```dart
Future<void> createPost() async {
  final result = await ApiExecutor.execute<Post, dynamic>(
    request: () => NetworkKit.dio.post(
      '/posts',
      data: {
        'title': 'My First Post',
        'body': 'This is the content',
        'userId': 1,
      },
    ),
    parser: (json) => Post.fromJson(json),
  );

  result.when(
    idle: () {},
    loading: () => showLoader(),
    success: (post) => showSuccess('Post created: ${post.title}'),
    failed: (error) => showError(error.message),
    networkError: (error) => showNoInternet(),
  );
}
```

## 🎨 Using with State Management

### With StatefulWidget
```dart
class UserProfileScreen extends StatefulWidget {
  @override
  State<UserProfileScreen> createState() => _UserProfileScreenState();
}

class _UserProfileScreenState extends State<UserProfileScreen> {
  ApiState<User, dynamic> _state = ApiState.idle();

  @override
  void initState() {
    super.initState();
    _loadUser();
  }

  Future<void> _loadUser() async {
    setState(() => _state = ApiState.loading());

    final result = await ApiExecutor.execute<User, dynamic>(
      request: () => NetworkKit.dio.get('/user/me'),
      parser: (json) => User.fromJson(json),
    );

    setState(() => _state = result);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Profile')),
      body: _state.when(
        idle: () => Center(child: Text('Ready')),
        loading: () => Center(child: CircularProgressIndicator()),
        success: (user) => UserProfileView(user: user),
        failed: (error) => ErrorView(message: error.message),
        networkError: (error) => NoInternetView(),
      ),
    );
  }
}
```

### With Stream (Auto Loading State)
```dart
class UsersListScreen extends StatefulWidget {
  @override
  State<UsersListScreen> createState() => _UsersListScreenState();
}

class _UsersListScreenState extends State<UsersListScreen> {
  ApiState<List<User>, dynamic> _state = ApiState.idle();
  StreamSubscription? _subscription;

  @override
  void initState() {
    super.initState();
    _loadUsers();
  }

  void _loadUsers() {
    _subscription = ApiExecutor.executeAsStateStream<List<User>, dynamic>(
      request: () => NetworkKit.dio.get('/users'),
      parser: (json) => (json as List)
          .map((e) => User.fromJson(e))
          .toList(),
    ).listen((state) {
      setState(() => _state = state);
    });
  }

  @override
  void dispose() {
    _subscription?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Users')),
      body: _state.when(
        idle: () => SizedBox.shrink(),
        loading: () => Center(child: CircularProgressIndicator()),
        success: (users) => ListView.builder(
          itemCount: users.length,
          itemBuilder: (context, index) => UserListTile(users[index]),
        ),
        failed: (error) => ErrorView(message: error.message),
        networkError: (error) => NoInternetView(),
      ),
    );
  }
}
```

## 🎓 What's Next?

Now that you've made your first requests, explore these topics:

- [**Authentication Setup**](Guides/Authentication) - Add token management
- [**Error Handling**](Guides/Error-Handling) - Handle errors gracefully
- [**Interceptors**](Guides/Interceptors) - Add logging and retry logic
- [**Examples**](Examples) - See more real-world examples

## 💡 Pro Tips

### Tip 1: Create a Repository Layer
```dart
class UserRepository {
  Future<ApiState<User, dynamic>> getUser(int id) {
    return ApiExecutor.execute<User, dynamic>(
      request: () => NetworkKit.dio.get('/users/$id'),
      parser: (json) => User.fromJson(json),
    );
  }

  Future<ApiState<List<User>, dynamic>> getUsers() {
    return ApiExecutor.execute<List<User>, dynamic>(
      request: () => NetworkKit.dio.get('/users'),
      parser: (json) => (json as List).map((e) => User.fromJson(e)).toList(),
    );
  }
}
```

### Tip 2: Use Extension Methods
```dart
extension ApiStateUI<T, E> on ApiState<T, E> {
  Widget toWidget({
    required Widget Function(T data) onSuccess,
    Widget Function()? onLoading,
    Widget Function(String message)? onError,
  }) {
    return when(
      idle: () => SizedBox.shrink(),
      loading: () => onLoading?.call() ?? CircularProgressIndicator(),
      success: onSuccess,
      failed: (error) => onError?.call(error.message) ?? Text(error.message),
      networkError: (error) => onError?.call(error.message) ?? Text(error.message),
    );
  }
}

// Usage
_state.toWidget(
  onSuccess: (user) => UserProfile(user),
  onLoading: () => Skeleton(),
  onError: (msg) => ErrorCard(msg),
)
```

### Tip 3: Environment Configuration
```dart
class AppConfig extends MultiEnvironmentConfig {
  const AppConfig(super.environment);

  @override
  String getBaseUrl(Environment env) {
    return switch (env) {
      Environment.development => 'https://dev-api.example.com',
      Environment.staging => 'https://staging-api.example.com',
      Environment.production => 'https://api.example.com',
    };
  }
}

// In main.dart
void main() {
  const config = AppConfig(Environment.production);
  
  NetworkKit.initialize(
    baseUrl: config.baseUrl,
    connectTimeout: config.connectTimeout,
  );

  runApp(MyApp());
}
```

## ❓ Need Help?

- Check the [FAQ](FAQ) for common questions
- Browse [Examples](Examples) for more code samples
- Visit [Troubleshooting](Troubleshooting) if you hit issues
- Ask in [Discussions](https://github.com/KumarVikasGit/keystone_network/discussions)

---

**Next:** [Core Concepts →](Core-Concepts)