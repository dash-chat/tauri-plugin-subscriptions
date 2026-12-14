# tauri-plugin-subscriptions

Stream values from Rust to the frontend of a Tauri 2 app, with the backend work
cancelled when the frontend stops listening.

Tauri never tells Rust that a page stopped listening to a `Channel`, and it
leaves a reloaded page's resources in place. This plugin ties each stream to a
webview resource: the frontend closes it when it unsubscribes, and the plugin
clears the webview's resources when a page starts loading.

## Install

Not published to crates.io or npm; depend on the git repository, pinned to a
commit.

```toml
[dependencies]
tauri-plugin-subscriptions = { git = "https://github.com/dash-chat/tauri-plugin-subscriptions", rev = "<commit>" }
futures = "0.3" # for the `Stream` trait in signatures
```

The `#[subscription]` macro is re-exported as
`tauri_plugin_subscriptions::subscription`, so there is no need to depend on
`tauri-plugin-subscriptions-macros` directly. Its expansion refers to
`::tauri` and `::tauri_plugin_subscriptions`, so the crate using it must depend
on both. Streams are forwarded on a task started with `tokio::spawn`, which
needs a Tokio runtime: Tauri's async commands run on one.

```sh
pnpm add github:dash-chat/tauri-plugin-subscriptions#<commit>
```

`signalium` `^3` is a peer dependency. `dist/` is not committed: it is built by
the package's `prepare` script on install. pnpm ≥ 10 skips dependency build
scripts unless allowed, so allow this one, e.g. in `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  tauri-plugin-subscriptions@https://codeload.github.com/dash-chat/tauri-plugin-subscriptions/tar.gz/<commit>: true
```

## Rust

```rust
tauri::Builder::default().plugin(tauri_plugin_subscriptions::init())
```

A `#[subscription]` function returns a stream and becomes a Tauri command:

```rust
use futures::Stream;
use tauri::State;
use tauri_plugin_subscriptions::subscription;
use tokio::sync::watch;
use tokio_stream::wrappers::WatchStream; // tokio-stream with the "sync" feature

pub struct Battery {
    pub level: watch::Sender<u8>,
}

#[subscription]
pub fn battery_level(battery: State<'_, Battery>) -> impl Stream<Item = u8> {
    WatchStream::new(battery.level.subscribe())
}
```

Register it with `tauri::generate_handler![battery_level]` like any other
command.

### What the macro generates

The function body is moved to a private `<name>_stream` function, and `<name>`
becomes:

```rust
#[tauri::command]
pub async fn battery_level(
    battery: State<'_, Battery>,
    on_event: Subscriber<u8, tauri::Wry>,
) -> Result<tauri::ResourceId, String>
```

- The command is always `async`, whether or not the function is.
- It takes an extra `on_event` argument, the channel the frontend passes as
  `onEvent`, so a subscription can't have an argument of that name.
- It returns the subscription's resource id, which the frontend closes to
  cancel it. The stream is dropped when that resource is closed, when the page
  reloads, or when the stream ends.
- The runtime is fixed to `tauri::Wry`.

### Fallible and async setup

The function may be `async`, and may return
`Result<impl Stream<Item = T>, E>`. An `Err` fails the command with `E`
(which must be `Serialize`, as for any command), and the frontend's value
rejects with it.

```rust
#[subscription]
async fn subscribe_to_network(app: AppHandle) -> Result<impl Stream<Item = WifiNetwork>, Error> {
    let network = app.state::<Wifi<Wry>>().watch_network().await?;
    Ok(WatchStream::new(network))
}
```

Constraints, checked by the macro or the compiler:

- Arguments are plain names (no patterns) and there is no `self`.
- The return type is written literally as `impl Stream<Item = T>` or
  `Result<impl Stream<Item = T>, E>` (any path ending in `Stream` / `Result`);
  aliases are not recognised.
- `T: Serialize + Clone + Send + Sync + 'static`, and the stream is
  `Send + 'static`: it can't borrow from the arguments, so clone what it needs
  out of `State`.
- Arguments Tauri injects (`State`, `AppHandle`, `Window`, ...) pass through
  unchanged; the others come from the frontend's `args`.

### In a plugin

A plugin registers `#[subscription]` commands in its own
`invoke_handler(tauri::generate_handler![...])`. Because the generated command
uses `tauri::Wry`, the plugin must be a `TauriPlugin<Wry>`. The frontend
subscribes as `'plugin:<name>|<command>'`, and the plugin must define
permissions for those commands like any other. The app still registers
`tauri_plugin_subscriptions::init()` for the reload cleanup.

### Manual use

`Subscriber<T, R>` can be taken as a command argument directly (named
`on_event`); `subscriber.subscribe(stream)` starts forwarding and returns the
`ResourceId` to hand back to the frontend. Call it from an async command, as
it spawns on the Tokio runtime.

### Page reloads

`init()` replaces the webview's whole `ResourceTable` with an empty one on
every `PageLoadEvent::Started` (any page load in that webview, including
reloads). This drops every resource of that webview, not only subscriptions,
including those other plugins added.

## JavaScript

```ts
import { subscribe } from 'tauri-plugin-subscriptions';

const level = subscribe<number>('battery_level'); // signalium ReactivePromise
const network = subscribe<WifiNetwork>('plugin:wifi|subscribe_to_network');
```

`subscribe(command, args = {})` passes `args` to the command alongside
`onEvent`. Calls with the same command and structurally equal arguments share
one subscription. It opens while something reads the reactive value and closes
in the backend once nothing does. The value is pending until the first item
arrives, then holds the latest one; it rejects with the command's error if the
subscription can't be set up.

## Permissions

The plugin defines no permissions of its own. Unsubscribing closes a resource,
which needs `core:resources:allow-close` (included in `core:default`).

## License

MIT, see [LICENSE](LICENSE).
