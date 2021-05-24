NavigationService is a class that handles the navigation of views, it creates and performs setup on the viewmodels of a view, and navigates to said view.

It contains 2 fields:

- **`Lazy<INavigation> _navigation`**:

- **`Dictionary<Type, Func<Page>> _pageFactories`**: