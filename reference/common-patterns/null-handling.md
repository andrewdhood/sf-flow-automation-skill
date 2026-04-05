# Null Handling in Flows

> **When to read this:** When building any flow that queries records, evaluates conditions, performs math, or assigns values -- and you need to handle the case where data is missing, empty, or uninitialized without causing runtime errors.

## Rules

- Always add a Decision element immediately after every Get Records element to check whether the result is null before accessing any fields on it. Accessing a field on a null record variable causes the runtime error "The flow failed to access the value for [variable] because it hasn't been set or assigned."
- Always check the "Assign null values to variable(s) if no records are found" checkbox on Get Records elements that use manual output (Choose Fields and Assign Variables). When unchecked, the variable retains its previous value if no records match, which causes silent stale-data bugs in loops.
- When using Automatic Output Handling on Get Records (the default for newer flows), always check whether the record variable itself Is Null rather than checking individual fields, because accessing any field on a null reference throws an error.
- Never use ISNULL() in flow formulas for text fields -- text fields are never technically null, they are empty strings. Always use ISBLANK() instead, which correctly handles both null and empty string ("") values.
- When building Decision element conditions, always use the **Is Null** operator to check for null references (record variables, lookup fields), the **Is Blank** operator (Spring '25+) to check for text values that are null, empty, or whitespace-only, and the **Is Empty** operator (Spring '25+) to check for empty collections.
- Never perform math on a value that might be null without wrapping it in BLANKVALUE() first, because null + 5 = null in flow formulas, not 5.
- When you need to clear a field value in an Assignment or Update Records element, use `{!$GlobalConstant.EmptyString}` for text fields and a formula resource that returns NULL for date, number, and lookup fields. Do not leave the value blank in the Assignment element and assume it will clear the field -- behavior varies by field type.
- Always use BLANKVALUE() over NULLVALUE() in flow formulas. BLANKVALUE() handles both null and empty string values; NULLVALUE() only handles null and fails silently on empty strings for text fields.

## How It Works

### Null vs. Blank String vs. Empty

These three concepts are distinct in Salesforce Flow and behave differently in conditions, formulas, and assignments:

**Null** means the variable has no value at all -- it has never been set, or it was explicitly set to null. A record variable is null when Get Records returns no results (with the null-assignment checkbox checked). A text variable is null when it has never been assigned. Null is not the same as an empty string. Checking `{!myText} Equals ""` does NOT catch null -- the null variable has no value to compare.

**Blank String ("")** means the variable holds a text value, but that value is an empty string with zero characters. This commonly happens when a user submits a screen flow with a text input left empty, or when a text field on a record exists but contains no data. A blank string is a real value -- it is not null. `ISNULL({!myText})` returns false for a blank string, but `ISBLANK({!myText})` returns true.

