# Flow Builder Elements & Resources Reference

> **When to read this:** When building any flow and you need to know which element to use, how to configure it, what resources are available, or how formula syntax works in flows.

## Rules

- Never place DML elements (Create Records, Update Records, Delete Records) or SOQL elements (Get Records) inside a Loop element because each execution counts against governor limits: 150 DML statements and 100 SOQL queries per transaction. A loop of 200 records with a Get Records inside causes an immediate limit exception.
- When using a Get Records element, always decide whether to store "Only the first record" or "All records" because the choice determines whether the flow creates a single record variable or a record collection variable, and mixing them up causes type-mismatch errors downstream.
- When building a Decision element with multiple outcomes, always order outcomes from most specific to least specific because the flow evaluates outcomes top-to-bottom and takes the first match. Put your Default Outcome last as the catch-all.
- Always use meaningful API names for every element and resource, following the pattern `[ObjectOrContext]_[Action]_[Detail]` (e.g., `Get_Active_Accounts`, `Decision_Check_Status`, `Assign_Priority_High`), because generic names like `myVariable_1` make debugging nearly impossible.
- When creating formulas in flows, always handle null values explicitly with ISBLANK() or BLANKVALUE() because flow variables that have not been assigned are null, and null in a formula produces unexpected results or errors.
- Never directly modify a collection variable that you are actively looping through. Always create a separate target collection variable inside the loop, add modified records to it, and then use the target collection for DML after the loop.
- When calling Apex from a flow via an invocable action, always design the Apex method to accept and return `List<>` types because the Flow engine bulkifies calls -- multiple flow interviews may be batched into a single Apex invocation.
- When using a Subflow element, always verify that variables in the child flow are marked "Available for Input" and/or "Available for Output" because only explicitly exposed variables appear in the parent flow's Subflow element configuration.

## How It Works

Flow Builder elements fall into three categories: **Interaction** (Screen, Action, Subflow, Pause, Custom Error), **Logic** (Assignment, Decision, Loop, Collection Sort, Collection Filter, Transform, Custom Error), and **Data** (Get Records, Create Records, Update Records, Delete Records). Every element executes in sequence along the connectors you draw on the canvas.

**Resources** are the containers that hold data within a flow. They include Variables, Constants, Formulas, Text Templates, Choices, Record Choice Sets, and Stages. Resources are created from the Toolbox panel (left side of Flow Builder) and referenced by elements throughout the flow.

The flow transaction model is critical to understand: in record-triggered flows, the entire flow runs in a single transaction. In screen flows, each screen boundary acts as a transaction commit point. DML performed between screens is committed before the next screen renders. Governor limits (150 DML, 100 SOQL, 50,000 records retrieved, 2,000 records per DML, 10,000 CPU milliseconds per transaction) apply per-transaction, not per-flow.

## Flow Builder Navigation

### Creating Elements
Click **+** between two elements on the canvas (or after the Start element) → Select element category (Interaction / Logic / Data) → Select the specific element → Configure in the right panel

### Creating Resources
Click **Toolbox** (left panel, toggle icon) → **New Resource** → Select resource type → Configure name, data type, and default value

### Managing Elements
Click any element on the canvas → right panel shows configuration → **Edit** to modify, **Delete** to remove → Drag connectors to rearrange flow path

---

## Data Elements

### Get Records

Retrieves records from the database. Equivalent to a SOQL query.

**Configuration Options:**

| Setting | Options | Notes |
|---------|---------|-------|
| Object | Any standard or custom object | Select the object to query |
| Filter Conditions | Field + Operator + Value | Combine with AND/OR logic. Operators: Equals, Not Equal To, Greater Than, Less Than, Contains, Starts With, Ends With, Is Null |
| Sort Order | Field + Direction (Asc/Desc) | Only one sort field allowed per Get Records element |
| How Many Records | First record only / All records | First record → record variable. All records → record collection variable |
| Store Fields | All fields / Choose fields | "Choose fields" is more performant; retrieves only what you need |

**Usage Pattern:**
```
Get Records → Filter: Status Equals "Active" → Sort: CreatedDate Desc → Store: All Records
Result: {!Get_Active_Accounts} (collection variable)
```

**Key behavior:** When "Only the first record" is selected and no records match, the variable is set to null. Always add a Decision after a Get Records to check for null before referencing the record's fields.

### Create Records

Inserts one or more new records into the database.

**Configuration Options:**

