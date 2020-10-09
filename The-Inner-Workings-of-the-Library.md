- [Background][]
  - [First-order and higher-order effects][]
  - [`weave` and its problems][]
- [Reformulation into Primitives][]
  - [Description][]
  - [Implementation][]
    - [The Implementation of `Union`][]
  - [Issues][]
- [Carrier Class vs. Free Monad][]
- [What about `eff`?][]

[Background]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#background
[First-order and higher-order effects]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#first-order-and-higher-order-effects
[`weave` and its problems]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#weave-and-its-problems
[Reformulation into Primitives]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#reformulation-into-primitives
[Description]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#description
[Implementation]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#implementation
[The Implementation of `Union`]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#the-implementation-of-union
[Issues]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#issues
[Carrier Class vs. Free Monad]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#carrier-class-vs-free-monad
[What about `eff`?]: https://github.com/KingoftheHomeless/in-other-words/wiki/The-Inner-Workings-of-the-Library#what-about-eff

# Background

## First-order and higher-order effects

Effect systems typically differentiate between first-order/algebraic effects and higher-order effects:

* Higher-order effects have one or more higher-order actions: actions that take
computations of the monad as arguments. For example, `Error` has
[`catch`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Error-Class.html#catchError),
and `Reader` has [`local`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Reader-Class.html#v:local),
and `Writer` has [`listen`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Writer-Class.html#v:listen).
* First-order effects do not have such actions. For example, `State` only has
[`get`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-State-Class.html#v:get)
and [`put`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-State-Class.html#v:get)
(and what can be derived from these).
* (One of the various definitions of) algebraic effects are higher-order effects
whose higher-order actions are algebraic, which essentially means that they can be implemented using
first-order actions. For example,
[`<|>`](https://hackage.haskell.org/package/base-4.14.0.0/docs/Control-Applicative.html#v:-60--124--62-)
when used for nondeterministic choice is algebraic, and 
[`callCC`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Cont-Class.html#v:callCC)
is algebraic
(see [Monad Transformers and Modular Algebraic Effects -- what binds them together](https://www.fceia.unr.edu.ar/~mauro/pubs/haskell2019.pdf)).

Any effect system needs to figure out how actions of effects may be lifted between
the various monad transformers that are used to interpret
effects, called _effect carriers_.<sup name="a1">[1](#f1)</sup> In this regard, first-order and algebraic effects are incredibly simple, since
they all boil down to first-order actions, and there is a silver bullet that
allows for any monad transformer to lift any first-order action easily:
[`lift`](https://hackage.haskell.org/package/transformers-0.5.6.2/docs/Control-Monad-Trans-Class.html#v:lift).
In this manner, first-order and algebraic effects are really the same kind of effects.

(Non-algebraic) higher-order effects are different. `lift` isn't enough to lift
[`catch`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Error-Class.html#catchError),
[`local`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Reader-Class.html#v:local), or
[`listen`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Writer-Class.html#v:listen). 
You need something more. Some effect systems, like
[`freer-simple`](https://github.com/lexi-lambda/freer-simple),
don't even bother with higher-order effects, since supporting them comes at an inevitable complexity cost.

## `weave` and its problems

In 2014, Nicholas Wu et. al. authored
[Effect Handlers in Scope](https://www.cs.ox.ac.uk/people/nicolas.wu/papers/Scope.pdf),
which details an abstraction that may be used to implement higher-order effects.
This abstraction, which I call the `weave` abstraction for lack of a better name,
demands that every effect supports an operation called `weave`.
Roughly, `weave` allows for _threading statefulness_ through every action of
an effect that implements it, as long as that state can be represented through a functor.

Most monad transformers have the ability to generically lift actions
of any effect that supports `weave`; and thus, `local`, `listen`, `catch` are
all made possible! Each of these have a corresponding implementation of `weave`
and so they may be lifted generically. Because of the power `weave` provides,
both [`polysemy`](https://github.com/polysemy-research/polysemy)
and [`fused-effects`](https://github.com/fused-effects/fused-effects) are built
around it.

But `weave` is not a silver bullet. It has three serious issues which severely
impacts the libraries that make use of it:

### Not all monad transformers can make sensible use of `weave`

Some effect carriers rely on monad transformers whose statefulness can't be
represented by a functor, and thus can't be used within the effect system.
Notably, some effects that are possible under a strictly first-order
effect system become problematic in effect systems built around `weave`!

Nondeterminism, coroutines, and continuations all have monad transformers that
can't use `weave` in a sensible fashion. Because of that, there isn't any
good way to interpret such effects. Both `polysemy` and `fused-effects` have
a `NonDet` effect, and [both libraries have the same semantic issue
in the interpreter for `NonDet` stemming from a misuse of `weave`.](https://github.com/polysemy-research/polysemy/issues/246)
There is no way to fix this issue without abandoning `weave` entirely.

### Not all effects can implement `weave`

You can't implement `weave` for [`pass`](https://hackage.haskell.org/package/mtl-2.2.2/docs/Control-Monad-Writer-Class.html#v:pass),
or for `async`-`await` style concurrency, or for
[`generalBracket`](https://hackage.haskell.org/package/exceptions-0.10.4/docs/Control-Monad-Catch.html#v:generalBracket).
`polysemy` extends upon `weave` with additional features that makes it possible to
partially support these effects. Both `pass` and `generalBracket` are unproblematic,
(although `polysemy` doesn't currently implement `generalBracket`), but `async`-`await` isn't.
`fused-effects` don't make these extensions, and thus (currently) can't
support these effects at all.

### `weave` requires clunky, intimidating boilerplate from the user

Consider `fused-effects`'s [`runInterpret`](https://hackage.haskell.org/package/fused-effects-1.1.0.0/docs/Control-Carrier-Interpret.html#v:runInterpret) and `polysemy`'s [`interpretH`](https://hackage.haskell.org/package/polysemy-1.3.0.0/docs/Polysemy.html#v:interpretH)
and corresponding [`Tactical`](https://hackage.haskell.org/package/polysemy-1.3.0.0/docs/Polysemy.html#t:Tactical)
environment; both of these involve non-trivial boilerplate which -- even when you get used to it -- can feel clunky to
manage.
The reason this boilerplate is necessary is because it essentially amounts to an
implementation of `weave` for the interpreted effect -- as is required by the `weave` abstraction.

First-order effects can implement `weave` trivially, so the practical implications
of this issue is that it makes higher-order effects more intimidating and clunky
to define for the user than they need to be.

# Reformulation into Primitives
## Description
`in-other-words` was developed in order to showcase a new approach to support
higher-order effects with none of the problems of `weave`.

`in-other-words` doesn't make use of a singular mechanism similar to `weave` which
would be able to generically lift handlers of higher-order effects: you can't have such
a mechanism and still be able to express every effect. 
Instead, `in-other-words` uses an approach more in line to that of `mtl`:
higher-order effects need to be lifted on a transformer-by-transformer basis.

The issue with this approach is the infamous _O(n<sup>2</sup>)_ instances problem: _O(n<sup>2</sup>)_ instances are necessary over _n_ effects in order for every
effect carrier to lift handlers of every effect. `in-other-words` solves this by
splitting effects into _derived_ and _primitive_ effects.

Primitive effects are higher-order effects interpreted such that
their handlers both aren't expressed in terms of other effects,
and can't be lifted generically using `lift`. Such handlers
need to be lifted on a transformer-by-transformer basis.

Derived effects, however, are effects --- first- or higher-order --
that are interpreted such that the handler is described wholly in terms
of first-order operations, and/or _actions of other effects_.
Such handlers _can_ be lifted generically, since they only use operations
that can be lifted using `lift`, and/or actions of effects that have
already had any specialized lifting necessary defined for them.

With `in-other-words`, _O(n<sup>2</sup>)_ instances are required only over
the number of _primitive effects_, and not all effects total like with `mtl`.
The intention is that the need for users to interpret their own effects
as primitives is so rare that this becomes a non-issue: `in-other-words`
offers a slew of effects with any specialized lifting
already done for them, which users may then make use of to gain whatever
power they need to interpret their own effects.
In particular, some of these effects are specifically designed
to cover the extra flexibility that interpreting an effect as a
primitive would give you.

Since every effect is eventually reformulated in terms of primitive effects
(or first-order operations), this approach is called
_Reformulation into Primitives_. It solves all the problems that `weave` has:
* Any effect carrier may be used as long as its corresponding monad transformer
is able to lift handlers of every primitive effect _currently in use by the
program_ (and not every primitive effect in existence).
* There are almost no limits to what effects may be expressed; as noted in the
readme, the only requirement is that every effect must be _representational_
in the monad parameter.
* Derived effects -- whether they are first- or higher-order -- are as easy to interpret
as for any first-order effect system.

`in-other-words` is also named after this approach, since it's built
around describing effects in terms of other effects.

This description of Reformulation into Primitives is very specific to monad transformers, but the idea is generalizable: if you have an effect system suffering of some equivalent of the _O(n<sup>2</sup>)_ instances problem, one approach to solving that problem would be to orient your effect system around interpreting effects in terms of other effects, such that you can reduce _n_ to a set of primitive effects which aren't interpreted in terms of other effects.

## Implementation
The `class Monad m => Carrier m` is the underlying mechanism with which effects
are interpreted.
It has two associated types: the list of derived effects `Derivs m`, and the
list of primitive effects `Prims m`.

The two minimal methods of `Carrier` are as follows:

* ```haskell
  algPrims :: Union (Prims m) m a -> m a
  ```
  This is a handler over the union of `m`:s primitive effects.
  You can make a `Union` through the function
  `inj :: Member e r => e m a -> Union r m a`,
  so what this means is that if an effect `e` is a member of `Prims m`,
  then you're able to handle it by convertng `e m a` to `Union (Prims m) m a`,
  and then pass it into `algPrims`.
  Note that if any monad transformer `t` want to lift the carrier `m`, then it also needs to
  implement `Union (Prims m) (t m) a -> t m a`, given only `m`'s `algPrims`. This is
  why specialized lifting is needed for primitive effects.

  The type of effect handlers over a union like `algPrims` have an associated type synonym called `Algebra`:
  ```haskell
  type Algebra r m = forall x. Union r m x -> m x

  algPrims :: Algebra (Prims m) m
  ```

* ```haskell
  reformulate :: Monad z
            => (forall x. m x -> z x)
            -> (forall x. Union (Prims m) z x -> z x)
            -> Union (Derivs m) z a -> z a
  ```
  `reformulate` describes how the derived effects are formulated in terms of the
primitive effects: given *any* monad `z` such that `z` lifts `m` (which is what
`forall x. m x -> z x` corresponds to), and a `z`-based handler over the primitive
effects of `z`, then `reformulate` gives a `z`-based handler over the derived effects.

  The type of `reformulate` has an associated type synonym called `Reformulation`:
  ```haskell
  type Reformulation r p m =
       forall z
     . Monad z
    => (forall x. z x -> m x)
    -> Algebra p z
    -> Algebra r z

  reformulate :: Reformulation (Derivs m) (Prims m) m
  ```

  `reformulate` can be used to give a `m`-based handler for the derived effects of `m`:
  ```haskell
  reformulate id algPrims :: Algebra (Derivs m) m
  ```
  but it generalizes to any monad transformer that lifts `m` as well as `algPrims`:
  ```haskell
  reformulate lift (liftAlgPrims (algPrims @m))
    :: MonadTrans t => Algebra (Derivs m) (t m)
  ```

Of course, `liftAlgPrims` doesn't exist for any arbitrary `MonadTrans t`
and `Prims m`. As mentioned, handlers of primitive effects need to lifted on a
transformer-by-transformer basis. The ability of a monad transformer to lift handlers of
an effect is called *threading* that effect, and has the corresponding
class `ThreadsEff`:
```haskell
class ThreadsEff t e where
  threadEff :: Monad m
            => (forall x. e m x -> m x)
            -> e (t m) a -> t m a
```
Now, in order to thread every effect of a `Prims m`, `ThreadsEff t e` instances needs to exist for every effect `e` of `Prims m`.

The ability for a `t` to thread every effect of a `p` is represented through the `Threads` type class:
```haskell
class Threads t (p :: [Effect]) where
  thread :: (Threads t p, Monad m)
         => (forall x. Union p m x -> m x)
         -> Union p (t m) a -> t m a
```
and this class has predefined instances that work by stitching together instances of `ThreadsEff`:
```haskell
instance Threads t '[]

instance (ThreadsEff t e, Threads t p) => Threads t (e ': p)
```
`thread` can be viewed as:
```haskell
thread :: (Threads t p, Monad m) => Algebra p m -> Algebra p (t m)
```
So a monad transformer `t` may lift `algPrims` of a `Carrier m` if `Threads t (Prims m)` is satisfied -- that is, if a `ThreadsEff t e` instance exists for each `e` `Prims m`.

In addition, any newtype of `t` -- say, `u` -- is also able to lift `algPrims` of a `Carrier m` if
`Threads t (Prims m)` is satisfied, simply through coercing the `Algebra`:
```haskell
coerce (thread @t (algPrims @m)) :: Algebra (Prims m) (u m)
```
So you only need one `ThreadsEff` instance per unique primitive effect and
representationally unique monad transformer.

This forms the basis of *threading constraints*, which are emitted by various
interpreters within the library. These are constraints that the underlying monad transformer
that the interpreter makes use of is able to thread all the primitive effects currently
in use.

### The implementation of `Union`:
I skipped a brief detail in the previous section; namely, how `Union` is implemented:
```haskell
data Union r m a where
  Union :: Coercible z m => ElemOf e r -> e z a -> Union r m a
```
where `ElemOf` is a proof of where `e` is located in the list `r`.

Note that since we don't have `m` enclosed in the inner `e`, `Union r m a` is always representational in `m`.
This makes `Algebra r m` representational in `m`, which is very important for various reasons, including:
* Making it so `Threads t (Prims m)` is enough for any newtype of `t` to lift `algPrims @m`,
  like mentioned in the previous section. Otherwise, all the required `ThreadsEff` would be
  impossible to manage.
* Making `Carrier` newtype-derivable

But because of this, in order to actually handle a `Union`, we need some way to convert the inner
`e z a` back to `e m a` when it's time to interpret `e`.
This is where the `Coercible z m` constraint in the constructor comes in:
as long as `e` is representational in the monad parameter,
it's possible to convert `e z a` to `e m a` via `coerce`.

This is where the library's only universal constraint on effects comes from:
```haskell
class (forall m n x. Coercible m n => Coercible (e m x) (e n x))
   => RepresentationalEff e
```
Fortunately, this incurs almost no usability cost:
* Users don't have to make any instances for it! The quantified constraint is automatically figured out by the compiler.
* Most effects satisfies it...
* ... [and when one doesn't, it can typically be rewritten so that it does.](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-Topics#making-effects-representationaleff)

## Issues
Although it solves all the problems with `weave`, reformulation into primitives
does have new issues of its own.

The first is complexity. Unlike first-order effect systems or `weave`-based
effect systems, _not all interpreters are guaranteed to work together_.
If a primitive effect is used somewhere which some underlying monad transformer of a carrier
isn't able to thread, then it will generate an (unhelpful!) compile-time error.
There are often various ways to work around such issues when they occur, such as
changing the order of interpreters, switching what interpreters are used for
their respective effects such that they may be used together, or
separating the uses of the incompatible effects using
[split interpretation](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-Topics#split-interpretation)
-- but it can be difficult to figure which of these potential solutions can be used, how they may be used, and whether or not it incurs some unwanted side-effect (for example, switching the order of interpreters could change the behaviour of your program).

The complexity and error messages issue is partially addressed by extensive documentation together with this
wiki, but it can't be properly addressed without a much more powerful API for
custom error messages.

The second issue is using interpreters inside of application code.
Certain interpreters are problematic in that context:
for example, if you want to have statefulness only inside of a local region
in application code, then you may want to use `runState` or `stateToIO` to
that end.
However, `runState` emits a threading constraint, which needs to be propagated
throughout the application, and may eventually turn out to not be satisfiable
because of a particular primitive effect being in use.
`stateToIO` requires `Embed IO`, which is typically an effect you do not want
to expose in application code, as `Embed IO` gives power that may be abused,
and makes the program impossible to test in a pure manner.

In general, the problem is that interpreters are decided on-site in application
code: there is no system for abstract effect handlers which application code
may make use of and whose implementation can be decided later down the line.

Although this issue does present a problem, it has a very nice workaround
in the form of [_split interpretation_](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-Topics#split-interpretation) which helps significantly.
However, the issue still merits further investigation to see if there's something more that can be done about it; split interpretation isn't perfect.
A system for abstract effect handlers was actually developed together
with the rest of the library, but was ultimately not included due to its
complexity and all-around ugliness.

At the moment, the hope is that problematic interpreters are very rarely needed
within application code -- and when they are, the hope is that split interpretation
can be used as a workaround -- and if not, the hope is that you're able to use the pure
interpreters that emit threading constraints without those threading constraints
rejecting some primitive effect later down the road.

# Carrier Class vs. Free Monad
Like `fused-effects`, and unlike `polysemy` and `freer-simple`, `in-other-words`'
central mechanism is a class of effect carriers rather than a free monad.
Unlike `fused-effects`, that choice was not motivated by performance concerns --
rather, it's because the ability to place additional constraints on the carrier
is very valuable for certain interpreters.

For example, `Control.Effect.BaseControl`'s `baseControlToFinal` makes use of a
`MonadBaseControl` constraint in order to interpret the `BaseControl` effect.
That wouldn't be possible if we were working strictly with a free monad.
Instead, `BaseControl` would have to be interpreted at the very end together
with `runM`; but since `BaseControl` is a primitive effect, its interpretation
would have to be separate from `runM` so it doesn't cause issues when it's not
needed, so you'd have `runM` and `runMBaseControl`. You'd need to do the same
thing with every primitive effect that could somehow rely on the final monad,c
so you'd also have `runMUnlift`, `runMRegional`, `runMFix` etc. together with
combinations thereof! It'd be a horrible mess. Having access to the underlying
monad so we may place constraints on it fixes all that. In addition, [split interpretation](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#split-interpretation) wouldn't be nearly as powerful without access to the
carrier monad.

Ultimately, this is the really the only reason why a free monad wasn't used; but it's a very, very good reason.
There are other problems with trying to use a free monad, but these are all solvable (although sometimes not cleanly).
Although a `Carrier` class isn't as easy to play around with compared
to a concrete free monad-like construction, using such a construction would take away too much power.

# What about `eff`?
So far, I've only mentioned how `in-other-words` compares to `freer-simple`,
`polysemy`, and `fused-effects`. What about [`eff`](https://github.com/hasura/eff)?

It's complicated. `eff` is currently in a state of flux: it has
[two major issues](https://github.com/hasura/eff/issues/12), one of them being
[type unsafety that's non-trivial to fix](https://github.com/hasura/eff/issues/13).
These are very difficult problems, and although I don't doubt they can be solved, any solutions would likely
require a large revamp of `eff`'s interface.
In general, `eff` is very much under development; the `eff` of today will not be the `eff` of tomorrow.
This makes it very difficult to actually compare the libraries.

But never mind that; let's instead consider what `eff` sets out to achieve.
`eff`'s mission statement is to have a simple, safe, predictable yet satisfyingly
expressive interface while being very fast. This is in contrast to `in-other-words`,
which prioritizes expressibility.

This doesn't mean `eff` would be better than `in-other-words`, or worse. Although they are both
effect systems -- their interfaces and overarching purpose are very similar -- they serve
somewhat different needs on a deeper level.
`in-other-words`'s worst issue is its complexity, and `eff` completely beats it in
this regard.
However, if `eff` keeps itself exclusively to its delimited continuations, then it could
never represent the extent of effects that `in-other-words` can; like `async`/`await`.
It would also take a lot for `eff` to have user-defined higher-order effects be as easy and
flexible to interpret as with `in-other-words`. `in-other-words` uses tricks specific to
it to make higher-order interpretation as easy as it is. This doesn't make it impossible for `eff`
to achieve the same thing; but it would require figuring out tricks of its own.

`eff` -- when perfected -- would be the go-to for most effect system purposes,
due to its simplicity and speed. `in-other-words`, on the other hand, would be a
tool for developers that need to use or represent effects that `eff` can't.

But again; these comparisons are premature. `eff` must be finished first, and it still has a ways to go.

***
<b name="f1">[1](#a1)</b> This is a overgeneralization; effect systems don't have to make use of monad transformers.
However, any effect system will face problems heavily related to this; in a sense, the problem of lifting effect handlers
-- for some definition of "lifting" -- _is_ fundamental to effect systems.