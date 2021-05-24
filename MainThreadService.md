Wrapper service for `Xamarin.Forms.MainThread` static methods, meant to be injected into the ViewModel assembly so that we can dispatch onto the MainThread from the `Idle.Logic` assembly.

## Members

### Fields

---

- **`bool IsMainThread`**: Wraps `Xamarin.Essentials.MainThread.IsMainThread`.

### Methods

---

- **`GetMainThreadSynchronizationContextAsync()`**: Wraps `Xamarin.Essentials.MainThread.GetMainThreadSynchronizationContextAsync()`

- **``BeginInvokeOnMainThread(Action action)`**: Wraps `Xamarin.Essentials.MainThread.BeginInvokeOnMainThread()`

- **`InvokeOnMainThreadAsync(Action action)`** Wraps `Xamarin.Essentials.MainThread.InvokeOnMainThreadAsync()`

- **`InvokeOnMainThreadAsync(Func<Task> funcTask)`**: Wraps `Xamarin.Essentials.MainThread.InvokeOnMainThreadAsync()`

- **`InvokeOnMainThreadAsync<T>(Func<T> func)`**: Wraps `Xamarin.Essentials.MainThread.InvokeOnMainThreadAsync()`

- **`InvokeOnMainThreadAsync<T>(Func<Task<T>> funcTask)`**: Wraps `Xamarin.Essentials.MainThread.InvokeOnMainThreadAsync()`


