numo-narray-alt is a fork of [Numo::NArray's master branch](https://github.com/ruby-numo/numo-narray/tree/95c05257349b954c027c2284834408736244662a). Below are the major changes since the fork:

* :bug: fix: make loop condition explicit to prevent incorrect optimization: [c12364b](https://github.com/yoshoku/numo-narray-alt/commit/c12364b24fab20bab1b0353cf17b7f32e5fb9a74)
  * This commit is a bug fix for [the issue of `sort_index` method](https://github.com/ruby-numo/numo-narray/issues/243) caused by excessive optimization from the `-fpredictive-commoning` option.
* :bug: fix: prevent negative array index when na->base.ndim is zero: [5820a54](https://github.com/yoshoku/numo-narray-alt/commit/5820a54c8cd6dfcd3bfc1c86051ec85138db27f9)
* :bug: fix: define length instance variable in Range: [036fcb5](https://github.com/yoshoku/numo-narray-alt/commit/036fcb5b6d69aa2030a068abcdec9604777ea816)
  * These commits fixed segmentation fault that occurred under certain conditions.
* :bug: fix: fix `log2` and `log10` methods in `Numo::SComplex::Math` and `Numo::DComplex::Math` to calculate correctly: [289b747](https://github.com/yoshoku/numo-narray-alt/commit/289b747f16adb9209835172db8024970326ad52c)
* :bug: fix: convert max to double in rand method of Numo::RObject: [ea94492](https://github.com/yoshoku/numo-narray-alt/compare/9e9e4ea...ea94492)
  * This commit fixed maximum value specification not working in rand method of Numo::RObject.
* :bug: fix: use correct array index for mod result in divmod macro for Numo::RObject: [687b3bf](https://github.com/yoshoku/numo-narray-alt/commit/687b3bf5588c46212b71d75d8a17487b4de7122e)
  * This commit fixed the Numo::RObject#divmod method not returning the modula result.
* :bug: fix: fix the instability  of `poly` method due to unsigned integer underflow and uninitialized dim field: [c4755ac](https://github.com/yoshoku/numo-narray-alt/commit/c4755acabc6621f5e3302ebe1f535dceb0496938)
* :bug: fix: fix memory leaks caused by not freeing allocated shape arrays: [#9](https://github.com/yoshoku/numo-narray-alt/issues/9), [c5b768d8](https://github.com/yoshoku/numo-narray-alt/commit/c5b768d8ccec0a39beebf07bb85ae01cf0731c7f), [4018e657](https://github.com/yoshoku/numo-narray-alt/commit/4018e657552d9a209059e06a3e63bddfd4f96939)
* :bug: fix: fix out-of-bounds access to `na1->stridx` when `q[i].orig_dim` exceeds `na1->base.ndim` in dot operation of view:
  [cd2f136](https://github.com/yoshoku/numo-narray-alt/commit/cd2f136a3d73ef4ba33229c0c416c4d21ad0631d)
* :bug: fix: fix double macro argument reference causing double yield in the map methods of SFloat and DFloat: [#11](https://github.com/yoshoku/numo-narray-alt/pull/11)
* :sparkles: feat: add `mean`, `var`, `stddev` and `rms` methods to integer type arrays such as Numo::Int32 and Numo::UInt32: [Numo::Int32#mean](https://gemdocs.org/gems/numo-narray-alt/0.9.7/Numo/Int32.html#mean-instance_method)
* :sparkles: feat: implement `cov` method: [Numo::NArray#cov](https://gemdocs.org/gems/numo-narray-alt/0.9.7/Numo/NArray.html#cov-instance_method)
* :sparkles: feat: add `argsort` method to classes that have the `sort_index` method: [Numo::NArray#argsort](https://gemdocs.org/gems/numo-narray-alt/0.9.7/Numo/NArray.html#argsort-instance_method)