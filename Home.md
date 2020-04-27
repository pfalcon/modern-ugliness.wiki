# Intro

There're many "new" programming languages pop up and burn out all the time. Some don't burn out too soon, so you may feel anxiety whether you may miss something by not dropping everything and starting to use them. This very subjective and critical review intended to show what kind of ugliness you may get with these "new" languages.

## Specific cases

### Callsite annotation

Annotating specific callsites (i.e. places where a function is called) may be desirable for fine-grained optimization of the code. Immediate usecases would be for forcing function inlining at a particular callsite, and vice-versa, precluding it. Let's first consider possible syntaxes, then see how actual "modern" languages implement it.

Python-like annotations on C-like language:
```
@inline
func(1, 2, 3)
```
Given that it's not real C syntax, in a specific we can realize it as kind of pragma-comment:
```
// A comment starting with `//@` is an annotation-comment.
//@ inline
func(1, 2, 3)
```

A "problem" with such an imaginary syntax is that it's line-based, so applies to the entire line, and can't be applied to a specific sub-expression:
```
@inline
a = func2(func1(1, 2, 3))
```
This is a "problem" (in quotes), because it can be worked around by splitting a bigger expression into a few, using temporary variables. And that, some would argue, may lead to a clearer code (as long as you care to annotate subparts of it). Still, a stream-based syntax would be useful. And we can easily switch C line-comment to C stream-comment to achieve needed effect:
```
a = func2(/*@inline*/func1(1, 2, 3))
```

There's also (real) syntax for [C++ attributes](https://en.cppreference.com/w/cpp/language/attributes), except there appears to be stipulation that "In most other situations, attributes apply to the directly preceding entity.". If that's strict requirement, that would lead to somewhat less clear positioning:
```
a = func2(func1[[inline]](1, 2, 3))
```

We actually could wrap it (any of the stream syntaxes above) in standard C macros:
```
// better
a = func2(INLINE(func1(1, 2, 3)))
// worse
a = func2(INLINE(func1)(1, 2, 3))
```

With surveying syntax design space, let's see how actual modern languages implement it:

#### Zig

Zig can actually annotate callsites like that! But look with what syntax:

Normal call like:
```
collectNoInline(gc);
```
Becomes (https://ziglang.org/documentation/master/#call):
```
@call(.{ .modifier = .never_inline }, collectNoInline, .{gc});
```

What a glorious ugliness! It's unclear whether Zig provides macros powerful enough to wrap that ugly @call intrinsic into an annotation-like syntax (at least function syntax, similar to C macro solution above), but it's a matter of fact that people don't do that and use the ugly syntax directly: https://github.com/Hejsil/zig-gc/blob/53ddfdec56267be3783adfd8fb8518c7a6f7d5dc/gc.zig#L55 . Ok, Zig proudly [excludes](https://ziglang.org/#Small-simple-language) any ability to fix the ugly syntax: "no preprocessor, and no macros".
