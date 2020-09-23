`eff` is not benchmarked due to the need for a custom compiler to build the library, but suffice to say, it'd beat `in-other-words` and any other effect library on these benchmarks handily.

The `file-sizes` benchmark is not provided due to all effect libraries performing almost exactly the same.

`big-stack` benchmark. OBS only `freer-simple`, `mtl`, `fused-effects`, and `in-other-words` have the `/20` benchmark.

![](https://user-images.githubusercontent.com/25914237/92022125-14809780-ed5b-11ea-952f-743478f66d5b.PNG)

`countdown` benchmark

![](https://user-images.githubusercontent.com/25914237/92022266-498cea00-ed5b-11ea-94a2-02382a4a2a85.PNG)

`reinterpretation` benchmark

![](https://user-images.githubusercontent.com/25914237/92119497-2a906580-edf8-11ea-85c6-15c48c18f4ca.PNG)