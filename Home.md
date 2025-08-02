Welcome to the point-free-style wiki!

# Combinators | Point-free-style C++

## 1. Introduction
This library proposes a design for a standard C++ model for combinators; a mechanism for building new callables through application and composition without introducing closures, allowing for tacit/point-free-style programming.

## 1.1 Motivation
C++ is becoming an increasingly composable language, with `std::views` for ranges, `std::execution` for parallel programming, however is severely lacking composable fundamental mechanisms for idiomatically combining and morphing callable/comparable operation logic in an elegant and point-free manner.

While the C++ standard library has some primitives (`std::not_fn`, `std::bind`, `std::bind_front`, and `std::bind_back`) which work for their use case, that use case is severely limited, and the language is desperately needing a generalized, homogeneous, non-ad-hoc solution.

With the adoption of P3312 denoting overloaded functions and function templates to deduce to a overloaded callable objects able to be passed as callable objects, combinators become a must.

### Why use combinators
- Reduces boilerplate
- More elegant, expressive, simple and reusable code
- Avoids clutter of closures
- Robust, complete abstractions (constrained, noexcept qualification carries over)
- Code is more consistent, and conventionalized

### 1.2 Examples
#### Example 1:
Closures are inelegant.
- Problem:
```cpp
std::ranges::find(range, [](auto a) { return is_even(a) || a == 5; });
```
- Solution:
```cpp
std::ranges::find(range, pfs::any | is_even | 5);
```

#### Example 2:
Code is more consistent, and conventionalized.

- Problem v1: (A non-proficient C++ programmer may write)
```cpp
std::ranges::adjacent_find(range,
    [] (auto a, auto b) {
        auto impl = [] (auto c) {
            return
                (is_over_100(c) && is_divisible_by_3(c)) ||
                (c == value || c == other_value);
        };
        return impl(a) || impl(b);
    };
);
```
- Problem v2: (A proficient C++ programmer may simplify to)
```cpp
std::ranges::adjacent_find(range, [] (auto... ab) { return (... || ((is_over_100(ab) && is_divisible_by_3(ab)) || (ab == value || ab == other_value))); };
```
- Solution: (any programmer may write)
```cpp
std::ranges::adjacent_find(range, pfs::all | is_over_100 | is_divisible_by_3 or pfs::any | value | other_value |= pfs::cartesian_any);
```

#### Example 3:
Syntax is more homogeneous, and code is simplified.
- Problem:
```cpp
std::ranges::sort(range, [](auto... ab) { return (... < (is_divisble_by_3(ab) ? 0 : is_even(ab) ? 1 : is_over_100(ab) ? 2 : 3)); });
```
- Solution:
```cpp
std::ranges::sort(pfs::priority | is_divisble_by_3 | is_over_100 | is_divisible_by_3 |= pfs::to_less);
```
By reducing this code down to a chain of expressions with the logic externalized, there is less syntax and logic to dissect.

#### Example 4:
Projections are made more versatile.
- Problem:
```cpp
std::ranges::find_if(
	range,
	[](auto first_char) { return  first_char == ‘a’ || first_char == ‘b’; },
	[](auto usr) { return usr.get_info().name.front(); }
);
```
- Solution:
```cpp
std::ranges::find_if(
	range,
	pfs::any | ‘a’ | ‘b’,
	pfs::compose | &user::get_info | &user_info::name | &std::string::front
);
```

## Design
### Overview
#### Named Requirements
##### 1) Callable
A `callable` is a `CallableObject`, which is invocable via `operator()` with a given set of arguments.

##### 2) Comparable
A `Comparable` is `ComparableObject`, which can be compared to a given value via `operator==`.

The comparison is not required to be `equality preserving`.

##### 3) Combinator
A `combinator` is a forwarding call wrapper `FunctionObject`, which stores a series of elements that are either `callables` or `comparables`.

A `combinator` may store any permutation of such elements, or may optionally limit this to accepting only one of such categories.

##### 4) Adaptor
An adaptor is a `FunctionObject`, of which when invoked with the given arguments, produces a `combinator` with said arguments as its elements.

