# flutter-app-extension-bridge

Share state, queues and signals between a Flutter app and its Darwin App Extensions (WidgetKit widgets, interactive `AppIntents`, Live Activities, Share/Action extensions and `ControlWidget`) without `MethodChannel`s and without the locks that get a suspended app killed with `0xdead10cc`.

You declare an App Group schema once in Dart. The generator emits a typed Dart client and a matching Swift 6 package, so both sides read and write the same data with the same types.

> Status: `0.1.0`, not yet published to pub.dev. APIs may still change.

## Why

The usual ways to share data with an extension each have a catch:

- `UserDefaults(suiteName:)` has no atomic read-modify-write across processes, so a widget button and the app can overwrite each other's changes. Large values also push extensions toward their memory limit.
- SQLite WAL and `flock`/`fcntl` hold file locks, and iOS terminates an app that is suspended while holding a lock in a shared container (`0xdead10cc`).
- `NSFileCoordinator` adds a cross-process round trip to every read and write, and can still deadlock if a process is suspended mid-write.
- `MethodChannel` only works while the Flutter engine is running, which it often is not when a widget or intent fires.

This project uses Darwin's `<notify.h>` 64-bit state registers for change signals, a lock-free compare-and-swap store for state, and Maildir-style queues with APFS `clonefile(2)` for large attachments. The reasoning behind each choice is written up in the ADRs below.

## Packages

| Package | What it does |
|---|---|
| [`extension_bridge`](packages/extension_bridge) | Runtime: pure-Dart FFI notification bus, lock-free `@SharedState` store, `@SharedQueue` outbox, attachment cloning |
| [`extension_bridge_annotation`](packages/extension_bridge_annotation) | Zero-dependency annotations for declaring the schema |
| [`extension_bridge_generator`](packages/extension_bridge_generator) | Generates the Dart client and Swift 6 package; includes an Xcode project doctor and a Simulator inspector CLI |
| [`swift/ExtensionBridgeCore`](swift/ExtensionBridgeCore) | Swift side of the runtime, used by the generated package |

## Quick look

```dart
final store = AtomicStateStore<Map<String, Object?>>(
  key: 'now_playing',
  layout: layout,
  notificationBus: bus,
  notificationName: 'com.example.app.eb.state.now_playing',
  codec: codec,
);

// Lock-free read-modify-write, visible to the widget extension right away.
store.update((current) => {
  'title': 'Solar Sailer',
  'playCount': ((current?['playCount'] as int?) ?? 0) + 1,
});
```

A full runnable example is in [`packages/extension_bridge/example`](packages/extension_bridge/example/example.dart).

## Design docs

- [ADR-001: Why not `UserDefaults`, SQLite WAL or `NSFileCoordinator`](doc/architecture/ADR-001-why-not-userdefaults-or-nsfilecoordinator.md)
- [ADR-002: `<notify.h>` 64-bit state register protocol](doc/architecture/ADR-002-notifyd-64bit-state-register-protocol.md)
- [ADR-003: Lock-free CAS and crash recovery](doc/architecture/ADR-003-lock-free-occ-cas-and-crash-recovery.md)
- [ADR-004: Maildir queues and APFS `clonefile(2)`](doc/architecture/ADR-004-maildir-queues-and-apfs-clonefile.md)
- [Schema DSL reference](doc/reference/schema-dsl-reference.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
