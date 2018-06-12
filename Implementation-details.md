* Structs are not allowed to contain pointers

```
struct Foo<'a>{
    b: &'a Bar // <- Not allowed
}
```

* Functions that return a reference are all inlined and removed from the MIR