##### 5) Modifier
A `modifier` is a `FunctionObject`, of which (identically to `std::ranges::views`) when invoked with a combinator and potentially a given set of arguments, produces a new combinator, or when invoked without a combinator and potentially a given set of arguments, produces a `modifier_closure`.

##### 5) Modifier Closure
A `modifier closure` is a `FunctionObject`, of which (identically to `std::ranges:views`) when invoked with a combinator, produces a new combinator.
 

#### Combinators
- Logic
1) pfs::all
2) pfs::any
3) pfs::none
4) pfs::negate
5) pfs::piecewise_all
6) pfs::piecewise_any
7) pfs::piecewise_none
8) pfs::cartesian_all
9) pfs::cartesian_any
10) pfs::cartesian_none
- Composition
11) pfs::compose
12) pfs::compose_on_first //TODO
13) pfs::compose_on_second //TODO
- Other
14) pfs::fork
15) pfs::loop //TODO
16) pfs::overload //TODO
17) pfs::priority //TODO
18) pfs::greedy_priority //TODO
19) pfs::identity
- Comparison
20) pfs::less
21) pfs::greater
22) pfs::equal
23) pfs::not_equal
24) pfs::less_equal
25) pfs::greater_equal
26) pfs::piecewise_less
27) pfs::piecewise_greater
28) pfs::piecewise_equal
29) pfs::piecewise_not_equal
30) pfs::piecewise_less_equal
31) pfs::piecewise_greater_equal
32) pfs::cartesian_less
33) pfs::cartesian_greater
34) pfs::cartesian_equal
35) pfs::cartesian_not_equal
36) pfs::cartesian_less_equal
37) pfs::cartesian_greater_equal

### Modifiers
38) pfs::bind
39) pfs::bind_front
40) pfs::bind_back
41) pfs::reverse //TODO
42) pfs::invert //TODO
43) pfs::project //TODO
44) pfs::project_all //TODO

### Executors
45) pfs::invoke //TODO
46) pfs::invoke_n //TODO

## Description
### 1) pfs::all
Produces a forwarding call wrapper combinator object with the given elements that, when invoked, returns a left fold of `operator&&` over said elements, invoking or comparing each element with the arguments, that is, the result of evaluation of the chain expression:

*Let `n` be the element count, and `e_i` be the ith element in the combinator, and `args` be the invocation arguments passed, and `op` be an invocation or comparison operation*
```
op(e_1, args...) && op(e_n2, args...) && ... && op(e_n, args...)
```
The operations are performed on elements from left-to-right.
If an element is both invocable and comparable with the arguments, that is, if both expressions:

*Let `e` be an element in the combinator, and `args` be the invocation arguments passed*
```
std::invoke(e, args...);
```
and

*Let `n` be the element count, and `e` be an element in the combinator, and `a_i` be the ith invocation argument passed*
```
e == a_1 && e == a_2 && ... && e == a_n
```
are well-formed, the invocation operation is chosen over the comparison operation.

### 2) pfs::any
Identical to `pfs::all`, substituting `operator&&` with `operator||`.

### 3) pfs::none
Identical to `pfs::any`, except the result is negated.

### 4) pfs::negate
Produces a forwarding call wrapper combinator object with the given elements that, when invoked, returns the negated result of invoking or comparing the element with the arguments, by applying `operator!`, that is, the result of evaluation of the chain expression:

*Let `e` be the element in the combinator, and `args` be the invocation arguments passed, and `op` be an invocation or comparison operation*
```
!op(e, args...)
```
### 5) pfs::piecewise_all
Identical to `pfs::all`, except that arguments are applied piecewise, that is, the result of evaluation of the expression:

