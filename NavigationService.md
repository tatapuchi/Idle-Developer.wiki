NavigationService is a class that handles the navigation of views, it creates and performs setup on the viewmodels of a view, and navigates to said view.

This allows us to navigate around views from our ViewModels, allowing us to follow the `Command` pattern.

## Members

### Fields

---

It contains 3 fields:

- **`Lazy<INavigation> _navigation`**: A lazily initialized instance of `Xamarin.Forms.INavigation`. We have it lazily initialized as we want to defer object creation until `Application.Current.MainPage.Navigation` is no longer null, so that we actually have something to work with.  
This will be passed in through the constructor of `NavigationService`.

- **`INavigation Navigation`**: Set to _navigation.Value, this is the instance of `Xamarin.Forms.INavigation` that we use in this class to perform navigation, so that we don't have to go through the `Lazy<T>` wrapper (eg: `_navigation.Value.PopAsync();`)

- **`Dictionary<Type, Func<Page>> _pageFactories`**: This is a dictionary that maps a subtype of `ViewModelBase` to a `Func<Page>` delegate. Its purpose is to provide the correct `Xamarin.Forms.Page` provided a ViewModel.  
The `Func<Page>` delegate will contain setup logic for the view involving creation of the ViewModel and the setting of the BindingContext as well.

### Methods

---

- **`Register<TViewModel>(Func<Page> pageFactory)`**: This method is used to add into the `_pageFactories` dictionary.  
It adds a `Func<Page>` delegate as the value of the `TViewModel` key.

- **`GetPage<TViewModel>()`**: This method returns an instance of Xamarin.Forms.Page.  
It gets the corresponding `Func<Page>` delegate to the `TViewModel` key. It then invokes the delegate and returns the resulting `Page` instance.

- **`PushAsync<TViewModel>(bool animated)`**: This method navigates to a new page and returns a `Task<TViewModel>`.
It calls `GetPage<TViewModel>()` to get the page to navigate to, does so, and returns the bindingcontext of said page.

- **`PushModalAsync<TViewModel>(bool animated)`**: Modal version of `PushAsync<TViewModel>(bool animated)`.

- **`PopAsync(bool animated)`**: Simply calls `PopAsync()` under the hood.

- **`PopModalAsync(bool animated)`**: Simply calls `PopModalAsync()` under the hood.

- **`PopToRootAsync(bool animated)`**: Simply calls `PopToRootAsync()` under the hood.