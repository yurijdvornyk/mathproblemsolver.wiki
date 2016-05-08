Problem Development Kit (PDK) is open-source and lightweight framework which aims to simplify mathematical problem definition and make the process of solving it more general.

# Overview

### Basic PDK Classes

| Class | Type | Description |
| --- | --- | --- |
| [`IProblem`] (#iproblem) | `interface` | General problem behavior. |
| [`Problem`] (#problem) | `abstract class` | General problem behavior with default implementation of common methods. |
| [`ProblemDataItem`] (#problemdataitem) | `class` | Describes problem input data item. |
| [`ProblemDataItemType`] (#problemdataitemtype) | `enum` | Describes the type of the problem input data item. |
| [`ProblemResult`] (#problemresult) | `class` | Describes the result of problem solution. |
| [`ProblemResultTableValue`] (#problemresulttablevalue) | `class` | Describes single table of problem solution. |
| [`ProblemResultVisualValue`] (#problemresultvisualvalue) | `class` | Stores information that can be interpreted as plot. |

### Extra classes

##### Base listeners and notifiers

| Class | Type | Description |
| --- | --- | --- |
| [`IListener`] (#ilistener) | `interface` | General behavior of problem listener. |
| [`Notifier<T>`] (#notifier) | `class` | Base class for notifiers. Manages listeners. |

##### Listeners and notifiers implementations

| Class | Type | Description |
| --- | --- | --- |
| [`IProblemLogListener`] (#iproblemloglistener) | `interface` | Interface for listening to problem solution logs. |
| [`ProblemLogger`] (#problemlogger) | `class` | Stores all problem logs. |
| [`MessageType`] (#messagetype) | `enum` | Defines the type of log message that will be sent. |
| [`ISolvingProgressListener`] (#isolvingprogresslistener) | `interface` | Interface for listening the solution progress. |
| [`ProblemProgressNotifier`] (#problemprogressnotifier) | `class` | Manages notifications about solution progress. |

# Documentation

## `IProblem`

* `interface`
* Defines general problem behaivor. If you develop application that will work with problems, the best and general approach is to work with this interface.

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Name` | `string` | Problem name. |
| `Equation` | `string` | Problem equation. This property can be used when rendering equation as image. |
| `Comments` | `string` | Some comments to the problem. |
| `InputData` | `List<ProblemDataItem>` | List of input parameters. |
| `Result` | `ProblemResult` | Stores information about problem solution. |
| `IsInputDataSet` | `bool` | `true` if the user set `InputData` and `false` if not. |
| `IsExecuted` | `bool` | `true` if the problem is already solved and `false` if not. |

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `SetInputData(List<object> inputData)` | `void` | Sets the `inputData` items to the values of `InputData` property. |
| `ParseData()` | `void` | Performs parsing input data to user-defined field, that are used while solving the problem. |
| `ResetInputData()` | `void` | Resets the input data to default values. |
| `Execute()` | `ProblemResult` | Performs problem execution. |
| `Solve()` | `ProblemResult` | Performs full problem solving process. |

## `Problem`

* `abstarct class`
* Partially implements [`IProblem`] (#iproblem), encapsulates common problem behaivor.
* Decription for properties and methods you can find [here] (#iproblem).

##### Properties

| Name | Type | Marked as |
| --- | --- | --- |
| `Name` | `string` | `abstract` |
| `Equation` | `string` | `virtual` |
| `Comments` | `string` | `virtual` |
| `InputData` | `List<ProblemDataItem>` | `-` |
| `Result` | `ProblemResult` | `-` |
| `IsInputDataSet` | `bool` | `-` |
| `IsExecuted` | `bool` | `-` |

##### Constructors

* `Problem()` - default constructor. Initializes properties. Don't forget to call it when writing `Problem`'s subclass constructor. For example:
```c#
public class MyProblem : Problem
{
	// ...
	MyProblem() : base() 
	{
		// Your code here
	}
	// ...
}
```

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `SetInputData(List<object> inputData)` | `void` | `-` |
| `ParseData()` | `void` | `abstract` |
| `ResetInputData()` | `void` | `-` |
| `Execute()` | `ProblemResult` | `abstract` |
| `Solve()` | `ProblemResult` | `-` |

* `Problem` class also overrides `ToString()` `object` method, so if you do something like this:
```c#
public class MyProblem : Problem
{
	public override Name { get { return "Least Squares Problem"; } }
	// ...
}
```
and then use `MyProblem` instance
```c#
MyProblem problem = new MyProblem();
Console.WriteLine("Now I am solving {0}.", problem);
```
the output will be:
`Now I am solving Least Squares Problem.`.

## `ProblemDataItem`

* `class`
* Problem data item can be also called as input parameter.
* Defines input parameter. Stores such information as data item name - the name of user-defined parameter that will be used while solving the problem, its type and value, flag that indicates, if this parameter is required etc.

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Name` | `string` | Parameter name. |
| `Type` | [`ProblemDataItemType`] (#problemdataitemtype) | Parameter type. |
| `DefaultValue` | `object` | Parameter's default value (optional; will be used if value is not specified). |
| `Value` | `object` | Parameter's value that the user sets. |
| `ExtraData` | `object` | Stores some extra data that may be needed for problem data item. |
| `IsRequired` | `bool` | `true` if current parameter is required. |

##### Constructors

| Signature | Description |
| --- | --- |
| `public ProblemDataItem()` | Deafult constructor. |
| `public ProblemDataItem(string name, ProblemDataItemType type, bool isRequired = true)` | Sets parameter's `name`, `type` and, optionally, if it is required. |
| `ProblemDataItem(string name, ProblemDataItemType type, object defaultValue, bool isRequired = true, object extraData = null)` | Sets all the arguments to current parameter's properties. |

##### Methods

| Method signature | Description |
| --- | --- |
| `public void SetValue(object value)` | Set parameter's value. |

## `ProblemDataItemType`

* `enum`
* Enumeration of different input parameters type.
* Used by developers, who implement data input process. For example, if you need to render UI element, depending on current input data type, you can use something like this:

```c#
private void renderInputDataItem(ProblemDataItem item)
{
	// ...
	switch (ProblemDataItemType)
	{
		case ProblemDataItemType.Boolean:
			// Handle this case
			break;
		case ProblemDataItemType.String:
			// Handle this case
			break;
		case ProblemDataItemType.SomeOfMany:
			// Handle this case
			break;
		// Handle other cases
		default:
			break;
	}
	// ...
}
```

##### Values

| Value | Description |
| --- | --- |
| `Boolean` | Boolean data. True or False. |
| `Character` | Char data. Only one symbol. |
| `Complex` | Number with real and imaginary part. |
| `Date` | Date. |
| `DateAndTime` | Date and time. |
| `Directory` | Folder location. |
| `Double` | Real number. |
| `File` | File location. |
| `Function` | Mathematical function, expression, assumption etc. |
| `Int` | Integer number. |
| `OneOfMany` | List of values; the user can select only one value. |
| `SomeOfMany` | List of values; the user can select arbitrary number of them. |
| `String` | Any string data. |
| `Time` | Time. |
| `UnsignedInt` | Positive integer number. |