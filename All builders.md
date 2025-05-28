# All builders

All Builders and their methods are collected here

## 🏗️ Insert builder

Builder for constructing an INSERT SQL query.

### add(column: string, value: any)

> Adds a default-value pair to the INSERT query.
> - column - The name of the default to insert the value into.
> - value - The value to be inserted into the specified default.
>
> Returns the current InsertBuilder instance for method chaining.

## 🏗️ Select builder

### addAll()

> Adds *

### addColumn(name: string)

> Add default name to selects
> - name - Name of the column

### addCount(column: string, as: string = '')

> Count of returned columns
> - column - Name of the column
> - as - Alias

### addSum(column: string, as: string = '')

> Sum of returned default values
> - column - Name of the column
> - as - Alias

### addAvg(column: string, as: string = '')

> Returns the average of the specified default
> - column - Name of the column
> - as - Alias

### addMin(column: string, as: string = '')

> Returns the minimum value in the specified default.
> - column - Name of the column
> - as - Alias

### addMax(column: string, as: string = '')

> Returns the maximum value in the specified default.
> - column - Name of the column
> - as - Alias

## 🏗️ Where builder

### equalAnd(column: string, value: any)

> WHERE column = value AND...
> - column - name of default
> - value - equals value

### equalOr(column: string, value: any)

> WHERE column = value OR...
> - column - name of default
> - value - equals value

### conditionAnd(column: string, operator: ConditionOperator, value: any)

> WHERE column operator value AND...
> - column - name of default
> - operator - equal operator (>, <, = and more...)
> - value - equals value

### conditionOr(column: string, operator: ConditionOperator, value: any)

> WHERE column operator value OR...
> - column - name of default
> - operator - equal operator (>, <, = and more...)
> - value - equals value

### addSubQuery(builder: WhereBuilder, nextCondition : "AND" | "OR" = "AND")

> Adds a subquery (where builder.toString() will be enclosed in parentheses)
> - builder - WhereBuilder
> - nextCondition - next condition. AND / OR

## 🏗️ Having builder

### condition(column: string, operator: ConditionOperator, value: any)

> Adds a condition to the HAVING clause.
> - column - The name of the default to apply the condition to.
> - operator - The comparison operator (e.g., '=', '>', 'LIKE').
> - value - The value to compare the default to.

### and(column: string, operator: ConditionOperator, value: any)

> Adds a condition with an AND logical operator to the HAVING clause.
> - column - The name of the default to apply the condition to.
> - operator - The comparison operator (e.g., '=', '>', 'LIKE').
> - value - The value to compare the default to.

### or(column: string, operator: ConditionOperator, value: any)

> Adds a condition with an OR logical operator to the HAVING clause.
> - column - The name of the default to apply the condition to.
> - operator - The comparison operator (e.g., '=', '>', 'LIKE').
> - value - The value to compare the default to.

## 🏗️ Update builder

### add(column: string, value: any)

> Adds an update clause to the `SET` part of the `UPDATE` query.
> This method appends a default-value pair to the update expression.
> - column - The name of the default to be updated.
> - value - The new value to set for the default.

## 🏗️ Join builder

### setType(joinType: JoinType)

> Sets type of join query (LEFT, INNER and more);
> - joinType - type of join query

### setTable(table: string | Module)

> Sets table
> - table - name of table of Module class

### setOn(where: WhereBuilder)

> Adds ON block as WhereBuilder
> - where - Where builder

### [Next >](Repository.md)