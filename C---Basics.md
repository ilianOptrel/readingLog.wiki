# Building C Programs
- [ ] Sticky Bits: [The C Build Process](https://blog.feabhas.com/2012/06/the-c-build-process/)

# Data Structures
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
- Example
```c++
enum colors_t {black, blue, green, cyan, red, purple, yellow, white};
colors_t mycolor;
mycolor = blue;
if (mycolor == green) mycolor = red;
```
- values of enums are convertible to int
- init value will be zero if not differently specified

# Classes
- Extension of Structs: can also contain functions
```c++
class class_name {
  access_specifier_1:
    member1;
  access_specifier_2:
    member2;
  ...
} object_names;
```
- Access specifiers are either `private`, `public` or `protected`
- The **scope operator** (`::`) is used to define a member of a class outside the class itself.
- Constructors
```c++
class Rectangle {
    int width, height;
  public:
    Rectangle (int,int);
    int area () {return (width*height);}
};

Rectangle::Rectangle (int a, int b) {
  width = a;
  height = b;
}
```

# State machines in C++
- [ ] [State Machine Design in C++](https://www.codeproject.com/Articles/1087619/State-Machine-Design-in-Cplusplus-2)

# Wording
- `static`: To refer to a static member m of class T, two forms may be used: qualified name T::m or member access expression E.m or E->m, where E is an expression that evaluates to T or T* respectively.