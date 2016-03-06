| Class | Type | Description |
| --- | --- | --- |
| [`IProblem`] (#iproblem) | `interface` | General problem behavior. |
| [`Problem`] (#problem) | `abstract class` | General problem behavior with common methods implementation. |
| [`ProblemDataItem`] (#problemdataitem) | `class` | Describes problem input data item. |
| [`ProblemDataItemType`] (#problemdataitemtype) | `enum` | Describes the type of the problem input data item. |
| [`ProblemResult`] (#problemresult) | `class` | Describes the result of problem solution. |
| [`ProblemResultType`] (#problemresulttype) | `enum` | Describes the type of result of problem solution. |

***

### `IProblem`

Defines general problem behavior. MathProblemSolver works with all problems using this interface. Interface signature:

```c#
public interface IProblem
```

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Name` | `string` | Problem name. |
| `Equation` | `string` | Problem equation written in LaTeX. |
| `InputData` | `List<ProblemDataItem>` | Stores input data for problem. It is used to render visual representation of the problem. |
| `Result` | `ProblemResult` | Stores the result of calculating the problem. |
| `IsInputDataSet` | `bool` | `true` if the user set InputData and `false` if not. |
| `IsExecuted` | `bool` | `true` if the problem is already solved and `false` if not. |

##### Methods

| Method signature | Description |
| --- | --- |
| `void SetInputData(List<object> inputData)` | Sets the `inputData` items to the values of `InputData` property. |
| `void ParseData()` | Performs parsing input data to user-defined field, that are used while solving the problem. |
| `void ResetInputData()` | Resets the input data to default values. |
| `ProblemResult Execute()` | Performs only executing the problem. |
| `ProblemResult Solve()` | Performs full problem solving process. |

***

### `Problem`

Partially implements the `IProblem` interface: common methods are implemented, some of them marked as `abstract` or `virtual`. Class signature:

```c#
public abstract class Problem : IProblem
```

##### Properties

| Property | Type | Marked as |
| --- | --- | --- |
| `Name` | `string` | `abstract` |
| `Equation` | `string` | `virtual` |
| `InputData` | `List<ProblemDataItem>` | - |
| `Result` | `ProblemResult` | - |
| `IsInputDataSet` | `bool` | - |
| `IsExecuted` | `bool` | - |

##### Constructor

| Signature | Action |
| --- | --- |
| `public Problem()` | sets `IsInputDataSet` and `IsExecuted` to `false` and initializes the `InputData` list. |

##### Methods

| Method signature | Description |
| --- | --- | --- |
| `void SetInputData(List<object> inputData)` | implemented |
| `void ParseData()` | `abstract` |
| `void ResetInputData()` | implemented |
| `ProblemResult Execute()` | `abstract` |
| `ProblemResult Solve()` | implemented |
| `override string ToString()`* | implemented |

*`ToString()` -- returns problem name.

***

### `ProblemDataItem`

Defines the item of problem input data. Stores such information as data item name - the name of user-defined parameter that will be used while solving the problem, its type and value, flag that indicates, if this parameter is required etc. Class signature:

```c#
public class ProblemDataItem
```

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Name` | `string` | Defines the problem data item (parameter) name. |
| `Type` | [`ProblemDataItemType`] (#problemdataitemtype) | Stores item value's type. |
| `DefaultValue` | `object` | Stores the default value (if there is no default value for current parameter, leave `null`). |
| `Value` | `object` | Stores the value that user has set. |
| `ExtraData` | `object` | Stores some extra data that is need for problem item. |
| `IsRequired` | `bool` | `true` if the the problem can't be solved when current value is `null`. |

##### Constructors

| Signature | Description |
| --- | --- |
| `public ProblemDataItem()` | Just deafult constructor. |
| `public ProblemDataItem(string name, ProblemDataItemType type, bool isRequired = true)` | The constructor for setting item's name and type. In this case `defaultValue` and `extraData` are both `null`. |
| `public ProblemDataItem(string name, ProblemDataItemType type, object defaultValue, bool isRequired = true, object extraData = null)` | Sets all the arguments to problem properties. |

##### Methods

| Method signature | Description |
| --- | --- |
| `public void SetValue(object value)` | An elegant way to set `Value`'s parameter value. |

***

### `ProblemDataItemType`

Defines [`ProblemDataItem`] (#problemdataitem) data types. Enum signature:

```c#
public enum ProblemDataItemType
```

##### Values

| Value | Description | Example |
| --- | --- | --- |
| `Int` | Integer value. | `-5, 8, 25, 13525, ...` |
| `UnsignedInt` | Unsigned integer value. | `0, 1, 2, 3, ...` |
| `Double` | Real number (`double` in C#). | `47.7, -128.5, 9999.05, -82.44, ...` |
| `Complex` | Complex number. | `8+3i, 10.2-5i, 9+47i, -74.47+4i, ...` |
| `Character` | `char` value. | `0, 7, w, t, !, $, (, +, ...` |
| `String` | String value. | `helloWorld, val#h5g%^&*2&%, #253fb2, ...` |
| `Function` | String that can be interpreted as math expression. | `2+3*x-5*sin(x), 8*Ln(t-s), ...` |
| `OneOfMany` | When user should select one of some variants (you can but these variants, for example, as `List<object>` in `ExtraData` property of [`ProblemDataItem`] (#problemdataitem) class). | - |
| `SomeOfMany` | The same as `OneToMany` but when the user has multiple choice. | - |
| `Date` | Date. | `1.01.1970, 5/08/1990, ...` |
| `Time` | Time. | `15:20, 7:42 AM, ...` |
| `DateAndTime` | When the user should set both date and time. | `1.01.1970 12:00, ...` |
| `Boolean` | When parameter value can be either `true` or `false` | `true, false` |
| `File` | When parameter is filepath. | `C:\file.txt, ...` |
| `Directory` | When parameter is directory path. | `C:\Users\Homer` |

***

### `ProblemResult`

Describes the result of problem solution. Class signature:

```c#
public class ProblemResult
```

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Type` | `ProblemResultType` | Defines the type of the problem solution. |
| `Title ` | `object` | Stores result description. |
| `Value ` | `object` | Stores result values. |

##### Constructor

| Signature | Description |
| --- | --- |
| `public ProblemResult(ProblemResultType type, object title, object value)` | Sets `ProblemResult`'s `Type`, `Title` and `Value`. |

***

### `ProblemResultType`

Describes the type of result of problem solution. Enum signature:

```c#
public enum ProblemResultType
```

##### Values

| Value | Description | Example |
| --- | --- | --- |
| `NumberOrArray` | Two dimensions. Good solution to store `x`, `f(x)` pairs. Save the result as `object[,]` where the second dimension length equals to `1`. | `{ 5 }, { -74, 82, 11, 91 }, ...` |
| `FunctionOfOneArgument` | Two dimensions. Good solution to store `x`, `f(x)` pairs. Save the result as `object[,]` where the second dimension length equals to 1. | `{ { -2, -1, 0, 1, 2 }, { 4, 1, 0, 1, 4 } }, ...` |
| `FreeMatrix` | Use when you need to save arbitrary data. Save the result as `object[,]`. You are free to fill this matrix. It won't be interpreted in any way. | `{ { "foo", "bar", "bar" }, { "bar", "blah", "blah" }, { "q", "w", "e" }, ... }`
| `NumericMatrix` | Use when you need to save matrices or data in custom format. Save the result as `object[,]`. You are free to fill this matrix. | `{ { -5, 1 }, { 3, 2 }, { 0.76, 0.82, 0.35 }, ... }` |
| `MatrixCollection` | Collection of matrices: Will be interpreted like `IEnumerable<object[,]>`. | - |