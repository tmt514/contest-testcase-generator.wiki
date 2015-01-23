Welcome to the contest-testcase-generator wiki!

# 測資產生器

## 網站架構

### Generate Testcase

### Check Testcase

### Validate Testcase

* Combine testcases into different formats
* UI to select/reform test cases
* Testcase pool: let judge know what are the tricky test cases.

## 格式架構 (default.in.spec)

1. Type Declaration
2. Formatting
3. Constraints

```
<Type Declaration>
###
<Formatting>
###
<Constraints>
```

* Unless specified, the type of any variable will be an integer.

### Type Declaration

#### Statements can be:

* <_variable_>{, <_variable_>, ...} : <_type_>
* <_variable_>[<_range_>] : <_type_>
* <_variable_>\_{<_index variables_>} : <_type_>

#### The rules

* <_type_> = integer | integer(_range constraint_) | double | double(_range constraint_) | string | string(_range constraint_, [_available characters_]) | grid(_nrows_, _ncols_, [_available characters_])
* <_range_> = <_expr_> | <_expr_>..<_expr_> | <_expr_>:<_expr_> | <_expr_>:<_expr_>:<_expr_>
* <_index variables_> = [abcdefghijklmnopqrstuvwxyz]
* <_range constraint_> = <_range_> | <_op_> <_expr_> [, <_op_> <_expr_>, ...]

#### Examples

##### Basic usage
```
T, n, m: integer
s: string
```

##### With range constraint
```
T: integer(<=100, >=1)
n, m: integer(<=1e9, >=0)
```

##### Arrays
```
T: integer(<=100)
n, m: integer(<=10^5)
a[1..n]: integer(<=10^9, >=0)
b[1..n, 1..m]: integer(<=10^9, >=0)
```

### Formatting

### Constraints