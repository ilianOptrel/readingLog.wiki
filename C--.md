# Data Structures
- Syntax
```c++
struct type_name {
member_type1 member_name1;
member_type2 member_name2;
member_type3 member_name3;
.
.
} object_names;
```
- don't use object names

## Pointers to structs
- Syntax
```c++
movies_t amovie;
movies_t * pmovie;
pmovie = &amovie;
```
- Dereferencing
   - `pmovie->name` = `(*pmovie).name`
   - `*pmovie.name` = `*(pmovie.name)`

# Other Data Types
## Aliases
- `typedef unsigned int WORD;` = `using WORD = unsigned int;`
- use `using`, `typedef` is historical

## Unions
```c++
union mix_t {
  int l;
  struct {
    short hi;
    short lo;
    } s;
  char c[4];
} mix;
```
- all members are referring to the same location

## Enums
```c++
enum type_name {
  value1,
  value2,
  value3,
  .
  .
} object_names;
- Syntax
```c++
enum type_name {
  value1,
  value2,
  value3,
  .
  .
} object_names;
```