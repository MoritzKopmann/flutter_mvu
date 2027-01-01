# flutter_mvu

[![pub package](https://img.shields.io/pub/v/flutter_mvu.svg)](https://pub.dev/packages/flutter_mvu)
[![CI](https://github.com/MoritzKopmann/flutter_mvu/actions/workflows/ci.yml/badge.svg)](https://github.com/MoritzKopmann/flutter_mvu/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A minimal, Elm-inspired Model-View-Update (MVU) state management library for Flutter. State changes are expressed as events, flow in one direction, and are easy to test. The library has no dependencies besides Flutter and requires no code generation.

## Contents

- [Installation](#installation)
- [Concept overview](#concept-overview)
- [API summary](#api-summary)
- [Examples](#examples)
- [Testing](#testing)
- [License](#license)

## Installation

1. Add the package to your `pubspec.yaml`:
   ```yaml
   dependencies:
     flutter:
       sdk: flutter
     flutter_mvu: ^1.2.0
   ```
2. Fetch packages:
   ```bash
   flutter pub get
   ```
3. Import it in your Dart files:
   ```dart
   import 'package:flutter_mvu/flutter_mvu.dart';
   ```

**Compatibility:** Dart ≥ 2.17 and Flutter ≥ 3.0, null-safe.

## Concept overview

MVU is built on four ideas:

1. **Model**: your state. Any plain Dart object that holds data; no base class or mixin is required.
2. **Event**: a message describing what happened (a tap, a finished request, ...).
3. **Update**: the `updateModel` method of your `Event<T>` implementation, where you define how the model changes in response to the event.
4. **View**: a Flutter widget tree that renders the current model and emits events through the provided `triggerEvent` callback.

Data flows in one direction:

```
User interaction -> Event -> updateModel -> Model updated -> View rebuild -> ...
```

Because every state change goes through an event, changes are predictable, easy to trace, and simple to test.

## API summary

The package exports `ModelController`, `Event`, `GlobalEvent`, `GlobalEventConsumer`, `StateView` and the widget `ModelProvider`.

### ModelController<T>

Holds a model instance, processes events, and notifies listeners after each event.

```dart
class ModelController<T extends Object> {
  ModelController(
    T model, {
    List<Event<T>> initialEvents = const [],
    GlobalEventConsumer<T>? globalEventConsumer,
  });

  T get model;
  Stream<T> get stream;

  void triggerEvent(Event<T> event);
  void notifyListeners();
  void dispose();
}
```

- **Constructor**
  - `ModelController(model)`: no initial events.
  - `ModelController(model, initialEvents: [...])`: enqueues the given events right after initialization.
  - `ModelController(model, globalEventConsumer: myConsumer)`: wires up a `GlobalEventConsumer` that reacts to global events.
- **Properties**
  - `model`: the model instance managed by this controller.
  - `stream`: a broadcast stream that emits the model after every processed event.
- **Methods**
  - `triggerEvent(event)`: enqueues an `Event<T>`. Events are processed asynchronously, in the order they were triggered.
  - `notifyListeners()`: manually emits the current model into `stream`.
  - `dispose()`: closes the internal streams and frees resources.

The model is mutated in place by events; `stream` emits the same instance again rather than a copy.

### Event<T>

Defines how the model is updated when something happens.

```dart
abstract class Event<T> {
  void updateModel(
    T model,
    Function(Event<T> event) triggerEvent,
    Function(GlobalEvent globalEvent) triggerGlobalEvent,
  );
}
```

- Implement `Event<T>` and override `updateModel` to change the model. `updateModel` itself must be synchronous.
- Use `triggerEvent` to chain further events within the same controller, for example from the callback of an asynchronous operation (see [Async events](#5-async-events)).
- Use `triggerGlobalEvent` to send a `GlobalEvent` to other controllers.
- Give the event fields that are set through its constructor to create parameterized events.

### GlobalEvent and GlobalEventConsumer<T>

A `GlobalEvent` is a message that is delivered to every controller that registered a `GlobalEventConsumer`. Use it for communication between otherwise independent modules.

```dart
abstract class GlobalEvent {}
```

Emit one by calling `triggerGlobalEvent(...)` inside `updateModel`.

To react to global events, implement `GlobalEventConsumer<T>` and pass it to the `ModelController` (or to `ModelProvider`) as `globalEventConsumer`:

```dart
abstract class GlobalEventConsumer<T> {
  void processGlobalEvent(
      GlobalEvent globalEvent, Function(Event<T> event) triggerEvent);
}
```

The consumer translates a global event into regular events for its own model by calling `triggerEvent`. See [Global events](#6-global-events) for a complete example.

### StateView<T>

Defines how the UI is rendered for a given state.

```dart
abstract class StateView<T> {
  Widget view(
    BuildContext context,
    T currentState,
    Function(Event<T> event) triggerEvent,
  );
}
```

A view should be a pure function of `context`, `currentState` and `triggerEvent`, without internal state.

### ModelProvider<T>

A `StatefulWidget` that binds a `ModelController<T>` to a `StateView<T>` and rebuilds the view whenever the controller emits.

- **Auto-managed** constructor:
  ```dart
  ModelProvider(
    MyModel(),                // your model
    stateView: MyView(),      // your StateView implementation
    initialEvents: [],        // optional: triggered once, when the controller is created
    mountEvents: [],          // optional: triggered when the widget mounts (initState)
    unmountEvents: [],        // optional: triggered when the widget unmounts (dispose)
    globalEventConsumer: null, // optional: reacts to global events
  )
  ```
  - Creates its own `ModelController` and disposes it automatically when the widget is removed.
  - `mountEvents` and `unmountEvents` are tied to the **view** lifecycle, while `initialEvents` is tied to the **controller** lifecycle.

- **Self-managed** constructor:
  ```dart
  ModelProvider.controller(
    myController,        // an existing ModelController
    stateView: MyView(),
    mountEvents: [],     // optional: triggered when the widget mounts
    unmountEvents: [],   // optional: triggered when the widget unmounts
  )
  ```
  - Uses your controller and does **not** dispose it; you manage its lifecycle.
  - Useful when a controller outlives the widget. `mountEvents` and `unmountEvents` then fire on every mount and unmount, independently of `initialEvents`, which ran only once when the controller was constructed.

> **Note:** For self-managed controllers, call `controller.dispose()` when you are done to avoid memory leaks.

## Examples

A runnable version of the counter lives in [`example/`](example/lib/main.dart).

### 1. Counter (auto-managed)

```dart
import 'package:flutter/material.dart';
import 'package:flutter_mvu/flutter_mvu.dart';

// 1. Define the model
class CounterModel {
  int count = 0;
}

// 2. Define an event
class IncrementEvent implements Event<CounterModel> {
  @override
  void updateModel(CounterModel model, triggerEvent, triggerGlobalEvent) {
    model.count++;
  }
}

// 3. Define the view
class CounterView extends StateView<CounterModel> {
  @override
  Widget view(BuildContext context, CounterModel state, triggerEvent) {
    return Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('Count: ${state.count}', style: TextStyle(fontSize: 32)),
          ElevatedButton(
            onPressed: () => triggerEvent(IncrementEvent()),
            child: Text('Increment'),
          ),
        ],
      ),
    );
  }
}

// 4. Wire it up in main()
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: Text('Auto-managed Counter')),
      body: ModelProvider(
        CounterModel(),
        stateView: CounterView(),
      ),
    ),
  ));
}
```

### 2. Counter (self-managed)

```dart
// Reuses CounterModel, IncrementEvent and CounterView from above

void main() {
  final counterController = ModelController(CounterModel());

  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: Text('Self-managed Counter')),
      body: ModelProvider.controller(
        counterController,
        stateView: CounterView(),
      ),
    ),
  ));
}
```

### 3. Initial events

```dart
final provider = ModelProvider(
  CounterModel(),
  initialEvents: [IncrementEvent(), IncrementEvent()],
  stateView: CounterView(),
);
```

Both events are processed right after the controller is created, so the counter shows 2.

### 4. Mount and unmount events

```dart
final provider = ModelProvider(
  CounterModel(),
  stateView: CounterView(),
  mountEvents: [LogViewOpenedEvent()],   // triggered in initState
  unmountEvents: [PersistStateEvent()],  // triggered in dispose
);
```

`LogViewOpenedEvent` and `PersistStateEvent` stand for your own `Event<CounterModel>` implementations. Use these hooks for the **view's** lifecycle, for example to log analytics when a screen opens or to persist state when it closes.

### 5. Async events

`updateModel` is synchronous. To handle asynchronous work, start it inside `updateModel` and trigger a follow-up event when it completes:

```dart
// 1. Model with loading and error state
class DataModel {
  bool isLoading = false;
  List<String>? items;
  String? error;
}

// 2. Result events
class DataLoadedEvent implements Event<DataModel> {
  final List<String> items;
  DataLoadedEvent(this.items);

  @override
  void updateModel(DataModel model, triggerEvent, triggerGlobalEvent) {
    model.items = items;
    model.isLoading = false;
  }
}

class DataLoadFailedEvent implements Event<DataModel> {
  final String message;
  DataLoadFailedEvent(this.message);

  @override
  void updateModel(DataModel model, triggerEvent, triggerGlobalEvent) {
    model.error = message;
    model.isLoading = false;
  }
}

// 3. Event that starts the asynchronous fetch
class FetchDataEvent implements Event<DataModel> {
  @override
  void updateModel(DataModel model, triggerEvent, triggerGlobalEvent) {
    model.isLoading = true;

    fetchRemoteItems() // your own Future<List<String>> function
        .then((items) => triggerEvent(DataLoadedEvent(items)))
        .catchError((err) => triggerEvent(DataLoadFailedEvent(err.toString())));
  }
}
```

### 6. Global events

```dart
// Reuses CounterModel from above

// 1. A global event that any module can emit
class CountReset extends GlobalEvent {}

// 2. An event of some module that emits it
class ResetEverythingEvent implements Event<SettingsModel> {
  @override
  void updateModel(SettingsModel model, triggerEvent, triggerGlobalEvent) {
    triggerGlobalEvent(CountReset());
  }
}

// 3. The counter module reacts by translating it into its own event
class ResetCountEvent implements Event<CounterModel> {
  @override
  void updateModel(CounterModel model, triggerEvent, triggerGlobalEvent) {
    model.count = 0;
  }
}

class CounterConsumer implements GlobalEventConsumer<CounterModel> {
  @override
  void processGlobalEvent(GlobalEvent globalEvent, triggerEvent) {
    if (globalEvent is CountReset) triggerEvent(ResetCountEvent());
  }
}

// 4. Register the consumer
final provider = ModelProvider(
  CounterModel(),
  stateView: CounterView(),
  globalEventConsumer: CounterConsumer(),
);
```

`SettingsModel` stands for the model of any other module in your app.

## Testing

Use the companion package [flutter_mvu_test](https://pub.dev/packages/flutter_mvu_test) to unit-test your models and events. It provides `TestModelController`, which lets you dispatch an event and `await` the resulting state:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_mvu_test: ^1.1.0
```

```dart
test('increment updates count', () async {
  final controller = TestModelController(CounterModel());

  await controller.dispatch(IncrementEvent());

  expect(controller.model.count, 1);
});
```

## License

Released under the [MIT License](LICENSE).
