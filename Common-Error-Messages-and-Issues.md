- ["Could not deduce `Member`"][]
- ["Overlapping instances for `Member`"][]
- ["Unhandled effect"][]
- ["Couldn't deduce `s ~ s0`"/"Couldn't match type `m1` with ... because `s` would escape its scope"][]
- ["No instance for"/"Occurs check" when using interpreters][]
  - ["No instance for `ThreadsEff`"][]
  - ["No instance for `MonadBaseControl`/`MonadCatch`/etc." or "Occurs Check"][]
- ["Could not deduce `Threads`"][]
- ["Could not match type `e0` with ..., `e0` is untouchable"][]
- ["Could not match type `m` with `n`, `m` and `n` are bound by a quantified context"][]

["Could not deduce `Member`"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#could-not-deduce-memberoverlapping-instances-for-member
["Overlapping instances for `Member`"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#overlapping-instances-for-member
["Unhandled effect"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#unhandled-effect
["Couldn't deduce `s ~ s0`"/"Couldn't match type `m1` with ... because `s` would escape its scope"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#couldnt-deduce-s--s0couldnt-match-type-m1-with--because-s-would-escape-its-scope
["No instance for"/"Occurs check" when using interpreters]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#no-instance-foroccurs-check-when-using-interpreters
["No instance for `ThreadsEff`"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#no-instance-for-threadseff
["No instance for"/"Occurs check" when using interpreters]: https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#compositionc
["No instance for `MonadBaseControl`/`MonadCatch`/etc." or "Occurs Check"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#no-instance-for-monadbasecontrolmonadcatchetc-or-occurs-check
["Could not deduce `Threads`"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#could-not-deduce-threads
["Could not match type `e0` with ..., `e0` is untouchable"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#could-not-match-type-e0-with--e0-is-untouchable
["Could not match type `m` with `n`, `m` and `n` are bound by a quantified context"]: https://github.com/KingoftheHomeless/in-other-words/wiki/Common-Error-Messages-and-Issues#could-not-match-type-m-with-n-m-and-n-are-bound-by-a-quantified-context

# "Could not deduce `Member`"
### Symptoms
```
* Could not deduce (Member SpecificEffect (Derivs m))
    arising from a use of `specificAction'
```
OR
```
* Could not deduce (Member (SpecificEffect SomeType) (Derivs m))
    arising from a use of `specificAction'
  from the context: Eff (SpecificEffect DifferentType) m
              -- or Effs '[..., SpecificEffect DifferentType, ...] m
```

### Cause
This typically happens when you have a missing membership constraint for an effect
you're using, _or_ uses of an effect is ambiguous within the code.


### Examples of faulty code
```haskell
bad1 :: Eff (Ask string) m => m ()
bad1 = ask >>= trace

bad2 :: Eff (State Int) m => m ()
bad2 = put 3
```

### Fix
Add an `Eff` or `Effs` constraint to gain access to the effect you're using. In the case of ambiguous usage,
use type applications to specify the particular type.

In the case of overlapping instances when using polymorphic effects, type applications or uses of `intro1`
are typically enough to disambiguate uses.

### Examples of fixed code:
```haskell
good1 :: Effs '[Ask String, Trace] m => m ()
good1 = ask >>= trace

good2 :: Eff (State Int) m => m ()
good2 = put @Int 3

```

# "Overlapping instances for `Member`"

### Symptoms
```
* Overlapping instances for Member
                              SpecificEffect '[OtherEffect, AnotherEffect,  ...]
    arising from a use of `someFunction'
```
OR
```
* Overlapping instances for Member
                              SpecificEffect (OtherEffect : AnotherEffect : ... : Derivs m)
    arising from a use of `someFunction'
```

### Cause

If this occurs during the final interpretation stack, this is likely because you're using an interpreter that's ambiguous in what effect it's interpreting. To see what effects are currently handled by your interpretation stack, you can use the `debugEffects` placeholder action from `Control.Effect.Debug`. Type variables within the list corresponding to `Derivs m` is a sign that you're using some interpreter ambiguously.

OR, an interpreter or the main program is using an effect ambiguously.

OR, a rarer cause for the "overlapping instances" message is that you have a polymorphic
effect on top of the effect stack, and GHC can't figure out if it should use that or
another effect. This can happen in both application and interpretation code.

### Examples of faulty code
```haskell
bad1 :: ()
bad1 = run $ fmap snd $ runTell $ tell "String"

bad2 :: ((), ())
bad2 = run $ runTell $ tell mempty

bad3 :: forall e1 e2 m a
      . Effs [Throw e1, Union '[Throw e2, Catch e2]] m
     => (e2 -> Maybe e1)
     -> m a -> m a
bad3 from m = unionize @'[Throw e2, Catch e2] $
  lift m `catch` \e -> maybe (throw e) throw (from e)
```

### Fix
In the case of an interpreter that interprets an effect ambiguously, make it more specific what effect you're interpreting.

In the case of an interpreter or the main program using an effect ambiguously, make it more specific what effect it should use.

In the case of overlapping instances when using polymorphic effects, type applications or uses of `intro1`
are typically enough to disambiguate uses.

### Examples of fixed code
```haskell
good1 :: ()
good1 = run $ fmap snd $ runTell @String $ tell "String"

good2 :: ((), ())
good2 = run $ runTell $ tell @() mempty

good3 :: forall e1 e2 m a
       . Effs [Throw e1, Union '[Throw e2, Catch e2]] m
      => (e2 -> Maybe e1)
      -> m a -> m a
good3 from m = unionize @'[Throw e2, Catch e2] $
  lift m `catch` \e -> maybe (throw e) (\e' -> intro1 $ intro1 $ throw e') (from e)
  -- this lifts the @throw e'@ past the [Throw e2, Catch e2] on top of the effect stack
```

# "Unhandled effect"
### Symptoms
```
* Unhandled effect: SpecificEffect
  You need to either add or replace an interpreter in your interpretation stack so that the effect gets handled.
  ...
```
### Cause
Just what the message says. Your application code or your interpreters are making use of some effect for which you don't have an interpreter for.
To see what effects are currently handled by your interpretation stack, you can use the `debugEffects` placeholder action from `Control.Effect.Debug`.

### Examples of faulty code
```haskell
bad :: (String, ())
bad = run $ runTell $ pass (tell "tell" >> return ((++"writer"), ()))
```

### Fix:
Add an interpreter for the missing effect, or replace an existing interpreter with a stronger version that covers the missing effect.

### Examples of fixed code
```haskell
good :: (String, ())
good = run $ runWriter $ pass (tell "tell" >> return ((++"writer"), ()))
```

# "Couldn't deduce `s ~ s0`"/"Couldn't match type `m1` with ... because `s` would escape its scope"

### Symptoms
```
* Could not deduce: s ~ s0
  ...
  `s' is a rigid type variable bound by
    a type expected by the context:
      SomeCarrierTypeC ...
```
OR
```
* Couldn't match type `m0'
                 with `SomeCarrierTypeUsing_s'
    because type variable `s' would escape its scope
  This (rigid, skolem) type variable is bound by
    a type expected by the context:
      SomeCarrierType
```
### Cause
You've used an interpreter with a higher-ranked type such as `re`/`interpret`, `stateToIO`, or `errorToIO`, partially applied.

### Examples of faulty code
```haskell
data Counter :: Effect where
  Probe :: Counter m Int

type CounterC m a = ReinterpretReifiedC Counter '[State Int] (StateC Int m) a

bad1 :: (Carrier m, Threaders '[StateThreads] m p) => CounterC m a -> m a
bad1 =
    evalState 0
  . reinterpret (\case
      Probe -> state' $ \s -> (s + 1, s)
    )

bad2 :: IO ()
bad2 = runM @IO . fmap snd . stateToIO @Int 0 $ put @Int 1
```

### Fix:
Use parenthesis and `$` so that you don't use the interpreter partially applied. Alternatively, use the `-Simple` variant of the offending interpreter, but keep in mind that this emits the threading constraint `Threaders '[ReaderThreads] m p`.

### Examples of fixed code
```haskell
data Counter :: Effect where
  Probe :: Counter m Int

type CounterC m a = ReinterpretReifiedC Counter '[State Int] (StateC Int m) a

good1 :: (Carrier m, Threaders '[StateThreads] m p) => CounterC m a -> m a
good1 m =
    evalState 0
  $ reinterpret (\case
      Probe -> state' $ \s -> (s + 1, s)
    )
  $ m

good2 :: IO ()
good2 = runM @IO $ fmap snd $ stateToIO @Int 0 $ put @Int 1
```
OR
```haskell
data Counter :: Effect where
  Probe :: Counter m Int

type CounterC m a = ReinterpretSimpleC Counter '[State Int] (StateC Int m) a

good1 :: (Carrier m, Threaders '[ReaderThreads, StateThreads] m p) => CounterC m a -> m a
good1 =
    evalState 0
  . reinterpretSimple (\case
      Probe -> state' $ \s -> (s + 1, s)
    )

good2 :: IO ()
good2 = runM @IO . fmap snd . stateToIOSimple @Int 0 $ put @Int 1
```

# "No instance for"/"Occurs check" when using interpreters
## "No instance for `ThreadsEff`"
### Symptoms
```
* No instance for (Control.Effect.Internal.Union.ThreadsEff
                        SomeMonadTransformer SpecificEffect)
    arising from a use of `someInterpreter'
```

### Cause
This happens when you're using an interpreter whose carrier can't thread a primitive effect
currently in use.
The error message points out what interpreter is conflicting with the primitive effect, and the
primitive effect usually suggests what other interpreter is enforcing the primitive effect.

### Examples of faulty code
```haskell
bad1 :: [Either String ()]
bad1 = run $ runLogic $ runError $ pure ()
  --                     ^ 'ErrorC' can't thread 'Split'

bad2 :: IO (Either String ())
bad2 = runM $ concToIO $ runError $ pure ()
  --                     ^ 'ErrorC' can't thread @Unlift IO@


bad3Part :: Eff Conc m => m String
bad3Part = async (return "did some async stuff") >>= wait

bad3MainProgram :: Effs '[Cont, Conc] m => m Int
bad3MainProgram = callCC $ \exit -> do
  str <- bad3Part
  exit (length str)

bad3 :: IO Int
bad3 = runM $ concToIO $ runCont $ bad3MainProgram
                      -- ^ 'ContC' can't thread @Unlift IO@
```

### Fix
There are multiple possible solutions, depending on the situation.

Sometimes, it's sufficient to swap the order of the two interpreters, so that the conflicting primitive effect
is gone by the time the conflicting interpreter is used. Note however that due to
[Local and Global State Semantics](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#local-and-global-state-semantics) this may change the behaviour of your program.

Otherwise, it's often possible to swap the conflicting interpreter with another that doesn't conflict with the
used primitive effect.

If neither of these solutions can be used, then it's possible the two effects of each respective interpreter
are fundamentally incompatible. In that case, you may be able to separate their uses in such a way that the
program as a whole can still be supported, using [Split Interpretation](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#split-interpretation).

### Examples of fixed code
```haskell
good1 :: Either String [()]
good1 = run $ runError $ runLogic $ pure ()

good2 :: IO (Either String ())
good2 = runM $ concToIO $ errorToIO $ pure ()


data Good3Part :: Effect where
  Good3Part :: Good3Part m String

good3Part :: Eff Good3Part m => m String
good3Part = send Good3Part

good3PartImplementation :: Eff Conc m => m String
good3PartImplementation = async (return "did some async stuff") >>= wait

good3MainProgram :: Effs '[Cont, Good3Part] m => m Int
good3MainProgram = callCC $ \exit -> do
  str <- good3Part
  exit (length str)

good3 :: IO Int
good3 =
    runM
  $ interpretSimple @Good3Part (\case
      Good3Part -> liftBase $ concToIO $ good3PartImplementation
    )
  $ runCont
  $ good3MainProgram
```

## "No instance for `MonadBaseControl`/`MonadCatch`/etc." or "Occurs Check"
### Symptoms
```haskell
* No instance for (SpecificTypeClass
                     (ConflictingCarrier RestOfTheCarrierStack))
    arising from a use of `somethingToFinal' -- (or `somethingToIO')
```
OR
```
* Occurs check: cannot construct the infinite type:
  x ~ SomethingWrapping x
  arising from a use of `somethingToIO`
```

### Cause
This happens when you're using an interpreter that places a constraint on the remaining carrier stack,
but you're using interpreters after that interpreter whose carriers can't satisfy that constraint.
The error message typically tells you the interpreter that places the constraint,
and what carrier can't satisfy the constraint.

The second symptom happens specifically when you're using an interpreter with a `MonadBaseControlPure`
constraint, and GHC can't prove `x ~ StM m x`.

### Examples of faulty code
```haskell
bad1 :: IO [(String, ())]
bad1 = runM @IO $ runLogic $ writerToIO @String $ pure ()
               -- ^ 'LogicC' isn't @MonadMask@

bad2 :: IO (Either String ())
bad2 = runM $ runError $ concToIO $ pure ()
          -- ^ 'ErrorC' isn't @MonadBaseControlPure IO@

bad3Part :: Eff Conc m => m String
bad3Part = async (return "did some async stuff") >>= wait

bad3MainProgram :: Effs '[Cont, Conc] m => m Int
bad3MainProgram = do
  str <- bad3Part
  return (length str)

bad3 :: IO Int
bad3 = runM $ runCont $ concToIO $ bad3MainProgram
           -- ^ 'ContC' isn't @MonadBaseControlPure IO@
```

### Fix
Just like with `No instance for ThreadsEff`, the potential solutions are:
* Switching the order of the interpreters so that the conflicting interpreter doesn't have the constraint
  placed upon it.
* Switching the conflicting interpreter to one whose carrier can satisfy that constraint
* If the effects interpreted are wholly incompatible, apply [Split Interpretation](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#split-interpretation) to separate their uses.

### Examples of fixed code
```haskell
good1 :: IO (String, [()])
good1 = runM @IO $ writerToIO @String $ runLogic $ pure ()

good2 :: IO (Either String ())
good2 = runM $ errorToIO $ concToIO $ pure ()

-- good3 is the same as in "No Instance For 'ThreadsEff'"
```

# "Could not deduce `Threads`"
### Symptoms
```
* Could not deduce (Control.Effect.Internal.Union.Threads
                      SomeMonadTransformer
                      (Control.Effect.Internal.Prims m))
    arising from a use of `someInterpreter'
```

### Cause
This happens when you're using an interpreter inside of polymorphic code (application code or an interpreter)
that emits a threading constraint without providing that threading constraint as a given.

This is particularly common when using `interpretSimple`, which emits a `ReaderThreads` threading constraint.

### Examples of faulty code
```haskell
data Counter :: Effect where
  Probe :: Counter m Int

type CounterC = CompositionC
 '[ ReinterpretSimpleC Counter '[State Int]
  , StateC Int
  ]

bad1 :: Carrier m => CounterC m a -> m a
bad1 =
    evalState 0
  . reinterpretSimple (\case
      Probe -> state' $ \s -> (s + 1, s)
    )
  . runComposition

bad2 :: Eff Trace m => m ()
bad2 = evalState @Int 0 (trace "trace")
```

### Fix
Provide the missing threading constraint(s) emitted by the interpreters used.

### Examples of fixed code
```haskell
data Counter :: Effect where
  Probe :: Counter m Int

type CounterC = CompositionC
 '[ ReinterpretSimpleC Counter '[State Int]
  , StateC Int
  ]

bad1 :: (Carrier m, Threaders '[StateThreads, ReaderThreads] m p)
     => CounterC m a -> m a
bad1 =
    evalState 0
  . reinterpretSimple (\case
      Probe -> state' $ \s -> (s + 1, s)
    )
  . runComposition

bad2 :: (Eff Trace m, Threaders '[StateThreads] m p)
     => m ()
bad2 = evalState @Int 0 (trace "trace")
```

# "Could not match type `e0` with ..., `e0` is untouchable"
### Symptoms
```
* Couldn't match type `e0' with `SpecificEffect'
    `e0' is untouchable
      inside the constraints: (Carrier z,
                               Control.Effect.Internal.Prims z
                               ~ Control.Effect.Internal.Prims (CarrierStack),
                               Derivs z ~ Derivs (CarrierStack), MonadBase (CarrierStack) z)
    arising from a use of 'someInterpretVariant'
```

### Cause
You're using `interpret` or one of its friends, and you didn't specify what effect you're interpreting
through a type signature or a type application.

Note that with `reinterpret` and friends, the _second_ type application specifies the effect interpreted,
and not the first.

This happens due to a GHC bug: GHC can't infer what the effect is from the handler alone.

### Examples of faulty code
```haskell
bad :: IO ()
bad = runM @IO $ interpretSimple (\(Tell str) -> embed $ putStrLn str) $ tell "string"
```

### Fix
Add a type synonym or type application to specify what effect you're interpreting.

### Examples of fixed code
```haskell
good :: IO ()
good = runM @IO $ interpretSimple @(Tell String) (\(Tell str) -> embed $ putStrLn str) $ tell "string"
```

# "Could not match type `m` with `n`, `m` and `n` are bound by a quantified context"
### Symptoms
```
* Couldn't match type `m' with `n'
    arising from a use of `someInterpretVariant'
  `m' is a rigid type variable bound by
    a quantified context
  `n' is a rigid type variable bound by
    a quantified context
```

### Cause
You've defined an effect which isn't `RepresentationalEff`, i.e. it's not representational in the monad parameter.

You can confirm this by checking `:i YourEffect` in GHCi.
If a `type role` message shows up where the next-to-last parameter is listed as nominal, then your
effect isn't `RepresentationalEff`.

### Examples of faulty code
```haskell
data Layer :: Effect where
  Layer :: m Int -> Layer m (m Int)

bad :: ()
bad = run $ interpretSimple @Layer (\(Layer m) -> return m) $ pure ()
```

### Fix
[Consult the _Making Effects `RepresentationalEff`_ section on the _Advanced topics_ wiki page.](https://github.com/KingoftheHomeless/in-other-words/wiki/Advanced-topics#making-effects-representationaleff)

### Examples of fixed code
```haskell
data Layer :: Effect where
  Layer :: (m Int -> res) -> m Int -> Layer m res

good :: ()
good = run $ interpretSimple @Layer (\(Layer ex m) -> ex <$> return m) $ pure ()
```