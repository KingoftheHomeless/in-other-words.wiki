- [Effect Reinterpretation][]
  - [`CompositionC`][]
- [Split Interpretation][]
  - [Separating incompatible effects][]
  - [Abstract effect interpretation][]
- [The Various Ways To Interpret Effects][]
- [Primitive Effects][]
  - [Helper primitive effects][]
    - [Bracket][]
  - [User-defined primitive effects][]
- [Effect Newtypes][]
- [Threading Constraints][]
- [Novel Carriers][]
  - [Carrier newtypes][]
  - [With novel monad transformers][]

[Effect Reinterpretation]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#effect-reinterpretation
[`CompositionC`]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#compositionc
[Split Interpretation]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#split-interpretation
[Separating incompatible effects]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#separating-incompatible-effects
[Abstract effect interpretation]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#abstract-effect-interpretation
[The Various Ways To Interpret Effects]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#the-various-ways-to-interpret-effects
[Primitive Effects]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#primitive-effects
[Helper primitive effects]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#helper-primitive-effects
[Bracket]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#bracket
[User-defined primitive effects]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#user-defined-primitive-effects
[Effect Newtypes]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#effect-newtypes
[Threading Constraints]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#threading-constraints
[Novel Carriers]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-inner-workings-of-the-library#novel-carriers
[Carrier newtypes]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-inner-workings-of-the-library#carrier-newtypes
[With novel monad transformers]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-inner-workings-of-the-library#with-novel-monad-transformers

# Effect Reinterpretation

## `CompositionC`

# Split Interpretation

## Separating incompatible effects

## Abstract effect interpretation

# The Various Ways To Interpret Effects

The library offers three main ways to interpret effects. For derived effects, there is `interpret`, `interpretSimple`, and `interpretViaHandler`/`Handler`.
They all serve the same purpose, so why are there three of them?

Ideally, there wouldn't be: `interpret` should be all that's necessary, but the thing complicating it is that `interpret` has a higher-rank type. This is because `interpret` needs to makes use of reflection in order to reify the provided interpreter to the constraint-level so that the carrier for `interpret` may make use of it. But because of this, the carrier is enclosed within a `forall` to make this reflection safe.
The reason this matters is that higher-rank types are hell for type inference, and because of that `interpret` can't be used partially applied. You can't make an interpreter out of `interpret` and then compose it with other interpreters using `.`, `&`, or anything else of that nature. Your only options are parenthesis and `$`. 

`interpretSimple` and `interpretViaHandler` serves as alternatives because of this problem. `interpretSimple` has a very similar signature to `interpret`, but makes use of `ReaderT` to make the handler available to the carrier. This makes it possible to use partially applied, but is significantly less performant, and also incurs a `ReaderThreads` threading constraint. With `interpretViaHandler` you provide the handler via an instance of the type class `Handler`. This is as performant as `interpret`, and doesn't require a higher-ranked type -- however, since the handler is separated from the 
interpreter, you can't use values of the environment inside of the handler, which matters when you want your interpreter to take additional arguments. Making `Handler` instances also typically requires enabling `UndecidableInstances`.

Because of this, `in-other-words` makes use of `interpretViaHandler` for its interpreters as much as possible -- and for every interpreter where `interpretViaHandler` can't be used, it provides both a regular variant that makes use of `interpret` internally, and a variant that makes use of `-Simple` internally.

**For inexperienced users or users where performance is secondary, then `interpretSimple` is typically the better choice.**

The reason why `interpret` gets to be called `interpret` (instead of having `interpretSimple` be called `inteprret` and `interpret` be called, say, `interpretFast`)` is the hope that [quick look impredicativity](https://github.com/ghc-proposals/ghc-proposals/blob/master/proposals/0274-quick-look-impredicativity.rst) will solve the issues with `interpret`, at which point it may become the go-to instead of `interpretSimple`.

# Primitive effects

## Helper primitive effects

### Bracket

## User-defined primitive effects

# Effect Newtypes

# Threading Constraints

# Novel Carriers

## Carrier newtypes

## With novel monad transformers