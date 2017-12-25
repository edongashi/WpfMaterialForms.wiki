## `BooleanSchema`

```csharp
public class MaterialForms.BooleanSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `Boolean` | IsCheckBox |  | 
| `Boolean` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `CaptionSchema`

```csharp
public class MaterialForms.CaptionSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 


## `ColorAssist`

```csharp
public class MaterialForms.ColorAssist

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | DisabledOpacityProperty |  | 
| `DependencyProperty` | ForegroundProperty |  | 
| `DependencyProperty` | OpacityProperty |  | 


## `CommandArgs`

```csharp
public class MaterialForms.CommandArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MaterialForm` | CommandForm |  | 
| `CommandSchema` | Sender |  | 
| `Session` | Session |  | 


## `CommandSchema`

```csharp
public class MaterialForms.CommandSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Action<CommandArgs>` | Callback |  | 
| `ICommand` | Command |  | 
| `String` | CommandHint |  | 
| `MaterialForm` | Form |  | 
| `Boolean` | HoldsValue |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 


## `DateSchema`

```csharp
public class MaterialForms.DateSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `Nullable<DateTime>` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `DelegateCommand`

```csharp
public class MaterialForms.DelegateCommand
    : ICommand

```

Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler` | CanExecuteChanged |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanExecute(`Object` parameter) |  | 
| `void` | Execute(`Object` parameter) |  | 
| `void` | RaiseCanExecuteChanged() |  | 


## `DialogActionListener`

```csharp
public class MaterialForms.DialogActionListener

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | ActionPerformed |  | 


## `DialogFactory`

```csharp
public static class MaterialForms.DialogFactory

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `MaterialDialog` | Alert(`String` message) |  | 
| `MaterialDialog` | Alert(`String` message, `String` title) |  | 
| `MaterialDialog` | Alert(`String` message, `String` title, `String` action) |  | 
| `MaterialDialog` | FromSingleSchema(`SchemaBase` schema) |  | 
| `MaterialDialog` | FromSingleSchema(`String` message, `SchemaBase` schema) |  | 
| `MaterialDialog` | FromSingleSchema(`String` message, `String` title, `SchemaBase` schema) |  | 
| `MaterialDialog` | FromSingleSchema(`String` message, `String` title, `String` positiveAction, `SchemaBase` schema) |  | 
| `MaterialDialog` | FromSingleSchema(`String` message, `String` title, `String` positiveAction, `String` negativeAction, `SchemaBase` schema) |  | 
| `MaterialDialog` | Prompt(`String` message) |  | 
| `MaterialDialog` | Prompt(`String` message, `String` title) |  | 
| `MaterialDialog` | Prompt(`String` message, `String` title, `String` positiveAction) |  | 
| `MaterialDialog` | Prompt(`String` message, `String` title, `String` positiveAction, `String` negativeAction) |  | 


## `DialogSession`

```csharp
public class MaterialForms.DialogSession
    : Session

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MaterialDialog` | Dialog |  | 
| `Task<Nullable<Boolean>>` | Task |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Close(`Nullable<Boolean>` result) |  | 
| `DialogSession` | Show() |  | 


## `DialogTheme`

```csharp
public enum MaterialForms.DialogTheme
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Inherit |  | 
| `1` | Light |  | 
| `2` | Dark |  | 


## `DispatcherOption`

```csharp
public enum MaterialForms.DispatcherOption
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | CurrentThread |  | 
| `1` | CurrentApplication |  | 
| `2` | Custom |  | 


## `IntegerSchema`

```csharp
public class MaterialForms.IntegerSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Required |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GreaterThanMaximumMessage |  | 
| `Boolean` | HoldsValue |  | 
| `String` | LessThanMinimumMessage |  | 
| `Int32` | MaxValue |  | 
| `Int32` | MinValue |  | 
| `String` | RequiredMessage |  | 
| `Nullable<Int32>` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `Boolean` | OnValidation() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `IViewProvider`

```csharp
public interface MaterialForms.IViewProvider
    : INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | View |  | 


## `KeyValueSchema`

```csharp
public class MaterialForms.KeyValueSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `String` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `MaterialApplication`

```csharp
public static class MaterialForms.MaterialApplication

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dispatcher` | CustomDispatcher |  | 
| `DispatcherOption` | DefaultDispatcher |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CheckDispatcherAccess() |  | 
| `Boolean` | CheckDispatcherAccess(`DispatcherOption` dispatcherOption) |  | 
| `void` | CreateApplication() |  | 
| `Dispatcher` | GetCustomDispatcher() |  | 
| `Dispatcher` | GetDispatcher(`DispatcherOption` dispatcherOption) |  | 
| `void` | LoadMaterialDesign(`Application` application) |  | 
| `void` | RunDispatcher() |  | 
| `void` | SetDefaultDispatcher(`DispatcherOption` dispatcherOption) |  | 
| `void` | ShutDownApplication() |  | 
| `void` | ShutDownCustomDispatcher() |  | 


## `MaterialDialog`