**Empty Collection** means a collection variable (list) has been initialized but contains zero elements. This is different from a null collection (which was never set). Use the **Is Empty** operator (Spring '25+) to check for empty collections, or check `{!myCollection.Count} Equals 0` in older API versions.

### The Get Records Null Checkbox

The "Assign null values to variable(s) if no records are found" checkbox appears on Get Records elements when you use manual output (Choose Fields and Assign Variables mode, or the older Choose Fields and Let Salesforce Do the Rest mode with "First record only").

**When checked (recommended):** If the query returns no records, all output variables are set to null. You can then use a Decision element to check for null and handle the no-results case cleanly.

**When unchecked (dangerous in loops):** If the query returns no records, the output variables retain whatever value they held before the Get Records element executed. This is the source of the classic stale-value-in-loop bug:

1. Your flow loops through a collection of Contacts.
2. Inside the loop, a Get Records element looks up each Contact's related Account.
3. Contact #1 has an Account -- the variable is set to that Account.
4. Contact #2 has no Account -- the variable is NOT cleared because the checkbox is unchecked.
5. Your flow now processes Contact #2 using Contact #1's Account data.

This bug is silent -- no error is thrown, the flow completes "successfully," but the data is wrong.

With **Automatic Output Handling** (the modern default), the flow automatically stores the first record in a generated variable. If no records are found, that variable is set to null. There is no checkbox -- null assignment is the built-in behavior. Always check the variable itself for null using `{!Get_Records_Element} Is Null {!$GlobalConstant.True}`.

### Decision Element Operators for Null Checking

| Operator | Available Since | What It Checks | Use For |
|----------|----------------|---------------|---------|
| **Is Null** | Always available | Whether the value is null (no value assigned) | Record variables, lookup fields, any variable that might never have been set |
| **Equals** (blank) | Always available | Whether the value equals empty string "" | Text fields only -- does NOT catch null |
| **Is Blank** | Spring '25 | Whether a text value is null, empty string, or whitespace-only. For non-text types, checks whether the value is null. | Preferred for text fields -- catches both null and "" in one check |
| **Is Empty** | Spring '25 | Whether a collection contains zero elements | Collection variables only |

Before Spring '25, checking for "no value" on a text field required two conditions: `Is Null` OR `Equals {!$GlobalConstant.EmptyString}`. The **Is Blank** operator eliminates this by checking both in a single condition.

### Formula Functions for Null Handling

**ISBLANK(expression)** -- Returns TRUE if the expression is null, an empty string, or (for text) whitespace only. Works on all field types. This is the recommended function for null checking in flow formulas.

**ISNULL(expression)** -- Returns TRUE only if the expression is null. Does NOT return TRUE for empty strings. Because text fields in Salesforce are never technically null (they default to ""), ISNULL() on a text field always returns FALSE. Avoid this function; use ISBLANK() instead.

**BLANKVALUE(expression, substitute)** -- If the expression is null or blank, returns the substitute value. Works for all data types. Example: `BLANKVALUE({!InputAmount}, 0)` returns 0 if InputAmount is null or blank.

**NULLVALUE(expression, substitute)** -- If the expression is null, returns the substitute value. Does NOT trigger on empty strings. Use BLANKVALUE() instead for consistent behavior.

**IF(ISBLANK(...), default, value)** -- Explicit branching pattern when BLANKVALUE is not flexible enough (e.g., when you need to apply different logic, not just substitute a default).

### Null in Formula Math

Null values in flow formulas propagate through arithmetic operations. The result of any math expression involving null is null:

| Expression | Result | Why |
|-----------|--------|-----|
| `null + 5` | null | Null propagates |
| `null * 10` | null | Null propagates |
| `null & "text"` | "text" | Text concatenation treats null as "" |
| `5 / null` | null | Null propagates (no divide-by-zero error) |

To safely perform math on potentially null values, wrap each operand in BLANKVALUE():

```
BLANKVALUE({!Amount}, 0) + BLANKVALUE({!Tax}, 0)
```

This ensures the formula returns a numeric result even when one or both inputs are null.

Note: The critical update "Return Null Values in Process and Flow Formulas" (enforced in older releases) changed the legacy behavior where flow formulas treated null numbers as zero. After this update, null numbers in flow formulas are truly null. All modern orgs have this update enforced, so null math always propagates null.

## Configuration Examples

### Example 1: Safe Get Records with Null Check (Automatic Output Handling)

1. Add a **Get Records** element. Object: Account. Filter: `Id Equals {!recordId}`. Use Automatic Output Handling (the default).
2. Immediately after, add a **Decision** element:
   - Outcome 1 ("Account Found"): `{!Get_Account}` **Is Null** `{!$GlobalConstant.False}`
   - Default Outcome ("No Account Found"): handles the null case.
3. Only access `{!Get_Account.Name}`, `{!Get_Account.Id}`, etc. in the "Account Found" path.

### Example 2: Safe Get Records with Null Check (Manual Output)

1. Add a **Get Records** element. Object: Contact. Filter: `AccountId Equals {!varAccountId}`. Store: First Record Only. Assign to: `{!varContact}`.
2. **Check the "Assign null values to variable(s) if no records are found" checkbox.**
3. Add a **Decision** element:
   - Outcome 1 ("Contact Found"): `{!varContact}` **Is Null** `{!$GlobalConstant.False}`
   - Default Outcome: handles the no-contact case.

### Example 3: Null-Safe Math Formula

Create a Formula resource (type: Number, decimal places: 2):

```
BLANKVALUE({!LineItem.UnitPrice}, 0) * BLANKVALUE({!LineItem.Quantity}, 1)
```

This returns 0 if UnitPrice is null, and treats a null Quantity as 1 rather than producing a null result.

### Example 4: Clearing a Field Value

**To clear a text field:**
- Assignment element: `{!varRecord.Description}` **Equals** `{!$GlobalConstant.EmptyString}`

**To clear a date field:**
- Create a Formula resource (type: Date): value = `NULL`
- Assignment element: `{!varRecord.CloseDate}` **Equals** `{!formulaNull}`

**To clear a lookup field:**
- Assignment element: `{!varRecord.AccountId}` **Equals** `{!$GlobalConstant.EmptyString}`
- (Or use a formula resource that returns NULL)

### Example 5: Using Is Blank in Decision Elements (Spring '25+)

1. Add a **Decision** element after a screen that collects user input.
2. Outcome "Has Email": `{!screenEmail}` **Is Blank** `{!$GlobalConstant.False}`
3. Default Outcome "No Email Provided": handles null, empty string, and whitespace-only input in a single condition.

This replaces the older two-condition pattern:
- ~~`{!screenEmail} Is Null {!$GlobalConstant.False}` AND `{!screenEmail} Not Equal To {!$GlobalConstant.EmptyString}`~~

## Common Mistakes

1. **Accessing fields on a Get Records result without checking for null first.** If the query returns no records, `{!Get_Account.Name}` throws "The flow failed to access the value for Get_Account.Name because it hasn't been set or assigned." Always add a Decision element to check for null before accessing any fields.

2. **Leaving the "Assign null values to variable(s) if no records are found" checkbox unchecked in a loop.** When the checkbox is unchecked and a Get Records element inside a loop returns no results, the output variable retains the value from the previous loop iteration. This silently produces wrong data -- the flow does not error, it just processes stale records.

3. **Using ISNULL() instead of ISBLANK() on text fields in formulas.** Text fields are never null in Salesforce -- an empty text field is an empty string (""), not null. ISNULL() on a text field always returns FALSE. Use ISBLANK(), which returns TRUE for both null and empty string.

4. **Using the "Equals" operator with an empty value to check for null.** `{!myVariable} Equals {!$GlobalConstant.EmptyString}` only matches empty strings, NOT null values. A null variable does not equal anything. Use the **Is Null** operator or (Spring '25+) the **Is Blank** operator instead.

5. **Performing math on potentially null values without BLANKVALUE().** `{!Amount} + {!Discount}` returns null if either value is null. Wrap each operand: `BLANKVALUE({!Amount}, 0) + BLANKVALUE({!Discount}, 0)`.

6. **Assuming a screen input that the user left blank is null.** Screen text inputs that the user leaves empty produce an empty string (""), not null. Screen text inputs that never rendered (e.g., behind a visibility condition that was false) may be null. Use **Is Blank** (Spring '25+) to catch both cases.

7. **Confusing an empty collection with a null collection.** A collection variable that was initialized but has zero items is empty, not null. A collection variable that was never set is null. Use **Is Empty** (Spring '25+) to check for zero-element collections, and **Is Null** to check for uninitialized collections. In older API versions, check `{!myCollection} Is Null` for null, and `{!myCollection.Count} Equals 0` for empty.

8. **Using NULLVALUE() instead of BLANKVALUE() for default values.** NULLVALUE() only substitutes when the value is null, not when it is an empty string. BLANKVALUE() substitutes for both null and empty string. Since text fields are typically empty strings rather than null, NULLVALUE() fails silently on them.

9. **Trying to clear a date or number field by assigning an empty string.** Date and number fields do not accept `{!$GlobalConstant.EmptyString}`. To clear them, create a formula resource of the correct type (Date, Number) whose formula is simply `NULL`, and assign that formula resource to the field.

10. **Not handling null in text concatenation and assuming it will error.** Unlike math operations, text concatenation treats null as an empty string: `null & "hello"` = `"hello"`. This means concatenation will not fail on null values, but it can produce unexpected output (e.g., "Dear ," when a name is null). Always check for null before building user-visible strings.

## See Also

- [Fix Issues Caused by a Null Value in a Flow (Trailhead)](https://trailhead.salesforce.com/content/learn/modules/flow-troubleshooting/fix-issues-caused-by-a-null-value-in-a-flow) -- Interactive module on null troubleshooting.
- [Automatic Output Handling and Null Checking (UnofficialSF)](https://unofficialsf.com/automatic-handling-null/) -- Deep dive on Automatic Output Handling and null check patterns.
- [Configure Conditions More Easily with Is Blank and Is Empty (Spring '25 Release Notes)](https://help.salesforce.com/s/articleView?id=release-notes.rn_automate_flow_builder_isblank_isempty.htm&language=en_US&release=250&type=5) -- Official documentation on the new operators.
- [Flow Operators in Decision, Wait, and Collection Filter Elements](https://help.salesforce.com/s/articleView?id=platform.flow_ref_operators_condition.htm&language=en_US&type=5) -- Complete operator reference.
- [Salesforce Flow: Blank String vs Null (Stuart Werner)](https://www.linkedin.com/pulse/salesforce-flow-blank-string-vs-null-stuart-werner) -- Practical comparison with examples.
- [Return Null Values in Process and Flow Formulas (Critical Update)](https://help.salesforce.com/s/articleView?id=release-notes.rn_forcecom_flow_cruc_formula.htm&language=en_US&release=224&type=5) -- Background on the formula null-handling critical update.
- [Avoid Null Pointers in Salesforce Flows (Tether)](https://tether.ie/avoid-null-pointers-in-flows/) -- Additional patterns for null-safe flow design.
