# ViewModels

The ViewModels/ directory contains the user interface's logic and state management layer, following the MVVM (Model-View-ViewModel) design pattern.

Each ViewModel exposes data and commands to its corresponding View and bridges UI and business logic. ViewModels are:
- UI-agnostic
- Bindable via Avalonia’s {Binding ...} syntax
- Designed for separation of concerns
- Reactive-friendly (optional)

# What Is a `ViewModel`?

A ViewModel is a C# class that exposes properties and commands the View can bind to. ViewModels in this project usually inherit from a shared BaseViewModel and are structured to support:
- Property change notification
- View-to-model communication
- Reactive or command-driven logic

# Features

- Implements INotifyPropertyChanged via BaseViewModel
- Supports observable bindings to View
- Can hold navigation, form state, user input, or application logic
- Testable without UI dependencies

**Note**: All ViewModels should inherit from BaseViewModel. This enables automatic UI updates when bound properties change.

#Example: MainViewModel.cs

```cs
public class MainViewModel : BaseViewModel
{
    private string _title = StringResources.get("window_title");

    public string Title
    {
        get => _title;
        set
        {
            _title = value;
            OnPropertyChanged();
        }
    }
}
```

# Bind to the View

```xml
<Window x:DataType="vm:MainViewModel"
        Title="{Binding Title}">
```

This auto-wires views to their logic.

# Best Practices

- Keep ViewModels clean, reactive, and UI-independent
- Bind to resources using ResourceLoader.get(...) instead of hardcoding
- Expose only what the View needs
- Use commands for actions (ICommand or ReactiveCommand)
- Write unit tests for ViewModels in isolation