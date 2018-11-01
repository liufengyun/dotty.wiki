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

## Internal vs. External Interfaces

- Internal interface: analysis, no param/result checking 
- External interface: typing, param/result checking

_Dynamic calls_ and `init methods` are external interfaces, as well as all _constructor_ params, even for inner classes.

Class parameters can only be overridden with class parameters with a hotter value.

## Descriptive vs. Prescriptive

In overriding, make `cold/warm` descriptive, while `init` prescriptive.

Selection on `this` can benefit from dynamic descriptive annotation, external selection can only benefit from prescriptive and static descriptive annotation.

## Problems

- 😠 Conditional filled: `val x = new C(m => this.y)`
- 😠 Tedious annotations for parent-child interaction
- 😠 Performance problem with deeply nested branches (`Flags.scala`)

## Todos

- ❤️ trans-parent analysis
- ❤️ constant propagation to be branch-sensitive
