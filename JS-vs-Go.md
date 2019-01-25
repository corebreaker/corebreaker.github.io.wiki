This page presents the equivalences of pieces of code between Javascript (EC8/2017) and GoLang (v1.11).
For curious persons, all informations about GoLang is at: [https://golang.org/doc/](https://golang.org/doc/).

## Variables

### Declarations
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* Mutables variables */
let v1, v2;


// Mutables variables
/* with initialization */
let v5 = 'A', v6 = 'B';











/* Constants with litterals */
const c1 = 'K';


/* Immutable variable */
const v0 = f1();

```

</td>
      <td>

```go
/* Mutables variables */
var v1, v2 string
var v3 string, v4 string

/* Mutables variables
 with initialization */
var v5 = "A", v6 = "B"
var v7 string = "C", v8 string = "D"

// Another ways to have
// declarations with initialization
v9 := "E"
v10 := "F"

v11 := "G"; v12 := "H"

v13, v14 := "I", "J"

/* Constants with litterals (*) */
const c1 = "K"
const c2 string = "L"

/* Immutable variable */
// No equivalent (**)
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: Constants must be litterals of one theses types:
- Numbers (integers, floats, or complex numbers),
- Strings,
- Runes.

A constant declaration can't contains operations even, except for addition and substrations to have a complex number litteral.

**(\**)**: In Go, there is no global scope. The highest scope is the package scope. That's limits manipulations of variables at least to a same package which that circumvents bad side effects. Therefore no need to have immutables variables. However, that doesn't forbid immutable objects !


### Data Types
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* Null value */
let n = null;

/* Empty value */
let e = undefined;

/* Boolean (**) */
let b = true;

/* Integer */
let i = 123;

/* Float */
let f = 12.3;

/* Complex number */
// Use a library like:
// http://mathjs.org

/* String */
let s = 'Hello';

/* Character */
// (JS: string of length 1)
let c = 'L';


/* Dynamic length list */
// (JS: Array)
let a = [1, '2', 3.4];

/* Static length list */
// Obviously, that's not exit in JS


/* Typed Array */
let a1 = new Int8Array([-128, 15]);
let a2 = new Uint8Array([0, 46]);
let a3 = new Int16Array([-32768]);
let a4 = new Uint16Array([0, 1000]);
let a5 = new Int32Array([-100000]);
let a6 = new Uint32Array([0, 100]);
let a7 = new Float32Array([1.9]);
let a8 = new Float64Array([-12e10]);

/* Associative Map
 with string keys (JS: Object) */
let o = {a: 10, b: 'ABC'};




/* Other associative Map */
// Unfortunately,
//   that's not exit in JS



/* Channels */
// No equivalent, specific to Go (+)

/* Structures */




// ==> The best candidate for JS
let v = {a: 10, b: 20};

/* Enumeration */
const enum = Object.freeze({
  CST1: 0,
  CST2: 1,
  CST3: 2
});

/* Pointer */
// No equivalent, specific to Go (×)

/* Function */
let f = () => 1;
```

</td>
      <td>

```go
/* Null value */
n := nil

/* Empty value */
// No equivalent, specific to JS (*)

/* Boolean (**) */
b := true

/* Integer */
i := 123

/* Float */
f := 12.3

/* Complex number */
x1 := 1i // Not: `x1 := i`
x2 := 3.4 + 1.5i

/* String */
s := "Hello"

/* Character (++) */
// (Go: `rune` or `byte` type)
cr := rune('L')
cb := byte('L')

/* Dynamic length list */
// (Go: Slice)
a := []interface{}{1, "2", 3.4}

/* Static length list */
sla1 := [2]interface{}{1, "2"}
sla1 := [...]interface{}{1, "2"}

/* Typed Array */
a1 := [...]int8 {-128, 15}
a2 := [...]uint8 {0, 46}
a3 := [...]int16 {-32768}
a4 := [...]uint16 {0, 1000}
a5 := [...]int32 {-100000}
a6 := [...]uint32 {0, 100}
a7 := [...]float32 {1.9}
a8 := [...]float64 {-12.34e10}

/* Associative Map
 with string keys (Go: Map) */
o := map[string]interface{}{
  "a": 10,
  "b": "ABC",
}

/* Other associative Map */
m := map[float32]string{
  12.4: "ABC",
  45e-10: "XYZ",
}

/* Channels */
ch := make(chan int)

/* Structures */
type tStruct struct{
   F1 int
   F2 string
}

v := tStruct{a: 10, b: 20}

/* Enumeration */
const (
  CST1 = iota
  CST2
  CST3
)

/* Pointer */
p := new(int)

/* Function */
f := func() string { return 1 }
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: In JS, uninitialized values have the `undefined` value. But in Go, uninitialized values have the zero value and all types in Go have a `zero` value:
```go
var i int     // 0
var f float32 // 0.0
var b bool    // false
var s string  // ""
```

And for other complex types like structure, the `zero` value is a value which contains `zero values`:
```go
type S struct {
  i int
  s string
}

var cts S      // S{ i: 0, s: "" }
var cta [3]int // [3]int{0, 0, 0}
```

**(\**)**: Booleans are differents in JS and in Go

<table>
  <thead>
    <tr>
      <th></td>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Declaration</th>
      <td align="center">All variables can contain boolean values.</td>
      <td align="center">Only variable of `bool` type can contain a boolean value.</td>
    </tr>
    <tr>
      <th>Values</th>
      <td align="center">All values can be used as a boolean value.</td>
      <td align="center">Only the `true` litteral, the `false` literral or a result of a comparison operation can be a boolean value.</td>
    </tr>
  </tbody>
</table>

**(+)**: JS is not naturally designed for multithreading, so in JS no need of IPC. That's a totally different thing for Go that is designed and oriented for multithreading. Channel is the basic element of communication between threads.

**(++)**: In Go there is 2 type of characters, bytes and runes. Bytes have a size of one octet (8 bits) and runes have a size of 4 octets (32 bits). Bytes represents basic contents of a stream (like a file), it's the «raw content» of a string. Runes are the real representation of a character in a string, cause runes contains unicode values. Byte type is an alias to the uint8 type, and rune type is an alias to the int32 type. Therefore, Go can have a table of 2147483648 characters.

**(×)**: In JS all values are references, but in Go, value can be copied. Pointers in Go are similar to C language except that in Go you cannot use arithmetic operations on pointers.

The basic exemple is with structures:
```go
type S struct {
  i int
}

x := S{1234}
y := x   // copy of the value
u := &x  // reference on the `x` variable
v := u   // copy of the pointer, so the reference

y.i = 4321
fmt.Println(x.i) // Show the value: 1234

v.i = 1111
fmt.Println(u.i) // Show the value: 1111
fmt.Println(x.i) // Show the value: 1111
```

With the instruction `v.i = 1111`, the content of `x` variable has been modified too via the pointer.
Unlike to C language, no need to use an arrow operator (`->`) to access to the structure field so no need to do `v->i`.

In Go, you have a synthetic writing of the initialization of a pointer on a structure. Instead of that:
```go
a := S{1234}
p := &a
```

You can write:
```go
p := &S{1234} // Indeed, this is the best practice in Go
```

### Assignments
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* Basic instruction */
v1 = 'A';
v2 = 'B';

/* Multiple values (*) */
[ v1, v2 ] = [ 'Val1', 'Val2' ];
{ v1, v2 } = { v1: 'Val1', v2: 'Val2' };

/* Swaping (*) */
[ v1, v2 ] = [ v2, v1 ];
{ v1, v2 } = { v1: v2, v2: v1 };

/* Rotation (*) */
[ v1, v2, v3 ] = [ v2, v3, v1 ];
```

</td>
      <td>

```go
/* Basic instruction */
v1 = "A"
v2 = "B"

/* Multiple values */
v1, v2 = 'Val1', 'Val2'


/* Swaping */
v1, v2 = v2, v1


/* Rotation */
v1, v2, v3 = v2, v3, v1
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: In these case, JS use destructuring.


## Casts
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* Standard cast (*) */
let a = String(12);
let b = Number("12");
let c = Math.trunc(12.2);

/* Type assertion */
// No equivalent, specific to Go (+)
```

</td>
      <td>

```go
/* Standard cast (**) */
a := strconv.Itoa(12)
b, _ := strconv.Atoi("12")
c := int(12.2)

/* Type assertion */
a = b.(string)
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: Indeed, cast in JS are conversion, we just call object constructors.
Number in JS is the type for integer and float, there is no conversion between integers and float, we just use functions like `Math.trunc`.

**(\**)**: For simple types, you can use static casts like that: `type(value)`, for example:
```go
b := rune('A')
i := int(12.3)
n := float32(i)
```

**Beware of the notion of simple type.** String are not a simple type. Technically speaking, strings are list of characters, that's a complex type. Indeed, it's an array of bytes, an array of values of type `byte`. So all these lines are equivalents (not identical, just equivalents):
```go
s1 := "Hello"
s2 := [...]byte{72, 101, 108, 108, 111}
```

But, some casts are possible with strings:
```go
bs := []byte("Hello")
rs := []rune("Hello")

s1 := string(bs) // cast slice of bytes to string
s2 := string(rs) // cast slice of runes to string

r1 := rune(s1[1])
r2 := rune('A')
b := byte('A')

s3 := s1 + string(r2) + string(b) // Casts of some characters to string
```

In Go, with these casts, strings can be seen as a slice of byte which is like a stream of bytes like files. Or they can be seen as a slice of rune which is the real appearance of a string in source code.

**(+)**: Used on values of a type « interface »:
```go
var x interface{}

x = "String Value"
// Here `x` is still of type `interface{}`.
// So `(x + ", and another")` is forbidden, the operands has different types.

y := x.(string) + ", and another" // It's good, the 2 operands are strings

```


## Functions
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* Named */
const f = function(a, b) {
  return a + b;
};

const g = (a, b) => {
  return a + b;
};

/* Anonymous */
function(a, b) {
  return a + b;
}

(a, b) => {
  return a + b;
};

/* Lambda */
(a, b) => a + b;



/* Return mutiple values */
// (JS: by destructuring)
const frm = (a) => {
  return [a+1, a+2, a+3];
};

const [r1, r2, r3] = frm(1234);

/* Variadic arguments */
const h = (a, ...b) => {
  return a + b[0] + b.length;
};

/* Static Call */
h(1, 2);
h(0, ...lst);

/* Dynamic Call */
f.apply(scope, [arg1, arg2]);
f.call(scope, arg1, arg2);





```

</td>
      <td>

```go
/* Named */
func f(a, b int) int {
  return a + b
}





/* Anonymous */
func(a, b int) int {
  return a + b
}





/* Lambda */
func(a, b int) int {
  return a + b
}

/* Return mutiple values */
// (Go: no trick, it's natural)
func frm(a int) (int, int, int) {
  return a+1, a+2, a+3
}

r1, r2, r3 := frm(1234)

/* Variadic arguments */
func h(a int, b ...int) int {
  return a + b[0] + len(b)
}

/* Static Call */
h(1, 2)
h(0, lst...)

/* Dynamic Call */
v1 := reflect.ValueOf(arg1)
v2 := reflect.ValueOf(arg2)
args := []reflect.Value{v1, v2}
reflect.ValueOf(scope.f).Call(args)

vscope := reflect.ValueOf(scope)
vscope.MethodByName("F").Call(args)
```

</td>
    </tr>
  </tbody>
</table>


## Operators
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* Unary operators */
a = +b;
a = -b;
a = ~b;
a = b++;
a = ++b;
a = b--;
a = --b;

/* Binary operators */
a = b + c;
a = b - c;
a = b * c;
a = b / c;
a = b % c;
a = b ** c;
a = b & c;
a = b | c;
a = b ^ c;
a = b & (~c);
a = b << c;
a = b >> c;
a = b < c;
a = b <= c;
a = b > c;
a = b >= c;
a = b == c;
a = b === c;
a = b != c;
a = b !== c;

/* Assignments operators */
a += b;
a -= b;
a *= b;
a /= b;
a %= b;
a **= b;
a &= b;
a |= b;
a ^= b;
a &= ~b;
a <<= b;
a >>= b;

/* Boolean operators */
//  > if operands are booleans
a = !b;
a = b && c;
a = b || c;

//  > if operands are not booleans
a = !b;
a = b && c;
a = b || c;

/* Ternary operator */
a = test1() ? b : c;

/* Value operators */
a = typeof b;
a = b instanceof c;

/* Map operator */
// (Map is for an Object in JS)
a = b in c;
```

</td>
      <td>

```go
/* Unary operators */
a = +b
a = -b
a = ~b
a = b; b++
b++; a = b
a = b; b--
b--; a = b

/* Binary operators */
a = b + c
a = b - c
a = b * c
a = b / c
a = b % c
a = math.Pow(b, c)
a = b & c
a = b | c
a = b ^ c
a = b &^ c
a = b << c
a = b >> c
a = b < c
a = b <= c
a = b > c
a = b >= c
a = b == c
a = b === c
a = b != c
a = b !== c

/* Assignments operators */
a += b
a -= b
a *= b
a /= b
a %= b
a = math.Pow(a, b)
a &= b
a |= b
a ^= b
a &^= b
a <<= b
a >>= b

/* Boolean operators */
//  > if operands are booleans
a = !b;
a = b && c
a = b || c

//  > if operands are not booleans
// No equivalent (*)



/* Ternary operator */
// No equivalent (**)

/* Value operators */
a = reflect.TypeOf(b)
_, a = b.(c) // Type assertion (+)

/* Map operator */
// (In Go, only on `map` types)
_, a = c[b]
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: In Go, boolean operator is only applied on boolean operands, values must be converted to boolean before to be used with these operators.

**(\**)**: There is not ternary operator in Go and no equivalent expression. Such expression must be changed to this instruction:
```go
if test1() { a = b } else { a = c }
```

**(+)**: In Go, there is not an `instanceof` operator, we use an type assertion. The second argument of the result indicates if the assertion has been done with success. It's not a «is instance of» question, it's more a «can be seen as» question, but it's what is the nearest notion of instance compatibility.


## Control Flow

### If/Then/Else
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* With instruction blocks */
if (test1()) {
  f1();
} else {
  f2();
}

/* Without instruction blocks */
if (test1())
  f1();
else
  f2();


/* `If`-scoped variable
 (Variable local to `if`) */
// No equivalent,
//  JS can't do that






```

</td>
      <td>

```go
/* With instruction blocks */
if test1() {
  f1()
} else {
  f2()
}

/* Without instruction blocks (*) */
if test1() {
  f1()
} else {
  f2()
}

/* `If`-scoped variable
 (Variable local to `if`) */
if localVal := f(); localVal == 1 {
  f3(localVal)
} else {
  f4(localVal)
}

// Error, `localVal` is not defined
fmt.Println(localValue)
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: For all instruction blocks are mandatory in Go even with only one instruction.


### Switch
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* Basic statement */
switch(value) {
  // Simple case
  case 'A':
    f1();
    break;

  // Multiple cases
  case 'B':
  case 'C':
    f2();
    break;

  // Common case
  case 'D':
    f3();

  case 'E':
    common1();
    break;

  // Conditionnal common case
  case 'F':
    if (test1()) { 
      f3();
    } else {
      break;
    }
  case 'G':
    common2();
    break;

  // Default case
  default:
    f4();
    break;
}

/* Heterogeneous types */
let withAnyType = aValue;

switch (withAnyType) {
  case "ABC":
    f1();
    break;

  case 12.3:
    f2();
    break;

  case true:
    f3();
    break;

  case null:
    f4();
    break;
}

/* Switch used as an
 `if/else-if/else` statement */
switch (true) {
  case a == 1234:
    f1();
    break;

  case x > 3:
    f2();
    break;

  default:
    f3()
    break;
}

/* `Switch`-scoped variable
 (Variable local to `switch`) */
// No equivalent,
//  JS can't do that





/* Switch on types */
switch (typeof value) {
  case 'number':
    f5(value);
    break;

  case 'boolean':
    f6(value);
    break;

  case 'string':
    f7(value);
    break;
}
```

</td>
      <td>

```go
/* Basic statement */
switch value {
  // Simple case
  case "A":
    f1()


  // Multiple cases
  case "B", "C":
    f2()



  // Common case
  case "D":
    f3()
    fallthrough
  case "E":
    common1()


  // Conditionnal common case
  case "F":
    if test1() { 
      f3()
      fallthrough
    }

  case "G":
    common2()


  // Default case
  default:
    f4()

}

/* Heterogeneous types (*) */
var withAnyType interface{} = aValue

switch (withAnyType) {
  case "ABC":
    f1()


  case 12.3:
    f2()


  case true:
    f3()


  case nil:
    f4()

}

/* Switch used as an
 `if/else-if/else` statement */
switch {
  case a == 1234:
    f1()


  case x > 3:
    f2()


  default:
    f3()

}

/* `Switch`-scoped variable
 (Variable local to `switch`) */
switch localVal := f(); localVal / 2 {
  case 5: f4(localVal)
}

// Error, `localVal` is not defined
fmt.Println(localValue)

/* Switch on types */
switch v := value.(type) {
  case int:
    f5(v) // f5 accepts a `int` arg


  case bool:
    f6(v) // f5 accepts a `bool` arg


  case string:
    f7(v) // ditto with `string`

}
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: In go to use a `switch` statement with heterogeneous the variable must have an heterogeneous type like `interface{}`


### Loops
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
/* `for` statement */
// With an instruction block
for (let i = 0; i < 10; i++) {
  f1(i);
}

// Without instruction block
for (let i = 0; i < 10; i++)
  f1(i);


/* `while` statement */
while (test1()) {
  f2();
}

/* `do/while` statement */
do {
  f2();
} while (test1());


/* Infinite loop */
while (true) {
  if (test1()) {
    break
  }

  f2();
}

/* Continue */
for (let i = 0; i < 10; i++) {
  if (test2()) {
    continue;
  }

  f2();
}

/* Browse a list */
const l = [10, 20, 30];

// without index
for (const val of l) {
  f1(val);
}

// with index
l.forEach((val, idx) => {
  f3(idx, val);
});

/* Browse a map */
const m = { k1: 10, k2: 30};




for (const key in m) {
  const val = m[key];

  f4(key, val);
}
```

</td>
      <td>

```go
/* `for` statement */
// With an instruction block
for (i := 0; i < 10; i++) {
  f1(i)
}

// Without instruction block (*)
for (i := 0; i < 10; i++) {
  f1(i)
}

/* `while` statement */
for test1() {
  f2()
}

/* `do/while` statement */
for {
  f2()
  if test1() { break }
}

/* Infinite loop */
for {
  if test1() {
    break
  }

  f2()
}

/* Continue */
for i := 0; i < 10; i++ {
  if test2() {
    continue
  }

  f2()
}

/* Browse a list */
l := []int{10, 20, 30}

// without index
for _, val := range l {
  f1(val)
}

// with index
for idx, val := range l {
  f3(idx, val)
}

/* Browse a map */
m := map[string]int{
  "k1": 10,
  "k2": 30,
}

for key, val := range m {


  f4(key, val)
}
```

</td>
    </tr>
  </tbody>
</table>

**(*)**: Instruction blocks are mandatory in Go even with only one instruction. And that will be true for other statements too.


### try/catch/finally

JS and Go can manage exceptions. Their way to write management of the exceptions is just different but it keep the same paradigm.

<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
try { // TRY HEADER
  // TRY BODY
  if (test1()) {
    // CREATE Exception
    const e = new Error("Error");

    // RAISE Exception
    throw e;
  }
} catch(err) { // CATCH HEADER
  // CATCH BODY
  handler(err);
} finally {
  // FINALLY BODY
  end();
}









```

</td>
      <td>

```go
func() { // TRY HEADER
  defer func() {
    // FINALLY BODY
    end()
  }()
        
  defer func() {
    // CATCH HEADER
    err := recover()
    if err != nil { 
      // CATCH BODY
      handler(err)
    }
  }()

  // TRY BODY
  if test1() {
    // CREATE Exception
    e := fmt.Errorf(Error)

    // RAISE Exception
    panic(e)            
  }
}()
```

</td>
    </tr>
  </tbody>
</table>


## Objects
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
```

</td>
      <td>

```go
```

</td>
    </tr>
  </tbody>
</table>


## Synchronization
<table>
  <thead>
    <tr>
      <th>JS</th>
      <th>Go</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>

```javascript
```

</td>
      <td>

```go
```

</td>
    </tr>
  </tbody>
</table>
