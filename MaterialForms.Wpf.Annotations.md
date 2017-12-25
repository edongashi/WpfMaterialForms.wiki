## `ActionAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.ActionAttribute
    : FormContentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ActionName |  | 
| `Object` | ClosesDialog |  | 
| `String` | Content |  | 
| `Object` | Icon |  | 
| `Boolean` | IsCancel |  | 
| `Boolean` | IsDefault |  | 
| `Object` | IsEnabled |  | 
| `Object` | IsReset |  | 
| `Object` | Parameter |  | 
| `Object` | Validates |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 


## `BindingAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.BindingAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ConversionErrorMessage |  | 
| `String` | ConverterCulture |  | 
| `Int32` | Delay |  | 
| `String` | StringFormat |  | 
| `UpdateSourceTrigger` | UpdateSourceTrigger |  | 
| `Boolean` | ValidatesOnDataErrors |  | 
| `Boolean` | ValidatesOnExceptions |  | 
| `Boolean` | ValidatesOnNotifyDataErrors |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Apply(`BindingOptions` bindingOptions) |  | 


## `BreakAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.BreakAttribute
    : FormContentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Height |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 


## `CardAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.CardAttribute
    : FormContentAttribute, _Attribute

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 


## `DefaultFields`

```csharp
public enum MaterialForms.Wpf.Annotations.DefaultFields
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | AllExcludingReadonly |  | 
| `1` | AllIncludingReadonly |  | 
| `2` | None |  | 


## `DividerAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.DividerAttribute
    : FormContentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | HasMargin |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 


## `EnumDisplayAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.EnumDisplayAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 


## `FieldAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.FieldAttribute
    : Attribute, _Attribute

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HasName |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Column |  | 
| `Int32` | ColumnSpan |  | 
| `Object` | DefaultValue |  | 
| `Object` | Icon |  | 
| `Object` | IsReadOnly |  | 
| `Object` | IsVisible |  | 
| `String` | Name |  | 
| `Int32` | Position |  | 
| `String` | Row |  | 
| `String` | ToolTip |  | 


## `FieldIgnoreAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.FieldIgnoreAttribute
    : Attribute, _Attribute

```

## `FormAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.FormAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double[]` | Grid |  | 
| `DefaultFields` | Mode |  | 


## `FormContentAttribute`

```csharp
public abstract class MaterialForms.Wpf.Annotations.FormContentAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | InsertAfter |  | 
| `Object` | IsVisible |  | 
| `Position` | LinePosition |  | 
| `Int32` | Position |  | 
| `Int32` | RowSpan |  | 
| `Boolean` | ShareLine |  | 
| `Boolean` | StartsNewRow |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 
| `FormElement` | GetElement() |  | 
| `void` | InitializeElement(`FormElement` element) |  | 


## `HeadingAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.HeadingAttribute
    : TextElementAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Icon |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 


## `Must`

```csharp
public enum MaterialForms.Wpf.Annotations.Must
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | BeEqualTo |  | 
| `1` | NotBeEqualTo |  | 
| `2` | BeGreaterThan |  | 
| `3` | BeGreaterThanOrEqualTo |  | 
| `4` | BeLessThan |  | 
| `5` | BeLessThanOrEqualTo |  | 
| `6` | BeEmpty |  | 
| `7` | NotBeEmpty |  | 
| `8` | BeTrue |  | 
| `9` | BeFalse |  | 
| `10` | BeNull |  | 
| `11` | NotBeNull |  | 
| `12` | ExistIn |  | 
| `13` | NotExistIn |  | 
| `14` | MatchPattern |  | 
| `15` | NotMatchPattern |  | 
| `16` | SatisfyMethod |  | 
| `17` | SatisfyContextMethod |  | 


## `ReplaceAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.ReplaceAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Pattern |  | 
| `Int32` | Position |  | 
| `Object` | RegexOptions |  | 
| `String` | Replacement |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RegexReplacement` | GetReplacement() |  | 


## `ResourceAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.ResourceAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 
| `Object` | Value |  | 


## `SelectFromAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.SelectFromAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DisplayPath |  | 
| `Object` | ItemsSource |  | 
| `String` | ItemStringFormat |  | 
| `Object` | SelectionType |  | 
| `String` | ValuePath |  | 


## `SelectionType`

```csharp
public enum MaterialForms.Wpf.Annotations.SelectionType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | ComboBox |  | 
| `1` | ComboBoxEditable |  | 
| `2` | RadioButtons |  | 


## `TextAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.TextAttribute
    : TextElementAttribute, _Attribute

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 


## `TextElementAttribute`

```csharp
public abstract class MaterialForms.Wpf.Annotations.TextElementAttribute
    : FormContentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | IconPadding |  | 
| `String` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | InitializeElement(`FormElement` element) |  | 


## `TitleAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.TitleAttribute
    : TextElementAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Icon |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FormElement` | CreateElement() |  | 


## `ValidationAction`

```csharp
public enum MaterialForms.Wpf.Annotations.ValidationAction
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | DoNothing |  | 
| `1` | ValidateField |  | 
| `2` | ClearErrors |  | 


## `ValueAttribute`

```csharp
public class MaterialForms.Wpf.Annotations.ValueAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Argument |  | 
| `ValidationAction` | ArgumentUpdatedAction |  | 
| `Must` | Condition |  | 
| `String` | Converter |  | 
| `Boolean` | HasValue |  | 
| `String` | Message |  | 
| `Boolean` | StrictValidation |  | 
| `Boolean` | ValidatesOnTargetUpdated |  | 
| `Object` | When |  | 


