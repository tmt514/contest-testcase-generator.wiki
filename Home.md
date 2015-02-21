Welcome to the contest-testcase-generator wiki!

# 測資產生器

## 網站架構

### Generate Testcase

### Check Testcase

### Validate Testcase

* Combine testcases into different formats
* UI to select/reform test cases
* Testcase pool: let judge know what are the tricky test cases.

![](https://docs.google.com/drawings/d/1qWFClNsV6nuOY33hKqP_GbfwiQc9XQhUCmWKocv3fxY/pub?w=960&h=720)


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

#### Primitive(Supported) Types

* integer
* double
* string
* grid
* graph
* tree
* counter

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

#### 注意事項

* 如果是 ${變數名稱}，代表 evaluate，直接使用該變數之值。
* 如果是 {變數名稱}，代表 generate & evaluate，產生後直接輸出該變數之值。

```
- IF q == 1 THEN DO           //這裡的變數 q 會直接生成後，拿來做判斷。
$q x y                        //我是註解：q 並不會重新生成，而會直接使用前一次產生的值。
- END ELSE DO
$q c
- END
```

#### Syntax

* `-` <_Code Segment_>
* `- REPEAT <range> DO ... END`
* `- REPEAT <index>(<range>)[, <index>(<range>)] DO ... END`
* `- IF <cond> THEN DO ... END`
* `- IF <cond> THEN DO ... END ELSE DO ... END`
* `- WHILE <cond> DO ... END`

#### Examples

##### GCD
```
T
- REPEAT $T DO
n m
- END
```

##### LIS
```
T
- REPEAT $T DO
  n
  a[1] a[2] ... a[n]
- END
```

##### Maze
```
T
- REPEAT $T DO
  n m
  g(n, m)
- END
```

##### Simple Graph
```
n m
a[1] b[1]
a[2] b[2]
...
a[m] b[m]
```

```
n m
- REPEAT i($m) DO
a[i] b[i]
- END
```

##### Adjacency matrix
```
n
- REPEAT i($n), j($n) DO
a[i][j]
- END
```

### Constraints