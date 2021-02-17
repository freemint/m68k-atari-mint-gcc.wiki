The gcc [[M680x0 Options man page|M680x0 Options]] gives a brief description of each `-m` option. However there's much more to it and many implementation details stay hidden unless one decides to dig deeper. This is my collection of note and findings.

## arch vs. cpu vs. tune

Older gcc versions (before 4.3) used simple `-m680x0`-like notation giving very little room for configurability (and misunderstandings). gcc 4.3 [introduced](https://gcc.gnu.org/gcc-4.3/changes.html) `-march` / `-mcpu` / `-mtune` trio which is not 100% bullet-proof and source of many misconceptions. One can ask whether it bothers us, m680x0 users?

The short answer is no, it doesn't: we have a hard set of available CPUs (basically all 680x0s + one ColdFire CPU, a MCF5474) so basically we can interchangeably use `-march=` and `-mcpu=` with arguments `68000`, `68010`, `68020`, `68030`, `68040` and `68060`. For the 5474 it is a bit different -- it is Revision B of the ColdFire instruction set architecture (ISA_B) so that implies `-march=isab` while the actual CPU is 5474 so that implies `-mcpu=5474` (well, `5475` [in fact](https://github.com/freemint/m68k-atari-mint-gcc/issues/14)). But since there are no other ColdFire CPUs for our platform, we are fine with `-mcpu=5475` and that's that.

The long answer is that we can use those three parameters to better understand how the m68k backend works.

`-march` says what instruction set architecture should generate gcc code for. As mentioned, for 680x0 we have only one architecture and one CPU but ColdFire (and other CPUs like x86 or ARM) offers more flexibility so you can generate code for one family of CPUs (for instance those running on ISA_B, ARMv6, SSE2 or whatever) and yet optimise for one specific CPU (but using only CPU instructions from given instruction set architecture).

`-mcpu` is a narrower version of `-march`. Again, in our 680x0 case there's nothing to narrow down (gcc doesn't see 68000 as an architecture for 68030 cpu for instance) but in case of other CPUs you can optimise for one specific CPU and not just the whole CPU family (which can use less instructions and therefore generate more generic code).

_You can use `-march` and `-mcpu` together but it's not very useful as you can use only allowed combinations and `-mcpu` takes preference. So it's essentially the same as without `-march`. It can have some special uses like when you want to be 100% sure that given CPU belongs to certain instruction set architecture but otherwise try to use only one of them._

`-mtune` is more interesting -- it says which microarchitecture tune code for (within the constraints set by `-march` and `-mcpu`). So it can't add new instructions if the arch/cpu is an older CPU yet it can try to benefit from different instruction timings or remove unsupported/emulated instructions not present on the newer CPU we are tuning our code to .

_As 680x0's `-march`/`-mcpu` implies `-mtune` with the same value, you can safely use just `-mcpu`. With one particular exception and that is `-mtune=68020-40` and `-mtune=68020-60` (`-m68020-40` and `-m68020-60` respectively)._