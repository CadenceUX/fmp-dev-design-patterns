# Scripting patterns

Worked patterns for common FileMaker scripting tasks. Every script follows the session's
header from the pack's `patterns.md` ("Script commenting headers") and closes with an explicit
`Exit Script`. For step and function syntax, use `claris-filemaker-pro`.

## Contents
- Error handling (standard pattern)
- Variable scope
- Looping over records
- Sub-scripts
- JSON parameter passing
- Perform Find (scripted)
- Transactions
- AI / ML integration
- Custom functions


## Error Handling (Standard Pattern)
```
Allow User Abort [ Off ]
Set Error Capture [ On ]

# PURPOSE: Mark the current invoice as sent. Called by: Email: Invoice To Contact

# Update the invoice
Set Field [ Invoice::Status ; "Sent" ]
If [ AnErrorOccurred ]
    Exit Script [ Text Result: JSONSetElement ( "{}" ;
        [ "status" ; "ERROR" ; JSONString ] ;
        [ "errorCode" ; $$LastError ; JSONNumber ] ;
        [ "message" ; "Couldn't set the invoice status" ; JSONString ] ) ]
End If
Commit Records/Requests [ With dialog: Off ]
If [ AnErrorOccurred ]
    Exit Script [ Text Result: JSONSetElement ( "{}" ;
        [ "status" ; "ERROR" ; JSONString ] ;
        [ "errorCode" ; $$LastError ; JSONNumber ] ;
        [ "message" ; "Couldn't commit the invoice" ; JSONString ] ) ]
End If

Exit Script [ Text Result: JSONSetElement ( "{}" ; [ "status" ; "SUCCESS" ; JSONString ] ; [ "errorCode" ; 0 ; JSONNumber ] ) ]
```

- `AnErrorOccurred` reads `Get ( LastError )` immediately after the step, because it resets on
  the next step. The pack's "Error handling" section has its definition.
- Use `Set Error Logging [ On ]` during development — it logs script errors (timestamp, script
  name, step, error code) to `ScriptErrors.log` in the user's Documents folder, not to a console.
  Logging stays on for all scripts in the file until turned off or the file closes.

## Variable Scope
- `$localVar` — local to the script, cleared when the script ends.
- `$$globalVar` — shared across all scripts in the file for the current session; cleared when
  the file closes (it does **not** survive closing and reopening the file).
