<h1 align="center">omil-lab</h1>

<p align="center">
  <em>Lift x86 Windows binaries into .NET IL that runs anywhere, and watch everything they do</em>
</p>

OMIL (Oh My IL) translates the machine code of an `.exe` or `.dll` (x86-64 and 32-bit x86) into a
.NET assembly. Windows is emulated in managed code, so the lifted program runs on the CLR on any
platform, and every call it makes goes through one policy layer and one trace stream.

| Repository | What it holds |
|---|---|
| [omil](https://github.com/omil-lab/omil) | The lifter (Rust) and its runtime (C#): Win32 emulated in .NET, the policy layer, the trace stream |
| [omil-corpus](https://github.com/omil-lab/omil-corpus) | Test binaries built from C, C++, Rust and C#, run natively and lifted with the same inputs |
| omil-monitor (soon) | A desktop app that runs a lifted program and shows, live, everything it does |

Licensed under GPL-3.0.
