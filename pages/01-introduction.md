---
layout: center
class: text-center
---

# Introduction to Go

---
hideInToc: true
---

## Structs & Composition

Go has no classes. Data is defined with **structs**, and behaviour is attached via **methods**.

**Composition** is achieved by embedding one struct into another — no `extends` keyword needed.

```go
type Animal struct {
    Name string
}

// Composition via embedding
type Dog struct {
    Animal        // promoted fields & methods
    Breed  string
}

d := Dog{
    Animal: Animal{Name: "Rex"},
    Breed:  "Labrador",
}
fmt.Println(d.Name) // "Rex"
```

---
hideInToc: true
---

## Type Conversions & Visibility

**Type conversions** are always explicit:

```go
var f float64 = 3.14
i := int(f) // must be explicit
```

**Visibility** is determined by capitalisation — no `public`/`private` keywords:

```go
type PublicStruct struct { // exported
    PublicField  string    // exported
    privateField int       // unexported
}

func privateHelper() {} // unexported
func PublicAPI() {}     // exported
```

---
hideInToc: true
layout: two-cols
layoutClass: gap-8
---

## Concurrency: Goroutines & Channels

::left::

Goroutines are **lightweight threads** managed by the Go runtime. They are trivially easy to spawn with the `go` keyword.

Channels provide type-safe communication between goroutines — no shared memory, no locks needed for simple cases.

> Goroutines start with a 2 KB stack and grow as needed. You can spawn thousands with minimal overhead.

::right::

```go
// Spawn a goroutine
go processRequest(req)

// Communicate via channels
ch := make(chan string)

go func() {
    ch <- "result"
}()

result := <-ch
fmt.Println(result) // "result"

// Buffered channel
jobs := make(chan int, 100)
```

---
hideInToc: true
layout: two-cols
layoutClass: gap-8
---

## Formatting Verbs

::left::

| Verb | Meaning        | Example                      |
| ---- | -------------- | ---------------------------- |
| `%s` | string         | `"hello"`                    |
| `%d` | integer        | `42`                         |
| `%t` | boolean        | `true`                       |
| `%q` | quoted string  | `"quoted"`                   |
| `%w` | error wrapping | `fmt.Errorf("msg: %w", err)` |
| `%T` | type           | `int`, `string`, etc.        |

::right::

| Verb | Meaning       | Example        |
| ---- | ------------- | -------------- |
| `%s` | string        | `"hello"`      |
| `%q` | quoted string | `"hello"`      |
| `%p` | pointer       | `0xc000010230` |

> More: [fmt package documentation](https://golang.org/pkg/fmt/#hdr-Printing)

---
hideInToc: true
---

## Zero Values

**Zero values** — every type has a meaningful default, heavily relied upon in Go:

```go
var i int             // 0
var s string          // ""
var b bool            // false
var p *int            // nil
var m map[string]int  // nil
var f func()   // nil

type Config struct {
    Port    int    // 0
    Timeout int    // 0
    Debug   bool   // false
}
// All fields usable without explicit initialisation
cfg := Config{}
```

---
hideInToc: true
layout: two-cols
layoutClass: gap-8
---

## New vs Make

::left::

**`new`** allocates memory and returns a pointer to the zero value of the type:

```go
p := new(int)     // *int, points to 0
s1 := new(Person) // *Person, fields zero-valued
s2 := &Person{}   // *Person, same as new(Person)
```

::right::

**`make`** is used for slices, maps, and channels — it initialises the internal data structure:

```go
s := make([]int, 0)       // []int, empty slice
m := make(map[string]int) // map[string]int, empty map
ch := make(chan int)      // chan int, unbuffered channel
```

---
hideInToc: true
---

## Sets in Go

Go has no built-in `set` type. Use a **map with empty struct as values** to simulate sets:

```go
// Set of strings
set := make(map[string]struct{})

// Add elements
set["apple"] = struct{}{}
set["banana"] = struct{}{}

// Check membership
if _, exists := set["apple"]; exists {
    fmt.Println("apple is in the set")
}

// Remove element
delete(set, "apple")

// Iterate
for item := range set {
    fmt.Println(item)
}
```

> The **empty struct** `struct{}{}` uses **zero memory**, making this the idiomatic Go pattern for sets.
