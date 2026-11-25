# Numeric Textfield

This plugin contains:
* [[Numeric Field|Home#Numeric Field]]
* [[Equation Load Binder|Home#Equation Load Binder]]
* [[Numeric Validator|Home#Numeric Validator]]
* [[Numeric Rounding Formatter|Home#Numeric Rounding Formatter]]
* [[Conditional Value Load Binder|Home#Conditional Value Load Binder]]
* [[Readonly Calculation Load Binder|Home#Readonly Calculation Load Binder]]

## Numeric Field

### Plugin Type

Form Element

### Overview

Numeric Field doesn't allow alphabet on it.

![numeric_field](https://github.com/user-attachments/assets/d4d24f5c-ff91-4068-9eff-9fbc4fe67b95)

### Plugin Properties

* _ID_ - ID
* _Label_ - Menu label
* _Variables_
    * _Field ID_ - Field ID in the same form that will be calculated
    * _Multivalue Operation_ - Operation if the the field id is more than 1
* _Calculation Load Binder_ - Using server load binder for the calculation (server side)
* _Use Simple Javascript Equation_ - Using client side for equation
* _Round Number_ - Round up, round down, and matemathical rounding
* _Calculator_ - Show calculator button to pop up simple calculator to count

## Equation Load Binder

### Plugin Type

Form Load Binder

### Overview

Equation Load Binder evaluates mathematical expressions on the server side (using `exp4j`) based on field values in the form. It is used as a Form Load Binder or inside Numeric Field's _Calculation Load Binder_ property.

![equation_load_binder](https://github.com/user-attachments/assets/318e96ee-a3f1-4e04-844a-6dc275abd1ac)

### Plugin Properties

* _Equation_ - Mathematical expression to calculate using form field IDs/variables (e.g., `x + y - z`). Empty or non-numeric field values default to `0`
* _Round Number?_ - Enable rounding for the calculated result
    * _Rounding Mode_ - Rounding method (`Round Down (Floor)`, `Round Up (Ceiling)`, or `Mathematical Standard (ISO 80000-1)`). Displayed when _Round Number?_ is checked
    * _Decimal Places_ - Number of decimal places to round to (default `0`, e.g., `0` for integers, `2` for currency). Displayed when _Round Number?_ is checked
* _Debug Mode_ - Enable logging of element ID, equation, variable values, errors, and calculation result to the server log
* _Other Data Handling_
    * _Handling for Field Workflow Variable?_ - Enable handling for field workflow variables
    * _Handling for Uploaded Files?_ - Enable handling for uploaded files

## Numeric Validator

### Plugin Type

Form Validator

### Overview

Numeric Validator validates numeric field input as mandatory and/or checks the value against one or more numeric comparison conditions.

![numeric_validator](https://github.com/user-attachments/assets/3d03a81c-98a5-4709-8a20-d4e88fda431a)

### Plugin Properties

* _Mandatory_ - Marks the field as required (adds `*` to the field label and fails validation if the value is missing)
* _Conditions_ - Grid of numeric comparison rules evaluated against the field value
    * _Join_ - Logical operator (`AND` or `OR`) to combine the condition with the previous condition result
    * _Operator_ - Comparison operator (`=`, `<>`, `>`, `>=`, `<`, `<=`)
    * _Value_ - Numeric value to compare against
* _Error Message_ - Custom validation error message shown when conditions fail (supports hash variables; uses the default invalid value message if left blank)

## Numeric Rounding Formatter

### Plugin Type

Datalist Column Formatter

### Overview

Numeric Rounding Formatter formats numeric values by rounding them to a specified number of decimal places. It can be used on DataList columns as well as in Numeric Field's _Formatter_ option.

![numeric_rounding_formatter](https://github.com/user-attachments/assets/52e052e0-1708-4b9c-a509-e93c19144050)


### Plugin Properties

* _Rounding Mode_ - Rounding method (`Round Down (Floor)` or `Round Up (Ceiling)`)
* _Decimal Places_ - Number of decimal places to display after rounding (default `0`, e.g., `0` for integers, `2` for currency)

## Conditional Value Load Binder

### Plugin Type

Form Load Binder

### Overview

Conditional Value Load Binder evaluates conditional statements in sequence and calculates the mathematical formula of the first matching condition on the server side.

![conditional_value_load_binder](https://github.com/user-attachments/assets/f51645bf-60f3-435f-8b3b-125d9667116a)

### Plugin Properties

* _Variables_ - Grid of conditional rules and formulas evaluated from top to bottom (the first matching rule is applied)
    * _Conditional Statement_ - Comparison expression in the format `<fieldId> <operator> <number>` supporting `<`, `<=`, `>`, `>=`, `==`, and `!=` (e.g., `qty >= 10`)
    * _Formula Operation_ - Mathematical expression to evaluate when the condition matches (e.g., `qty * price * 0.9`)
* _Round Number?_ - Enable rounding for the calculated result
    * _Rounding Mode_ - Rounding method (`Round Down (Floor)`, `Round Up (Ceiling)`, or `Mathematical Standard (ISO 80000-1)`). Displayed when _Round Number?_ is checked
    * _Decimal Places_ - Number of decimal places to round to (default `0`, e.g., `0` for integers, `2` for currency). Displayed when _Round Number?_ is checked
* _Other Data Handling_
    * _Handling for Field Workflow Variable?_ - Enable handling for field workflow variables
    * _Handling for Uploaded Files?_ - Enable handling for uploaded files

## Readonly Calculation Load Binder

### Plugin Type

Form Load Binder

### Overview

Readonly Calculation Load Binder is a pass-through load binder that loads and returns the element's current request parameter value without performing any calculation. When selected as Numeric Field's _Calculation Load Binder_, the field becomes read-only while preserving its value.

### Plugin Properties

This plugin has no configurable properties.