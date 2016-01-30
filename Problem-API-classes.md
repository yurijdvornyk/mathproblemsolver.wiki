| Class | Type | Responsibility |
| --- | --- | --- |
| [`IProblem`] (#iproblem) | `interface` | General problem behavior. |
| [`Problem`] (#problem) | `abstract class` | General problem behavior with common methods implementation. |
| [`ProblemDataItem`] (#problemdataitem) | `class` | |
| [`ProblemDataItemType`] (#problemdataitemtype) | `enum` | |
| [`ProblemResult`] (#problemresult) | `class` | |
| [`ProblemResultType`] (#problemresulttype) | `enum` | |

***

### `IProblem`

Defines general problem behavior. MathProblemSolver works with all problems using this interface.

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
| ` void SetInputData(List<object> inputData) ` | |
| `void ParseData()` | |
| `void ResetInputData()` | |
| `ProblemResult Execute()` | |
| `ProblemResult Solve()` | |

### `Problem`

### `ProblemDataItem`

### `ProblemDataItemType`

### `ProblemResult`

### `ProblemResultType`