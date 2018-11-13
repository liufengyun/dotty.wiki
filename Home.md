## Safe Init

Lexical scope as analysis boundary

- ✅ inter-class checking
- ✅ intra-class analysis
- ✅ inner-outer analysis
- ✅ parent-child checking ~~> analysis?

## V3 Todos

- [x] change `filled/partial` on methods to `init`
- [x] support `super`
- [ ] context abstraction
- [x] annotation inference for fields (😠sensitive to compilation ordering)
- [x] annotation inference for inner class
- [x] support conditional `full`
- [x] enforce that parameters & return of dynamic calls must be `full`
    - [x] no need to go through dynamic calls, they are boundary methods
- [x] class parameters can only be overridden with class parameters with a hotter value.
- [x] unchecked by-name to support lazylist
- [ ] 2nd constructor
- [x] don't warn for Java: GUI programming has a lot of such code. `getClass` is OK, `equals` and `toString` may be problematic in rare cases.
- [ ] check variance of annotations in overriding
- [ ] check all methods that have annotations on param types

## Internal vs. External Interfaces

- Internal interface: analysis, no param/result checking 
- External interface: typing, param/result checking

_Dynamic calls_ and `init methods` are external interfaces, as well as all _constructor_ params, even for inner classes.

Class parameters can only be overridden with class parameters with a hotter value.

## Descriptive vs. Prescriptive

In overriding, make `cold/warm` descriptive, while `init` prescriptive.

Selection on `this` can benefit from dynamic descriptive annotation, external selection can only benefit from prescriptive and static descriptive annotation.

## Field Overriding

This breaks the access rules of warm objects -- as the temperature of an overriding field may be lower.

Two options:

1. treat field accessors as method calls
2. implementing/overriding fields must be monotone

The problem with the first one is that it is too conservative, it will make most fields inaccessible unless an explicit `@init` is used.

The problem with the second is the annoyance with abstract fields -- the designer of the field may have no idea how the fields will be used. However, it seems possible to treat the temperature of abstract fields as unknown. Overriding concrete fields are rare and a bad practice in Scala, can be warned always if the temperature changes.

Not an issue if we only allow leak object as `hot` or `cold`. Inside class scope, the object carries the detailed type of the object and propagate it over.

## Why goes into inner class

```Scala
class Outer  {
  class Inner {
    def f(): Int = Outer.this.foo
  }

  def foo: Int = ???

  val inner = new Inner // needs to follow `init` to check whether it's safe to call constructor
}
```

## Problems

- 😠 Conditional filled: `val x = new C(m => this.y)`
- 😠 Tedious annotations for parent-child interaction
- 😠 Performance problem with deeply nested branches (`Flags.scala`)

## Todos

- ❤️ trans-parent analysis
- ❤️ constant propagation to be branch-sensitive