```csharp
public class MaterialForms.MaterialDialog
    : IViewProvider, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AuxiliaryAction |  | 
| `MaterialForm` | Form |  | 
| `String` | Message |  | 
| `String` | NegativeAction |  | 
| `FormActionCallback` | OnAuxiliaryAction |  | 
| `FormActionCallback` | OnNegativeAction |  | 
| `FormActionCallback` | OnPositiveAction |  | 
| `String` | PositiveAction |  | 
| `Boolean` | ShowsProgressOnPositiveAction |  | 
| `DialogTheme` | Theme |  | 
| `String` | Title |  | 
| `Boolean` | ValidatesOnPositiveAction |  | 
| `UserControl` | View |  | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `PropertyChangedEventHandler` | PropertyChanged |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnPropertyChanged(`String` propertyName = null) |  | 
| `Task<Nullable<Boolean>>` | Show(`String` dialogIdentifier) |  | 
| `Task<Nullable<Boolean>>` | Show(`String` dialogIdentifier, `Double` width) |  | 
| `DialogSession` | ShowTracked(`String` dialogIdentifier) |  | 
| `DialogSession` | ShowTracked(`String` dialogIdentifier, `Double` width) |  | 
| `Boolean` | Validate() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DialogTheme` | DefaultDialogTheme |  | 


## `MaterialForm`

```csharp
public class MaterialForms.MaterialForm
    : ObservableCollection<SchemaBase>, IList<SchemaBase>, ICollection<SchemaBase>, IEnumerable<SchemaBase>, IEnumerable, IList, ICollection, IReadOnlyList<SchemaBase>, IReadOnlyCollection<SchemaBase>, INotifyCollectionChanged, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | FocusedSchema |  | 
| `Object` | Item |  | 
| `UserControl` | View |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Bind() |  | 
| `T` | Bind(`T` instance) |  | 
| `SchemaBase` | GetSchema(`String` key) |  | 
| `Dictionary<String, Object>` | GetValuesDictionary() |  | 
| `Dictionary<String, Object>` | GetValuesDictionaryFromNames() |  | 
| `Object` | GetValuesDynamic() |  | 
| `List<Object>` | GetValuesList() |  | 
| `Boolean` | Validate() |  | 
| `IEnumerable<SchemaBase>` | ValidKeySchemas() |  | 


## `MaterialWindow`

```csharp
public class MaterialForms.MaterialWindow
    : INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanResize |  | 
| `MaterialDialog` | Dialog |  | 
| `Double` | Height |  | 
| `Boolean` | ShowCloseButton |  | 
| `Boolean` | ShowMaxRestoreButton |  | 
| `Boolean` | ShowMinButton |  | 
| `String` | Title |  | 
| `Double` | Width |  | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `PropertyChangedEventHandler` | PropertyChanged |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnPropertyChanged(`String` propertyName = null) |  | 
| `Task<Nullable<Boolean>>` | Show() |  | 
| `Task<Nullable<Boolean>>` | Show(`DispatcherOption` dispatcherOption) |  | 
| `WindowSession` | ShowTracked() |  | 
| `WindowSession` | ShowTracked(`DispatcherOption` dispatcherOption) |  | 


## `MultiSchema`

```csharp
public class MaterialForms.MultiSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `IEnumerable<Double>` | RelativeColumnWidths |  | 
| `SchemaBase[]` | Schemas |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `MaterialForm` | GetForm() |  | 
| `Object` | GetValue() |  | 
| `Boolean` | OnValidation() |  | 


## `NumberRangeSchema`

```csharp
public class MaterialForms.NumberRangeSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `Int32` | MaxValue |  | 
| `Int32` | MinValue |  | 
| `Int32` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `PasswordHelpers`

```csharp
public static class MaterialForms.PasswordHelpers

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ConvertToUnsecureString(`SecureString` securePassword) |  | 


## `PasswordSchema`

```csharp
public class MaterialForms.PasswordSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `SecureString` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 


## `ProgressSchema`

```csharp
public class MaterialForms.ProgressSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `Boolean` | IsIndeterminate |  | 
| `Int32` | Maximum |  | 
| `Double` | Progress |  | 
| `Boolean` | ShowAbsolute |  | 
| `Boolean` | ShowPercentage |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `SchemaBase`

```csharp
public abstract class MaterialForms.SchemaBase
    : IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Error |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Description |  | 
| `Boolean` | HasErrors |  | 
| `Boolean` | HasNoError |  | 
| `Boolean` | HoldsValue |  | 
| `PackIconKind` | IconKind |  | 
| `Visibility` | IconVisibility |  | 
| `String` | Key |  | 
| `String` | Name |  | 
| `Boolean` | ValidatesOnValueChanged |  | 
| `UserControl` | View |  | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<DataErrorsChangedEventArgs>` | ErrorsChanged |  | 
| `PropertyChangedEventHandler` | PropertyChanged |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `IEnumerable` | GetErrors(`String` propertyName) |  | 
| `Object` | GetValue() |  | 
| `void` | Invalidate(`String` message) |  | 
| `Boolean` | IsValid() |  | 
| `void` | OnErrorsChanged(`String` propertyName) |  | 
| `void` | OnPropertyChanged(`String` propertyName = null) |  | 
| `Boolean` | OnValidation() |  | 
| `void` | SetValue(`Object` obj) |  | 
| `Boolean` | Validate() |  | 


## `SelectionSchema`

```csharp
public class MaterialForms.SelectionSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `Boolean` | IsEditable |  | 
| `ObservableCollection<Object>` | Items |  | 
| `Object` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `Session`

