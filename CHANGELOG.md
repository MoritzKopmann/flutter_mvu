## 1.2.1
- Fix: cancel global event subscription on `ModelController.dispose` to prevent callbacks after disposal
- Fix: guard `triggerEvent` and `notifyListeners` against use-after-dispose in `ModelController`
- Fix: prevent double-close in `BroadcastStream.dispose`
- Docs: clarify lifecycle ownership in `ModelProvider` external-controller constructor

## 1.2.0
- add `mountEvents` and `unmountEvents` parameters to `ModelProvider` for triggering events on view mount/unmount
- README: document the new lifecycle parameters and add a usage example

## 1.1.2
- README: fix import path (`mvu.dart` → `flutter_mvu.dart`)
- README: document `globalEventConsumer` parameter on `ModelController`
- README: add testing section referencing `flutter_mvu_test`

## 1.1.1
fix imports

## 1.1.0
replace outEvents with global Events

## 1.0.6
improve naming

## 1.0.5
more documentation

## 1.0.4
add initial events

## 1.0.3
reference test_package in README

## 1.0.2
Improve Event handling

## 1.0.1
Move TestController to seperate package

## 1.0.0
Initial release of mvu statemanagement, inspired by Elm-Architecture