| Setting | Options | Notes |
|---------|---------|-------|
| How Many Records | One / Multiple (from collection) | One = set field values manually. Multiple = pass a record collection variable |
| Object | Any standard or custom object | Required when creating one record |
| Field Values | Field + Value | Map each field to a value (literal, variable, formula) |
| Store Record ID | Variable name | Automatically stores the new record's ID in a variable |

**Single record pattern:**
```
Create Records → Object: Case → Set: Subject = {!Screen_Subject}, ContactId = {!Screen_ContactId}
→ Store ID in: {!New_Case_Id}
```

**Collection pattern (bulk create):**
```
Assignment (inside loop): Add {!Loop_Variable} to {!Cases_To_Create}
→ (after loop) Create Records → Use collection: {!Cases_To_Create}
```

### Update Records

Modifies existing records in the database.

**Two modes:**

1. **Filter and update:** Select object → set filter criteria → set field values. Updates all matching records (like an UPDATE...WHERE query).
2. **Use record variable:** Pass a record variable or record collection variable that already has the updated field values. The flow updates all records in the variable/collection.

**Key behavior:** When using filter-and-update mode, the flow updates ALL matching records. There is no "LIMIT" option. Always make your filter specific enough to avoid unintended mass updates.

### Delete Records

Removes records from the database.

**Configuration:** Select object → set filter conditions → the flow deletes all matching records.

**Key behavior:** Deleted records go to the Recycle Bin (recoverable for 15 days). There is no confirmation prompt in an autolaunched flow -- the records are just gone. In a screen flow, add a confirmation screen before the Delete element.

---

## Logic Elements

### Assignment

Sets or modifies variable values. The workhorse element for data manipulation.

**Operators by data type:**

| Data Type | Available Operators |
|-----------|-------------------|
| Text | Equals, Add (concatenate) |
| Number / Currency | Equals, Add, Subtract, Multiply, Divide |
| Boolean | Equals |
| Date / DateTime | Equals, Add (days), Subtract (days) |
| Record | Equals (assign entire record) |
| Collection | Add (append item), Add (append collection), Remove First, Remove After, Remove Before, Remove All, Remove Equals, Remove Position |

**Common patterns:**

```
// build a collection for bulk DML
Assignment: Add {!Loop_Current_Item} to {!Records_To_Update}

// set a flag variable
Assignment: {!Is_Approved} Equals {!$GlobalConstant.True}

// concatenate text
Assignment: {!Full_Name} Add {!First_Name}
Assignment: {!Full_Name} Add " "
Assignment: {!Full_Name} Add {!Last_Name}

// increment a counter
Assignment: {!Counter} Add 1
```

### Decision

Creates branching paths based on conditions. Equivalent to an if/else-if/else chain.

**Configuration:**
- Each outcome has a label, an API name, and one or more conditions
- Conditions use the same operators as filter conditions: Equals, Not Equal To, Greater Than, Less Than, Contains, Starts With, Is Null, etc.
- Condition logic: "All Conditions Are Met" (AND), "Any Condition Is Met" (OR), or custom logic (`1 AND (2 OR 3)`)
- Outcomes are evaluated top-to-bottom; the first matching outcome is taken
- The Default Outcome has no conditions and fires when no other outcome matches

**Example:**
```
Decision: Check Priority
├── Outcome "High Priority": Priority Equals "High" AND Amount Greater Than 100000
├── Outcome "Medium Priority": Priority Equals "Medium"
└── Default Outcome: "Low or Unset"
```

### Loop

Iterates over a record collection variable, processing one record at a time.

**Configuration:**
| Setting | Description |
|---------|-------------|
| Collection Variable | The record collection to iterate over |
| Loop Variable | Automatically created; holds the current record on each iteration |
| Direction | First to Last / Last to First |

**Bulkification pattern (the single most important flow pattern):**

```
1. Get Records → store in {!All_Accounts} (collection)
2. Loop → iterate over {!All_Accounts}
   └── Inside loop:
       a. Assignment: set {!Loop_Account}.Rating = "Hot"
       b. Assignment: Add {!Loop_Account} to {!Accounts_To_Update}
3. (After loop) Update Records → use {!Accounts_To_Update} collection
```

This pattern performs 1 SOQL query + 1 DML statement regardless of how many records are processed. Putting the Update inside the loop would use N DML statements.

### Collection Sort