```csharp
public abstract class MaterialForms.Session

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MaterialDialog` | Dialog |  | 
| `Int32` | Id |  | 
| `Object` | Item |  | 
| `Task<Nullable<Boolean>>` | Task |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Close(`Nullable<Boolean>` result) |  | 
| `void` | Invalidate(`String` key, `String` message) |  | 
| `void` | Lock() |  | 
| `void` | Unlock() |  | 


## `SessionAssist`

```csharp
public static class MaterialForms.SessionAssist

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | HostingSessionProperty |  | 


## `SingleFileSchema`

```csharp
public class MaterialForms.SingleFileSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Filter |  | 
| `Boolean` | HoldsValue |  | 
| `ValidationCallback<String>` | Validation |  | 
| `String` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `Boolean` | OnValidation() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `StringSchema`

```csharp
public class MaterialForms.StringSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `Boolean` | IsMultiLine |  | 
| `Boolean` | IsReadOnly |  | 
| `ValidationCallback<String>` | Validation |  | 
| `String` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `Boolean` | OnValidation() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `TimeSchema`

```csharp
public class MaterialForms.TimeSchema
    : SchemaBase, IViewProvider, INotifyPropertyChanged, INotifyDataErrorInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HoldsValue |  | 
| `Boolean` | Is24Hours |  | 
| `String` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UserControl` | CreateView() |  | 
| `Object` | GetValue() |  | 
| `void` | SetValue(`Object` obj) |  | 


## `Validators`

```csharp
public static class MaterialForms.Validators

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | IsNotEmpty(`String` value) |  | 
| `String` | OptionalFile(`String` value) |  | 
| `String` | RequiredFile(`String` value) |  | 


## `WindowFactory`

```csharp
public static class MaterialForms.WindowFactory

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `MaterialWindow` | Alert(`String` message) |  | 
| `MaterialWindow` | Alert(`String` message, `String` title) |  | 
| `MaterialWindow` | Alert(`String` message, `String` title, `String` action) |  | 
| `MaterialWindow` | FromSingleSchema(`SchemaBase` schema) |  | 
| `MaterialWindow` | FromSingleSchema(`String` message, `SchemaBase` schema) |  | 
| `MaterialWindow` | FromSingleSchema(`String` message, `String` title, `SchemaBase` schema) |  | 
| `MaterialWindow` | FromSingleSchema(`String` message, `String` title, `String` positiveAction, `SchemaBase` schema) |  | 
| `MaterialWindow` | FromSingleSchema(`String` message, `String` title, `String` positiveAction, `String` negativeAction, `SchemaBase` schema) |  | 
| `MaterialWindow` | Prompt(`String` message) |  | 
| `MaterialWindow` | Prompt(`String` message, `String` title) |  | 
| `MaterialWindow` | Prompt(`String` message, `String` title, `String` positiveAction) |  | 
| `MaterialWindow` | Prompt(`String` message, `String` title, `String` positiveAction, `String` negativeAction) |  | 


## `WindowSession`

```csharp
public class MaterialForms.WindowSession
    : Session

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MaterialDialog` | Dialog |  | 
| `String` | DialogIdentifier |  | 
| `Boolean` | IsClosed |  | 
| `Boolean` | IsLoaded |  | 
| `Task<Nullable<Boolean>>` | Task |  | 
| `MaterialWindow` | Window |  | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler` | Loaded |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | Alert(`String` message) |  | 
| `Task` | Alert(`String` message, `String` title) |  | 
| `Task` | Alert(`String` message, `String` title, `String` action) |  | 
| `void` | Close(`Nullable<Boolean>` result) |  | 
| `Task<Nullable<Boolean>>` | Prompt(`String` message) |  | 
| `Task<Nullable<Boolean>>` | Prompt(`String` message, `String` title) |  | 
| `Task<Nullable<Boolean>>` | Prompt(`String` message, `String` title, `String` positiveAction) |  | 
| `Task<Nullable<Boolean>>` | Prompt(`String` message, `String` title, `String` positiveAction, `String` negativeAction) |  | 
| `WindowSession` | Show() |  | 
| `Task<Nullable<Boolean>>` | ShowDialog(`MaterialDialog` dialog) |  | 
| `Task<Nullable<Boolean>>` | ShowDialog(`MaterialDialog` dialog, `Double` dialogWidth) |  | 
| `DialogSession` | ShowDialogTracked(`MaterialDialog` dialog) |  | 
| `DialogSession` | ShowDialogTracked(`MaterialDialog` dialog, `Double` dialogWidth) |  | 


