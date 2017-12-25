## `BindingProvider`

```csharp
public abstract class MaterialForms.Wpf.Fields.BindingProvider
    : Control, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IResourceContext` | Context |  | 
| `IDictionary<String, IValueProvider>` | FieldResources |  | 
| `IDictionary<String, IValueProvider>` | FormResources |  | 
| `BindingProxy` | Item |  | 
| `Boolean` | ThrowOnNotFound |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | BindingCreated(`BindingExpressionBase` expression, `String` resource) |  | 
| `Object` | ProvideValue(`String` name) |  | 


## `DataFormField`

```csharp
public abstract class MaterialForms.Wpf.Fields.DataFormField
    : FormField

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `BindingOptions` | BindingOptions |  | 
| `Boolean` | CreateBinding |  | 
| `IValueProvider` | DefaultValue |  | 
| `Boolean` | IsDirectBinding |  | 
| `IValueProvider` | IsReadOnly |  | 
| `Type` | PropertyType |  | 
| `IValueProvider` | SelectOnFocus |  | 
| `List<IValidatorProvider>` | Validators |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Freeze() |  | 
| `Object` | GetDefaultValue(`IResourceContext` context) |  | 


## `FormBindingExtension`

```csharp
public class MaterialForms.Wpf.Fields.FormBindingExtension
    : MarkupExtension

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Converter |  | 
| `String` | Name |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | ProvideValue(`IServiceProvider` serviceProvider) |  | 


## `FormDefinition`

```csharp
public class MaterialForms.Wpf.Fields.FormDefinition
    : IFormDefinition

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<FormRow>` | FormRows |  | 
| `Double[]` | Grid |  | 
| `Type` | ModelType |  | 
| `IDictionary<String, IValueProvider>` | Resources |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | CreateInstance(`IResourceContext` context) |  | 
| `void` | Freeze() |  | 


## `FormElement`

```csharp
public abstract class MaterialForms.Wpf.Fields.FormElement

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | IsVisible |  | 
| `Position` | LinePosition |  | 
| `IDictionary<String, IValueProvider>` | Resources |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBindingProvider` | CreateBindingProvider(`IResourceContext` context, `IDictionary<String, IValueProvider>` formResources) |  | 
| `void` | Freeze() |  | 


## `FormElementContainer`

```csharp
public class MaterialForms.Wpf.Fields.FormElementContainer

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Column |  | 
| `Int32` | ColumnSpan |  | 
| `List<FormElement>` | Elements |  | 


## `FormElementsAlignment`

```csharp
public enum MaterialForms.Wpf.Fields.FormElementsAlignment
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Stretch |  | 
| `1` | Left |  | 
| `2` | Right |  | 


## `FormField`

```csharp
public abstract class MaterialForms.Wpf.Fields.FormField
    : FormElement

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | Icon |  | 
| `String` | Key |  | 
| `IValueProvider` | Name |  | 
| `IValueProvider` | ToolTip |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Freeze() |  | 


## `FormRow`

```csharp
public class MaterialForms.Wpf.Fields.FormRow

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<FormElementContainer>` | Elements |  | 
| `Int32` | RowSpan |  | 
| `Boolean` | StartsNewRow |  | 


## `IBindingProvider`

```csharp
public interface MaterialForms.Wpf.Fields.IBindingProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `BindingProxy` | Item |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | BindingCreated(`BindingExpressionBase` expression, `String` resource) |  | 
| `Object` | ProvideValue(`String` name) |  | 


## `IDataBindingProvider`

```csharp
public interface MaterialForms.Wpf.Fields.IDataBindingProvider
    : IBindingProvider

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ClearBindings() |  | 
| `IEnumerable<BindingExpressionBase>` | GetBindings() |  | 


## `IFormDefinition`

```csharp
public interface MaterialForms.Wpf.Fields.IFormDefinition

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<FormRow>` | FormRows |  | 
| `Double[]` | Grid |  | 
| `Type` | ModelType |  | 
| `IDictionary<String, IValueProvider>` | Resources |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | CreateInstance(`IResourceContext` context) |  | 


## `RegexReplacement`

```csharp
public class MaterialForms.Wpf.Fields.RegexReplacement

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueProvider` | Pattern |  | 
| `IValueProvider` | RegexOptions |  | 
| `IValueProvider` | Replacement |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `CompiledRegexReplacement` | Compile(`IResourceContext` context) |  | 


## `ReplacementPipe`

```csharp
public class MaterialForms.Wpf.Fields.ReplacementPipe

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Func<String, CultureInfo, Object>` | CreateDeserializer(`IResourceContext` context) |  | 


## `StringTypeConverter`

```csharp
public class MaterialForms.Wpf.Fields.StringTypeConverter
    : IValueConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Convert(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) |  | 
| `Object` | ConvertBack(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) |  | 


## `ValueBindingProvider`

```csharp
public class MaterialForms.Wpf.Fields.ValueBindingProvider
    : BindingProvider, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IBindingProvider, IDataBindingProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `BindingExpressionBase` | CurrentBindingExpression |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | BindingCreated(`BindingExpressionBase` expression, `String` resource) |  | 
| `void` | ClearBindings() |  | 
| `IEnumerable<BindingExpressionBase>` | GetBindings() |  | 