Sorts a record collection variable by one or more fields. Available as a standalone element (Spring '23+).

**Configuration:** Select collection variable → add sort fields → choose Ascending or Descending for each field → nulls first or last.

### Collection Filter

Filters a record collection variable down to records matching conditions. Available as a standalone element (Spring '23+).

**Configuration:** Select collection variable → add filter conditions (same operators as Decision conditions) → the original collection is modified in place (filtered records are removed).

### Transform

Processes an entire collection without explicit looping — the modern replacement for the Loop + Assignment pattern for collection manipulation. Available as of Winter '24, with expanded capabilities in subsequent releases.

**When to use Transform instead of Loop:**
- Extracting a list of field values from a record collection (e.g., all Account IDs from a list of Contacts)
- Converting a collection of one SObject type to another (e.g., mapping Contact fields to Lead fields)
- Applying formula transformations to every record in a collection
- Merging two collections via Join (Spring '25+)

**Configuration:**
| Setting | Description |
|---------|-------------|
| Source Collection | The input record collection to transform |
| Target Collection | The output collection (can be a different type or a text collection) |
| Field Mappings | Map source fields to target fields, with optional formula transformations |
| Join (Spring '25+) | Merge two source collections on a matching key field |

**Supported target types (Winter '25+):** Text, Number, Currency, Boolean, Date, DateTime.

**What Transform cannot do:** Filter records — use Collection Filter for that. Transform processes every record in the source collection.

**Example — Extract Account IDs without a loop:**
Instead of looping through Contacts and assigning each `AccountId` to a text collection, use Transform with Source = Contact collection, Target = Text collection, Mapping = `AccountId`. Then use the text collection with the `In` operator on Update Records to update all matching Accounts in one DML statement.

---

## Interaction Elements

### Screen

Displays a user interface. See the [Screen Flows reference](./screen-flows.md) for full details.

### Action

Calls an invocable action: Apex @InvocableMethod, standard Salesforce actions (Send Email, Post to Chatter, Submit for Approval), REST API calls, or external service actions.

**Configuration:** Select action category → select specific action → map input values → map output values to flow variables.

### Subflow

Calls another flow as a child flow. The parent flow passes input variables to the child and receives output variables back.

**Configuration:**
| Setting | Description |
|---------|-------------|
| Flow | Select the child flow by API name |
| Input Values | Map parent variables → child input variables |
| Output Values | Map child output variables → parent variables |

**When to use subflows:**
- When the same logic is needed in multiple flows (e.g., a standard error-logging routine)
- When a flow grows beyond 30-40 elements and becomes hard to read
- When different teams own different parts of the automation
- When you need to call an autolaunched flow from a screen flow to run DML in a separate context

**Key behavior:** Subflows share the parent flow's transaction and governor limits. They do not get a fresh set of limits. If the parent has used 100 DML statements, the subflow has 50 remaining.

### Pause

Pauses the flow interview until a defined resume event occurs. Only available in screen flows and autolaunched flows.

**Resume conditions:** A specific date/time is reached, or a platform event is received.

**Key behavior:** When a flow pauses, all pending DML is committed. When it resumes, a new transaction begins with fresh governor limits.

### Custom Error

Available in record-triggered flows (before-save and after-save). Displays a custom error message to the user and rolls back the entire transaction.

**Configuration:** Set the error message (supports merge fields). Optionally specify which field the error should appear on.

**Key behavior:** Custom Error blocks the triggering DML from committing. This is different from a fault path, which catches errors but allows the triggering DML to complete.

---

## Flow Resources

### Variables

Containers that hold a single value or a single record during flow execution.

**Data types available:**
| Type | Description | Example |
|------|-------------|---------|
| Text | String value | `"Hello World"` |
| Number | Decimal number | `42`, `3.14` |
| Currency | Currency amount | `99.99` |
| Boolean | True/False | `{!$GlobalConstant.True}` |
| Date | Date without time | `2026-04-04` |
| DateTime | Date with time | `2026-04-04T14:30:00Z` |
| Picklist | Single picklist value | `"Active"` |
| Multi-Select Picklist | Semicolon-separated values | `"Option1;Option2"` |
| Record | Single sObject record | A full Account record |
| Apex-Defined | Custom Apex class instance | Complex data structures |

**Input/Output settings:**
- **Available for Input**: The variable can receive values from external sources (Lightning page, URL parameter, parent flow, Apex)
- **Available for Output**: The variable can pass values out when the flow finishes
- Mark both for bidirectional use (e.g., a record that is passed in, modified, and passed back)

**Security consideration:** Marking a variable "Available for Input" in a screen flow means any user can set that variable's value via URL parameters. Never trust input variables for security decisions (e.g., `?isAdmin=true`). Always validate input server-side.

### Collection Variables

Hold multiple values of the same data type. Used for bulk operations and loop iteration.

**Key operations:**
- **Add** (from Assignment): appends an item to the collection
- **Add** (collection to collection): merges two collections
- **Remove First / Remove All / Remove Position**: removes items
- **Loop**: iterates over the collection
- **Get Records (All Records)**: automatically stores results in a record collection variable

### Constants

Fixed values that do not change during flow execution. Useful for magic numbers or strings referenced in multiple places.

**Example:** A constant `MAX_RETRY_COUNT` with value `3`, referenced in a Decision element. If the business rule changes, update the constant in one place instead of hunting through multiple elements.

### Formulas

Calculate values dynamically using formula syntax. Formulas re-evaluate whenever their referenced variables change.

**Key differences between Flow formulas and Formula Fields:**

| Aspect | Flow Formulas | Formula Fields |
|--------|--------------|----------------|
| Data source | Flow variables and resources | Object fields and related fields |
| Re-evaluation | Every time the formula is referenced during flow execution | Every time the record is queried |
| Cross-object references | Not supported (use Get Records to fetch related data first) | Supported via relationship fields |
| Available functions | Most formula functions except ISNEW, ISCHANGED, PRIORVALUE, VLOOKUP, IMAGE, HYPERLINK | Full function set |
| Character limit | 3,900 characters | 5,000 characters (compile size limit) |
| Mutability | Cannot be changed mid-flow; value is recalculated from inputs | N/A (always recalculated) |

**Common Flow Formula Syntax:**

```
// null handling -- always check for null before string operations
IF(ISBLANK({!Input_Name}), "Unknown", {!Input_Name})

// BLANKVALUE is shorthand for the above pattern
BLANKVALUE({!Input_Name}, "Unknown")

// text contains check (case-sensitive)
CONTAINS({!Account_Name}, "Corp")

// text starts-with check
BEGINS({!Case_Subject}, "URGENT")

// picklist comparison -- use TEXT() to convert picklist to string
TEXT({!Lead_Status}) = "Qualified"
// or use ISPICKVAL (preferred, does not require TEXT conversion)
ISPICKVAL({!Lead_Status}, "Qualified")

// date calculations
// days between two dates
{!End_Date} - {!Start_Date}
// add 30 days to today
TODAY() + 30
// current date and time
NOW()

// CASE statement (multi-value switch)
CASE({!Priority},
    "High", 1,
    "Medium", 2,
    "Low", 3,
    4
)
// last value (4) is the default/else

// IF with AND/OR logic
IF(
    AND(
        {!Amount} > 100000,
        NOT(ISBLANK({!Account_Id}))
    ),
    "High Value",
    "Standard"
)

// text manipulation
LEFT({!Full_Name}, 10)
RIGHT({!Phone_Number}, 4)
LEN({!Description})
TRIM({!User_Input})
UPPER({!Email_Domain})
LOWER({!First_Name})
SUBSTITUTE({!Template_Text}, "{NAME}", {!Contact_Name})

// number formatting
// TEXT converts number to string (useful for display or concatenation)
TEXT({!Amount})
// VALUE converts string to number
VALUE({!String_Number})
// ROUND to 2 decimal places
ROUND({!Calculated_Price}, 2)
// CEILING and FLOOR
CEILING({!Division_Result})
FLOOR({!Division_Result})
```

**Functions NOT available in Flow formulas:**
- `ISNEW()` -- use the `$Record__Prior` global variable in record-triggered flows instead
- `ISCHANGED()` -- compare `$Record.Field` to `$Record__Prior.Field` in a Decision element
- `PRIORVALUE()` -- use `$Record__Prior.FieldName` instead
- `VLOOKUP()` -- use a Get Records element instead
- `IMAGE()` -- use a Display Image screen component instead
- `HYPERLINK()` -- use an HTML-enabled Display Text component instead

### Text Templates

Store formatted text with merge fields. Useful for email bodies, display text, and confirmation messages.

**Supports:**
- Plain text or rich text (HTML)
- Merge fields referencing flow variables: `{!Variable_Name}`
- Merge fields referencing record fields: `{!Record_Variable.FieldName}`
- Global variables: `{!$User.FirstName}`, `{!$Organization.Name}`

**Example:**
```
Hi {!Contact_FirstName},

Your case #{!New_Case_Number} has been created.
Our team will respond within {!SLA_Hours} hours.

Thank you,
{!$Organization.Name}
```

### Choices and Record Choice Sets

**Choice:** A static option for screen components (Radio Buttons, Picklists, Checkboxes, Multi-Select Picklists).
- Configuration: Label, Value (stored value), and Data Type
- Use when options are fixed and known at design time

**Record Choice Set:** Dynamic options generated from a database query.
- Configuration: Object, filter conditions, choice label field, choice value field, sort order
- Use when options come from data (e.g., a list of active Products, a list of Queues)

**Picklist Choice Set:** Automatically generates choices from a picklist field's metadata.
- Configuration: Object and field
- Use when you want choices to stay in sync with picklist field definitions

### Stages

Represent user progress in a multi-screen flow. Display progress indicators (e.g., step 1 of 4).

**Configuration:**
- Create Stage resources (e.g., "Contact Info", "Case Details", "Review", "Confirmation")
- Use Assignment elements to set `{!$Flow.CurrentStage}` and add stages to `{!$Flow.ActiveStages}`
- The Stage progress indicator automatically renders at the top of screen flows

**Assignment syntax for stages:**
```
// set the current stage
Assignment: {!$Flow.CurrentStage} Equals {!Stage_Contact_Info}

// add a stage to the active stages list
Assignment: {!$Flow.ActiveStages} Add {!Stage_Contact_Info}
```

---

## Invocable Actions (Calling Apex from Flow)

### @InvocableMethod

Makes an Apex method callable as a Flow action.

**Annotation attributes:**

| Attribute | Required | Description |
|-----------|----------|-------------|
| `label` | No (recommended) | Display name in Flow Builder. Defaults to method name |
| `description` | No | Description shown in Flow Builder |
| `category` | No | Groups the action under a category. Default: "Uncategorized" |
| `callout` | No | Set to `true` if the method makes HTTP callouts. Default: `false` |

**Requirements:**
- The method must be `public` or `global` and `static`
- Only one `@InvocableMethod` per Apex class
- Input parameter must be `List<T>` (single parameter only)
- Return type must be `void` or `List<T>`
- The class must be an outer class (not an inner class)

**Basic example:**
```java
public class CreateTaskAction {
    // label appears in Flow Builder's action picker
    @InvocableMethod(
        label='Create Follow-Up Task'
        description='Creates a follow-up task for the given record IDs'
        category='Task Management'
    )
    public static List<OutputWrapper> createTasks(List<InputWrapper> inputs) {
        // remember that the input is a List because Flow bulkifies calls --
        // multiple flow interviews can be boxcarred into one Apex call
        List<Task> tasksToInsert = new List<Task>();
        List<OutputWrapper> results = new List<OutputWrapper>();

        for (InputWrapper input : inputs) {
            Task t = new Task();
            t.Subject = input.subject;
            t.WhatId = input.recordId;
            t.ActivityDate = Date.today().addDays(input.daysUntilDue);
            t.OwnerId = input.assigneeId;
            tasksToInsert.add(t);
        }

        // single bulk DML outside the loop
        insert tasksToInsert;

        // build output list (must be same size as input list)
        for (Task t : tasksToInsert) {
            OutputWrapper result = new OutputWrapper();
            result.taskId = t.Id;
            result.success = true;
            results.add(result);
        }
        return results;
    }

    // input wrapper -- each @InvocableVariable becomes a flow input field
    public class InputWrapper {
        @InvocableVariable(label='Record ID' required=true)
        public Id recordId;

        @InvocableVariable(label='Task Subject' required=true)
        public String subject;

        @InvocableVariable(label='Days Until Due' required=false)
        public Integer daysUntilDue;

        @InvocableVariable(label='Assignee User ID' required=false)
        public Id assigneeId;
    }

    // output wrapper -- each @InvocableVariable becomes a flow output field
    public class OutputWrapper {
        @InvocableVariable(label='Created Task ID')
        public Id taskId;

        @InvocableVariable(label='Success')
        public Boolean success;
    }
}
```

### @InvocableVariable

Exposes class properties as input/output fields in Flow Builder.

**Annotation attributes:**

| Attribute | Required | Description |
|-----------|----------|-------------|
| `label` | No | Display name in Flow Builder |
| `description` | No | Description shown in Flow Builder |
| `required` | No | Whether the field is required. Default: `false` |

**Supported data types for @InvocableVariable:**
- Primitives: `String`, `Integer`, `Long`, `Decimal`, `Double`, `Boolean`, `Date`, `DateTime`, `Time`
- `Id`
- `SObject` (any standard or custom sObject)
- `List<T>` of any of the above (for collection inputs/outputs)
- `Blob` (for file content)

---

## Governor Limits Quick Reference

| Limit | Per-Transaction Value | What Triggers It |
|-------|----------------------|------------------|
| SOQL queries | 100 | Each Get Records element execution |
| DML statements | 150 | Each Create/Update/Delete Records element execution |
| Records retrieved (SOQL) | 50,000 | Total rows returned across all Get Records |
| Records per DML | 10,000 | Records passed to a single Create/Update/Delete element |
| CPU time | 10,000 ms | Complex formulas, loops, Apex actions |
| Callouts | 100 | Apex actions with callout=true |
| Email invocations | 5,000 per day (org-wide) | Send Email actions |
| Flow interviews per transaction | 2,000 | Subflows, record-triggered flows on related records |

**Critical pattern:** In a record-triggered flow processing a data load of 200 records, the flow runs once per batch of 200. Each Get Records/Create/Update/Delete inside a Loop multiplied by 200 records can easily exceed limits. Always use the bulkification pattern: Get before loop, assign inside loop, DML after loop.

## Common Mistakes

1. **Get Records returns null but the flow tries to access a field on it** -- The flow throws an unhandled fault: "element tried to access a null record." Fix: Always add a Decision element after Get Records checking `{!Record_Variable} Is Null = {!$GlobalConstant.True}` and route the null path to skip or display an appropriate message.

2. **Using "All fields" in Get Records when only 2-3 fields are needed** -- Retrieving all fields wastes SOQL row size and can contribute to heap size issues in complex flows. Fix: Select "Choose fields and let Salesforce do the rest" and only select the fields you actually reference downstream.

3. **Putting Get Records inside a Loop to look up related data** -- Each lookup inside a 100-iteration loop uses 100 of the 100 SOQL query limit. Fix: Get all related records before the loop using a single Get Records with appropriate filters, then use an Assignment or formula to match records during iteration.

4. **Building one massive flow instead of decomposing into subflows** -- Flows over 50+ elements become impossible to debug and maintain. Fix: Extract reusable logic (error logging, notification sending, validation routines) into separate autolaunched flows and call them via the Subflow element.

5. **Forgetting that Decision outcomes evaluate top-to-bottom** -- A broader condition placed above a more specific one catches records that should have gone to the specific outcome. Fix: Order outcomes from most restrictive to least restrictive. Place the Default Outcome last.

6. **Not bulkifying invocable Apex actions** -- Writing Apex that processes `inputs.get(0)` and ignores the rest of the list. When Flow boxcars multiple interviews, only the first record is processed. Fix: Always loop through the entire input list and return a result list of the same size.

7. **Using CONTAINS() on multi-select picklists** -- CONTAINS returns true for partial matches (e.g., CONTAINS("High;Highway", "High") is true even when you only want the exact value "High"). Fix: Use INCLUDES() for multi-select picklist values, which checks for exact value matches.

8. **Referencing a collection variable where a single variable is expected (or vice versa)** -- Type mismatches between record variables and record collection variables cause save errors or runtime failures. Fix: Pay attention to the "How Many Records to Store" setting on Get Records and use the correct variable type downstream. If you stored "All records," you must loop or use collection operations to access individual records.

9. **Not setting default values on formula null paths** -- A formula like `{!Amount} * 0.1` fails if `{!Amount}` is null. Fix: Wrap in BLANKVALUE: `BLANKVALUE({!Amount}, 0) * 0.1`.

10. **Creating records without mapping all required fields** -- The Create Records element does not validate required fields at design time. At runtime, the DML fails with a REQUIRED_FIELD_MISSING error. Fix: Check the object's required fields (both standard and custom) and map every required field in the Create Records element. Add a fault path to catch any missed fields.

## See Also

- [Screen Flows](./screen-flows.md)
- [Common Patterns: Bulkification](../common-patterns/) (when available)
- [Common Patterns: Error Handling](../common-patterns/) (when available)
- [Record-Triggered Flows](../record-triggered/) (when available)
