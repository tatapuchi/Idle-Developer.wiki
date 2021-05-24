NavigationService is a class that handles the navigation of views, it creates and performs setup on the viewmodels of a view, and navigates to said view.

## Members

It contains 3 fields:

- **`Lazy<INavigation> _navigation`**:

- **`Lazy<INavigation> Navigation`**:

- **`Dictionary<Type, Func<Page>> _pageFactories`**:

register -> adds to dictionary

getpage -> returns page