- Use `Set Variable` to assign; pass `$$` vars carefully to avoid side-effects — and don't
  use them to pass data or error state between scripts (see "Global variables" in the pack's `advisory.md`): parameters in, script result out.

## Looping Over Records
```
Allow User Abort [ Off ]
Set Error Capture [ On ]

Go to Record/Request/Page [ First ]
Loop
    # Do work on current record
    Commit Records/Requests [ With dialog: Off ]
    Go to Record/Request/Page [ Next ; Exit after last ]
End Loop

Exit Script [ Text Result: "" ]
```

## Sub-Scripts (Modular Design)
```
Allow User Abort [ Off ]
Set Error Capture [ On ]

Perform Script [ "MySubScript" ; Parameter: $param ]
Set Variable [ $result ; Value: Get(ScriptResult) ]

Exit Script [ Text Result: $result ]
```
- Use `Exit Script [Text Result: ...]` in sub-scripts to return values.
- Pass complex data as JSON using `JSONSetElement` / `JSONGetElement`.

## JSON Parameter Passing
```
# Caller script
Allow User Abort [ Off ]
Set Error Capture [ On ]

Set Variable [ $params ; Value:
    JSONSetElement ( "{}" ;
        ["id" ; $id ; JSONNumber] ;
        ["mode" ; "create" ; JSONString]
    )
]
Perform Script [ "ProcessRecord" ; Parameter: $params ]

Exit Script [ Text Result: "" ]

# ───────────────────────────────────────────────
# Sub-script: ProcessRecord
Allow User Abort [ Off ]
Set Error Capture [ On ]

Set Variable [ $id   ; Value: JSONGetElement ( Get(ScriptParameter) ; "id" ) ]
Set Variable [ $mode ; Value: JSONGetElement ( Get(ScriptParameter) ; "mode" ) ]

Exit Script [ Text Result: "" ]
```

## Perform Find (Scripted)
```
Allow User Abort [ Off ]
Set Error Capture [ On ]

Enter Find Mode [ Pause: Off ]
Set Field [ Table::SearchField ; $searchValue ]
Perform Find [ ]
If [ Get(LastError) = 401 ]  # No records found
    Show All Records
    Show Custom Dialog [ "No matching records found." ]
End If

Exit Script [ Text Result: "" ]
```

## Transactions (Multi-record atomic operations)
```
Allow User Abort [ Off ]
Set Error Capture [ On ]

Open Transaction
# ... multiple record modifications ...
If [ $success ]
    Commit Transaction
Else
    Revert Transaction
End If

Exit Script [ Text Result: "" ]
```

## AI / ML Integration Pattern
```
Allow User Abort [ Off ]
Set Error Capture [ On ]

Configure AI Account [ Account Name: "myOpenAI" ; Model Provider: OpenAI ; API key: $apiKey ]
Generate Response from Model [
    Account Name: "myOpenAI" ;
    Model: $model ;
    User Prompt: "Summarise the following: " & Table::TextField ;
    Agentic mode: Off ;
    Response: Table::SummaryField
]

Exit Script [ Text Result: "" ]
```

- Keep the model name out of script text: read it into `$model` from one place (a settings
  record or the project's config), since provider model names change faster than scripts do.
- `Configure AI Account` has **no Model parameter** — it takes Account Name, Model Provider,
  API key, and (for custom providers) Endpoint. The model is chosen on
  `Generate Response from Model` itself.
- `Generate Response from Model` takes User Prompt / Instructions / Response / Messages /
  Agentic mode — there is no Prompt Template, Input, or Target option on this step.
- `Configure Prompt Template` is a separate step for **named templates used by the
  natural-language and RAG steps** (template types: SQL Query, Find Request, RAG Prompt, with
  constants like `:question:` and `:schema:`) — it does not feed `Generate Response from Model`.

For step-specific syntax (Configure AI Account options, model names, parameter fields) —
hand off to **`claris-filemaker-pro`**.

### Custom functions as AI tools (FileMaker 26.1+)

`GetToolDefinitions ( provider ; functionName {; functionName } )` turns custom functions into
tool definitions for a model (OpenAI, Anthropic, Cohere or Google). Early 26.1 material called
it `CreateToolDefinitions`; write the released name. Pass the result to
`Generate Response from Model`'s Tool Definitions option, with Agentic mode on, so the model can
call the functions.

- **The descriptions are the prompt.** The tool description is the function's description in
  Edit Custom Function, and each parameter's description is its Parameter description. A
  function with no descriptions gives the model a bare name: write both, saying what the
  function returns and what each parameter expects, with units and formats.
- **Names:** keep tool functions to letters, digits, `_` and `-`; some providers reject other
  characters, so no spaces or dots.
- **Parameters arrive as required strings.** Every parameter is typed string and required, so
  the function converts and checks its own input (`GetAsNumber`, `GetAsDate`, an empty check)
  and returns a clear message, not `?`, when the input is wrong.
- **Read-only and narrow.** A custom function can't change data, which suits tools. Give the
  model a few specific functions rather than one that evaluates whatever it's sent; never wrap
  `Evaluate` or `ExecuteSQL` on model-supplied text.
- **One list, one place.** Build the tool list in one script or custom function so every call
  offers the same tools, and check it returns JSON, not `?`, before the call: `?` means a
  provider it doesn't accept or a name that isn't a custom function in this file.

```
Set Variable [ $tools ; Value: GetToolDefinitions ( "Anthropic" ; "OrderTotal" ; "CustomerStatus" ) ]
If [ Left ( $tools ; 1 ) ≠ "[" ]
    Exit Script [ Text Result: JSONSetElement ( "{}" ; "error" ; "Tool definitions failed" ; JSONString ) ]
End If
```

## Custom Functions

Custom functions are pure calculation formulas (Manage Custom Functions) — no side effects,
callable from any calculation context. Reach for a script instead when the task needs to modify
data, navigate, or run multi-step logic.

**Rules:**
- Names must be unique file-wide and ≤100 characters. You can't create a custom function whose
  name matches an existing built-in, and if Claris later ships a built-in with the same name as
  an existing custom function, behaviour in that file is not reliably documented — avoid names
  that could plausibly collide with future built-ins (the community `_cf` suffix convention
  below sidesteps this entirely).
- Editing requires Full Access or the privilege FileMaker 26.1 renames "Manage database as a
  developer" (before 26.1: "Manage database, data sources, containers, and custom functions").
  From 26.1 that privilege also opens the Data Viewer when no script is running, and lets the
  account authenticate in the Script Debugger and Data Viewer, which used to need Full Access:
  decide who gets it with that in mind. A function can be marked private so non-Full-Access users see
  `<Private Function>` instead of the formula.
- Recursive custom functions and `While()` share a default 50,000-iteration limit (FileMaker 18+).
  Use `SetRecursion ( expression ; maxIterations )` to raise or lower it. Tail recursion (result
  carried forward, no pending work after the recursive call) is safe up to that limit; standard
  recursion can also exhaust the stack and return `?` before hitting it.
- Give every recursive function an explicit exit case — a `Case`/`If` branch that stops the
  recursive call once a counter, list, or other stop condition is reached.

Before writing a common utility from scratch, check **Brian Dunning's FileMaker Custom Functions
library** ([briandunning.com/filemaker-custom-functions](https://www.briandunning.com/filemaker-custom-functions/))
— a free, 2,600+ function community repository with ratings, worked examples, and per-function
platform-limitation notes. Many entries there use an `_cf` suffix (e.g. `AddWorkingDays_cf`) to
visually flag custom vs. built-in functions in a formula.

**Common examples:**
```
AnErrorOccurred
Let ( $$LastError = Get ( LastError ) ; $$LastError ≠ 0 )

NoErrorOccurred
Let ( $$LastError = Get ( LastError ) ; $$LastError = 0 )
```
- Drop these into the standard error pattern instead of repeating `Get(LastError) ≠ 0` inline —
  same check, shorter calls. Note the side effect: they assign `$$LastError`. Treat that value
  as valid only until the next step of the same script — capture it into a local immediately
  if it's needed for logging, and never read it from another script (see "Global variables" in
  the pack's `advisory.md`).

```
optionKey
Get ( ActiveModifierKeys ) = 8
```
- `Get(ActiveModifierKeys)` returns a bitmask sum; `8` is Option (Mac) / Alt (Windows). Test in
  a script `If` or button conditional formatting for modifier-key-driven behaviour.

```
PortalNext
GetNthRecord ( Field ; Get(ActivePortalRowNumber) + 1 )

PortalPrev
GetNthRecord ( Field ; Get(ActivePortalRowNumber) - 1 )
```
- Reads an adjacent portal row's field value without a script or re-sort. Guard the row-number
  argument if the active row can be first/last in the portal.

For calculation function syntax used above (`Get`, `Let`, `Case`, `GetNthRecord`, `SetRecursion`,
`While`), use **`claris-filemaker-pro`**. To create or edit a custom function in the file, use
ADK (see "Delivering scripts to the file" in SKILL.md).

