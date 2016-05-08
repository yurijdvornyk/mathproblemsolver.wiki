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
| [`Notifier<T>`] (#notifiert>) | `class` | Base class for notifiers. Manages listeners. |

##### Listeners and notifiers implementations

| Class | Type | Description |
| --- | --- | --- |
| [`IProblemLogListener`] (#iproblemloglistener) | `interface` | Interface for listening to problem solution logs. |
| [`ProblemLogger`] (#problemlogger) | `class` | Stores all problem logs. |
| [`MessageType`] (#messagetype) | `enum` | Defines the type of log message that will be sent. |
| [`ISolutionProgressListener`] (#isolutionprogresslistener) | `interface` | Interface for listening the solution progress. |
| [`ProblemProgressNotifier`] (#problemprogressnotifier) | `class` | Manages notifications about solution progress. |

***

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

***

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

***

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
| `ProblemResult()` | Deafult constructor. |
| `ProblemDataItem(string name, ProblemDataItemType type, bool isRequired = true)` | Sets parameter's `name`, `type` and, optionally, if it is required. |
| `ProblemDataItem(string name, ProblemDataItemType type, object defaultValue, bool isRequired = true, object extraData = null)` | Sets all the arguments to current parameter's properties. |

##### Methods

| Method signature | Description |
| --- | --- |
| `void SetValue(object value)` | Set parameter's value. |

***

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

***

## `ProblemResult`

* `class`
* Stores the result of problem solution.

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `VisualTitleKey` | `string` | Name for [keys](#visualkeysandvalues) axis in visual representation. |
| `VisualTitleValue` | `string` | Name for [values](#visualkeysandvalues) axis in visual representation. |
| `Comments` | `string` | Some comments to solution. To improve readibility, you can use HTML markup. |
| `TableValues` | `List<ProblemResultTableValue>` | Collection of result tables. Can represent the sequence of iterations or steps and so on. More about `ProblemResultTableValue` you can find [here](#problemresulttablevalue). |
| `VisualValues` | `List<ProblemResultVisualValue>` | Collection of data for visual representations. Can be interpreted as plotter with collection of graphs on it. More about `ProblemResultVisualValue` you can find [here](#problemresultvisualvalue). |

###### Visual keys and values

Here it means the list of Key-Value pair that can represent different axes. For example, if you have function `y = sin(x)`, then `x` we can call as `key` (`argument`) and `y` - as `value` (function value when given argument value is used).

##### Constructors

| Signature | Description |
| --- | --- |
| `ProblemResult()` | Deafult constructor. |
| `ProblemResult(List<ProblemResultTableValue> tableValues, List<ProblemResultVisualValue> visualValues)` | Creates new `ProblemResult` instance with given `tableValues` and `visualValues` collection. |
| `ProblemResult(string visualTitleKey, string visualTitleValue, List<ProblemResultTableValue> tableValues, List<ProblemResultVisualValue> visualValues, string comments = "")` | Creates new `ProblemResult` instance with given parameters. |

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `AddTableResult(ProblemResultTableValue result)` | `void` | Add new `result` table to `TableValues`. |
| `AddVisualResult(ProblemResultVisualValue result)` | `void` | Add new `result` graph to `VisualValues`. |

***

## `ProblemResultTableValue`

* `class`
* Describes one table of problem result. Usually, problem solution consists of one table. This is the matrix of different size, which can contain only one number, or row/column of numbers, or can be filled with them.

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Title` | `string` | Table title. |
| `Titles` | `string[]` | Titles of table columns. |
| `Values` | `object[,]` | Matrix of table values. Note that second dimension must have the same size as `Titles`. |

##### Constructors

| Signature | Description |
| --- | --- |
| `ProblemResultTableValue()` | Deafult constructor. |
| `ProblemResultTableValue(string[] titles, object[,] values): this(null, titles, values)` | Creates new instance of `ProblemResultTableValue` with given column `titles` and table `values`. |
| `ProblemResultTableValue(string title, string[] titles, object[,] values)` | Creates new instance of `ProblemResultTableValue` with given table `title`, column `titles` and table `values`. |

***

## `ProblemResultVisualValue`

* `class`
* Describes one graph (plot) of problem result.

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Title` | `string` | Graph title. |
| `Keys` | `double[]` | Axis with keys (find more about keys/values [here](#visualkeysandvalues)). |
| `Values` | `double[]` | Axis with values (find more about keys/values [here](#visualkeysandvalues)). |

**Note:** `Keys` and `Values` must be the same length!

##### Constructors

| Signature | Description |
| --- | --- |
| `ProblemResultVisualValue()` | Deafult constructor. |
| `ProblemResultVisualValue(string title, double[] keys, double[] values)` | Creates new instance of `ProblemResultVisualValue` with given graph `title`, `keys` and `values` arrays. |

***

## `IListener`

* `interface`
* Basic interface for all problem listeners. If you want to add your listener to problem, just create your custom `interface` that will extend `IListener`.

##### Properties

| Property | Type | Description |
| --- | --- | --- |
| `Filter` | `int` | This property gives you ability to create some criteria that will help you to decide whether to listen to current change or not. |

***

## `Notifier<T>`

* `class`
* `T is IListener`
* Base class for notifiers. Manages listeners.

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `RegisterListener(T listener)` | `void` | **`static`** method. If `Notifier` does not contain `listener` in its listeners collection, adds it. |
| `static UnregisterListener(T listener)` | `void` | **`static`** method. If `Notifier` contains `listener` in its listeners collection, removes it. |
| `GetListeners()` | `void` | **`static`** method. Gets the collection of registered listeners. |

***

## Default [`IListener`](#ilistener) and `Notifier<T>`(#notifiert) implementations

PDK provides problem developer with some basic implementations of [`IListener`](#ilistener) and [`Notifier<T>`](#notifiert). Let's look at them.

### Problem Logger

#### `IProblemLogListener`

* `interface`
* Implements [`IListener`](#ilistener).
* Implement this `interface` to listen to problem logs.

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `HandleMessage(MessageType type, string message)` | `void` | You must override this method to handle messages the problem will send to you. `type` is the type of message (find more [`here`](#messagetype)) and `message` is log content. |

***

#### `MessageType`

* `enum`
* Enumerates different message types.

##### Values

| Value | Description |
| --- | --- |
| `Error` | Something went bad. |
| `Info` | Just information message. |
| `Status` | Message that will be replaced by the next one (if you are writing the console app, new message will be writen in the same line, not in the next). |
| `Success` | Something went ok. |
| `Warning` | Something may be bad. |

***

#### `ProblemLogger`

* `class`
* Extends [`Notifier<IProblemLogListener>`](#notifiert).
* Use this class to register and unregister your [`IProblemLogListener`s](#iproblemloglistener) outside the problem and call it inside your problem to notify registered listeners.

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `static Log(MessageType type, string message)` | `void` | Calls `HandleMessage(type, message)` on every registered listener. |

***

### Listening to problem solution progress

#### `ISolutionProgressListener`

* `interface`
* Implements [`IListener`](#ilistener).
* Implement this interface to listen to problem solution progress.

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `SetProgressModeEnabled(bool isEnabled)` | `void` | Sets, either the progress is indeterminate (in this case `isEnabled` equals to `false`), or not (`isEnabled` is `true`). |
| `SetProgress(double percent)` | `void` | If progress mode is enabled (progress is not indeterminate), sets current solution progress in `percent`. |

***

#### `ProblemProgressNotifier`

* `class`
* Extends [`Notifier<ISolutionProgressListener>`](#notifiert).
* Use this class to register and unregister your [`ISolutionProgressListener`s](#isolutionprogresslistener) outside the problem and call it inside your problem to notify registered listeners about progress changes.

##### Methods

| Signature | Return type | Description |
| --- | --- | --- |
| `SetProgressModeEnabled(bool isEnabled)` | `void` | Calls `SetProgressModeEnabled(isEnabled)` on every registered listener. |
| `SetProgress(double percent)` | `void` | Sets current progress in `percent` for every registered listeners. |

***
(c) 2016. Yurii Dvornyk.