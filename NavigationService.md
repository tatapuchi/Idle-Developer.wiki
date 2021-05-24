NavigationService is a class that handles the navigation of views, it creates and performs setup on the viewmodels of a view, and navigates to said view.

## Members

### Fields

---

It contains 3 fields:

- **`Lazy<INavigation> _navigation`**:

- **`Lazy<INavigation> Navigation`**:

- **`Dictionary<Type, Func<Page>> _pageFactories`**:

### Methods

---

- **`Register<TViewModel>(Func<Page> pageFactory)`**: This method is used to add into the `_pageFactories` dictionary.  
It adds a `Func<Page>` delegate as the value of the `TViewModel` key.

- **`GetPage<TViewModel>()`**: This method returns an instance of Xamarin.Forms.Page.  
It gets the corresponding `Func<Page>` delegate to the `TViewModel` key. It then invokes the delegate and returns the resulting `Page` instance.