*Let `n` be the element count, and `e_i` be the ith element in the combinator, and `a_i` be the nth invocation argument passed, and `op` be an invocation or comparison operation*
```
op(e_1, a_1) && op(e_n2, a_2) && ... && op(e_n, a_n)
```
The argument count must match the element count [FIXME: don’t require this, and allow arguments to piecewise into chunks of N, e.g op(e_1, a_1, a...n && ...

### 6) pfs::piecewise_any
Identical to `pfs::piecewise_any`, substituting `operator&&` with `operator||`. 

### 7) pfs::piecewise_none
Identical to `pfs::piecewise_any`, except the result is negated.

### 8) pfs::cartesian_all
Identical to `pfs::all`, except that the argument application and element operations are performed as a cartesian product, that is, the result of evaluation of the expression:

*Let `n` be the element count, and `m` be the argument count, and `e_i` be the ith element in the combinator, and `a_i` be the nth invocation argument passed, and `op` be an invocation or comparison operation*
```
op(e_1, a_1) && op(e_2, a_1) && ... && op(e_n, a_1) &&
op(e_1, a_2) && op(e_2, a_2) && ... && op(e_n, a_2) &&
...
op(e_1, a_n) && op(e_n2, a_n) && ... && op(e_n, a_m) &&
```

### 9) pfs::cartesian_any
Identical to `pfs::cartesian_any`, substituting `operator&&` with `operator||`. 

### 10) pfs::cartesian_none
Identical to `pfs::cartesian_any`, except the result is negated.

### 11) pfs::compose
Produces a forwarding call wrapper combinator object with the given elements that, when invoked, returns the composition of said elements, passing all arguments to the first invocation, that is, the result of evaluation of the chain expression:

*Let `n` be the element count, and `e_i` be the ith element in the combinator, and `args` be the invocation arguments passed, and `op` be `std::invoke`*
```
op(e_n, op(e_n-1, ... op(e_1, args...)))
```
Elements are invoked in the order they are given, passing the result of each as the input to the next.

### 12) pfs::compose_on_first 
Produces a forwarding call wrapper combinator object with the given elements that, when invoked, returns the composition of said elements, passing each ith argument to each ith invocation alongside, that is, the result of evaluation of the chain expression:

*Let `n` be the element count, and `e_i` be the nth element in the combinator, and `a_i` be the nth invocation argument passed*, and `op` be `std::invoke`*
```
op(e_n, a_n, op(e_n-1, , a_n-1 ... op(e_1, a_1)))
```
Elements are invoked in the order they are given, passing the result of each as the input to the next.
The argument count must not be greater than (I.e  less than or equal to) the element count.
If the argument count is less than the element count, no argument will be passed at that ith iteration.

### 13) pfs::compose_on_second
Identical to `pfs::compose_on_first`, except from the arguments being passed as the second argument in each invocation iteration, that is, the result of evaluation of the chain expression:

*Let `n` be the element count, and `e_i` be the nth element in the combinator, and `a_i` be the nth invocation argument passed*, and `op` be `std::invoke`*
```
op(e_n, op(e_n-1, ... op(e_1, a_1), a_n-1), a_n)
```

### 14) pfs::fork
Produces a forwarding call wrapper combinator object with the given elements that, when invoked, returns a tuple containing the result of each element invoked or compared with the arguments, for which the expression:

*Let `e` be an element in the combinator, and `args` be the invocation arguments passed*
```
std::invoke(e, args...);
```
or

*Let `e` be an element in the combinator, and `a_n` be the nth invocation argument passed*
```
e == a_1 && e == a_2 && ... && e == a_n
```
is well-formed.

### 15) pfs::loop
Produces a forwarding call wrapper combinator object with the given elements that, when invoked, returns the ith element invoked with the arguments, increments `i`, or resets `i` to 0 if it reaches the end of the sequence, that is,  the result of evaluation of the expression:

*Let `e` be an element in the combinator, and `args` be the invocation arguments passed, and `i` be the internal counter, and n be the element count*
```
std::invoke(e_i, args...), I == n ? I = 0 : ++i;
```

### 16) pfs::overload
TODO

### 17) pfs::priority
TODO

### 18) pfs::greedy_priority
TODO

### 19) pfs::identity
Produces a forwarding call wrapper that returns the result of invoking or comparing each element with the arguments.
The operations are performed on elements from left-to-right.
If an element is both invocable and comparable with the arguments, that is, if both expressions:

*Let `e` be an element in the combinator, and `args` be the invocation arguments passed*
```
std::invoke(e, args...);
```
and

*Let `e` be an element in the combinator, and `a_n` be the nth invocation argument passed*
```
e == a_1 && e == a_2 && ... && e == a_n
```
are well-formed, the invocation operation is chosen over the comparison operation.

### 20) pfs::less
TODO

### 21) pfs::greater
TODO

### 22) pfs::equal
TODO

### 23) pfs::not_equal
TODO

### 24) pfs::less_equal
TODO

### 25) pfs::greater_equal
TODO

### 26) pfs::bind
TODO

### 27) pfs::bind_front
TODO

### 28) pfs::bind_back
TODO

### 29) pfs::reverse
TODO

### 30) pfs::invert
TODO

### 31) pfs::project
TODO

### 32) pfs::project_all
TODO

### 33) pfs::invoke
TODO

### 34) pfs::invoke_n
TODO

## More
All facilities (combinators, modifiers, and executors):
- Are trivially copyable, that is, if all of their elements are trivially copyable.
- Are noexcept, that is, if all operations on their elements’ are `noexcept`.
- Preserve value categories, that is, all arguments are forwarded, and all elements are forwarded like the enclosing abstraction object.
- Are designed to behave semantically identical to their underlying elements.
- Store their elements by value, however If an element is of type std::reference_wrapper<T>, the stored argument is passed by reference into the invoked function object.
- Have empty base class optimization on their elements.
- Are semiregular, structural, and aggregate, though must only be constructed through their adaptors.
- Are regular, that is, if all of their elements are regular.
- Are tuple-like; implement the tuple protocol, therefore are structured bindable.
___
Combinators do not deprecate existing like-wise features (`std::not_fn`, `std::bind`, `std::bind_front`, and `std::bind_back`), but rather, work complementary with them.
___

A combinator may be created via its adaptor object either via `operator()` or `operator|`
```cpp
pfs::all(e_1, e_2, ... e_n)
```
```cpp
pfs::all | e_1
```
___
A combinator may be appended a new element via `operator|`.
```cpp
pfs::all | e_1 | e_2 | ... e_n
```
___
A combinator may be merged with another via `operator|`
```cpp
auto combinator1 = pfs::all | e_1;
auto combinator2 = pfs::all | e_2;
auto combinator3 = combinator1 | combinator2; // equivalent to pfs::all(e_1, e_2)
```
*Each operand may be of a different combinator template, of which if so, will be merged in to the first template, that is, the type template of the left operand*.
___
Logic combinators may be conjunct or disjunct with others, as well as invocable/comparables, via `operator&&` and `operator||`
```cpp
pfs::all | e_1 | e_2 and pfs::any | e_3 | e_4
```
*the above is equivalent to*:
```cpp
pfs::all((pfs::all(e_1, e_2), pfs::any(e_3, e_4))
```
*however being left-to-right readable without nested function calls*.

*The above is also equivalent to:*
```cpp
__closure_type {
    return
        (__invoke_or_compare(e1, args...) && __invoke_or_compare(e2, args...) && __invoke_or_compare(e3, args...)) &&
        (__invoke_or_compare(e4, args...) || __invoke_or_compare(e5, args...) || __invoke_or_compare(e6, args...));
}
```
___
Modifiers may be applied to a combinator via `operator|=`
```cpp
pfs::all | e_1 | e_2 | pfs::bind(args...);
```
___
Modifiers themselves may be chained before being applied, via `operator|` to produce another modifier.
```cpp
pfs::bind_front(args...) | pfs::bind_back(args...);
```
*example of applying a sequence of modifiers to a combinator:*
```cpp
pfs::any | is_even | 5 |= pfs::repeat<n> | pfs::reverse;
```
___
An adapter may be used as a modifier, applied to a combinator via `operator|=`
```cpp
pfs::all | e_1 | e_2 |= pfs::cartesian_all;
```
in which case, the adapter will be invoked with the combinator.
___
Modifiers and adapters used as modifiers may be seamlessly chained.
```cpp
pfs::all | e_1 | e_2 |= pfs::cartesian_all | pfs::bind_back(args...);
```