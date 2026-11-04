# Writing Effects

Each `.scd` file directly in `Effects/` returns a function. Its filename is the effect name;
F2 compiles `myDelay.scd` as `fx_myDelay`. Function arguments become effect controls.

## Contract

- Declare an `in` argument for the input bus.
- Read stereo audio with `In.ar(in, 2)` and return two channels.
- The compile supplies `out`; reserve that name.
- Apply parameter smoothing inside the function where required.
- Bound delay times, filter frequencies and feedback to their valid ranges.

```supercollider
// Effects/myDelay.scd
{ |in, mix = 0.5, time = 0.25, decay = 2, tone = 8000|
    var sig = In.ar(in, 2);
    var dt = Lag.kr(time.clip(0.005, 2), 0.01);
    var wet = CombC.ar(LeakDC.ar(sig), 2, dt, decay.clip(0, 12));
    wet = Sanitize.ar(LPF.ar(wet, Lag.kr(tone.clip(20, 20000), 0.01)));
    XFade2.ar(sig, wet, Lag.kr(mix.clip(0, 1), 0.01) * 2 - 1);
}
```

## Volume and pan

```supercollider
// Effects/amp.scd
{ |in, amp = 1, pan = 0|
    var sig = In.ar(in, 2);
    Balance2.ar(sig[0], sig[1], Lag.kr(pan, 0.05)) * Lag.kr(amp, 0.01);
}
```

## Reverb

```supercollider
// Effects/room.scd
{ |in, mix = 0.5, room = 0.7, damp = 0.2|
    var sig = In.ar(in, 2);
    var input = LeakDC.ar(sig);
    var wet = FreeVerb2.ar(input[0], input[1], 1, room.clip(0, 1), damp.clip(0, 1));
    XFade2.ar(sig, Sanitize.ar(wet), Lag.kr(mix.clip(0, 1), 0.01) * 2 - 1);
}
```

Use `LeakDC` for DC removal and `Sanitize` for non-finite output. Feedback networks also need
explicit gain limits or limiting inside the loop. These measures do not define the parameter
ranges shown by the interface.

## Modulation

FX locks and FX ramps address rack effects by alias and parameter. Harmonic arms can address
supported rack frequency controls. Processor cards expose the arm targets of their card chain;
see [[Routing]] and [[Arm Kinds|Arm-Kinds]].

## Compilation and reload

Saving a watched effect file requests a project recompile. Shell → `export ctx` requests it
manually. Deploy the rack after recompilation to recreate its nodes with the updated graph.

A parse error or unresolved class fails compilation and reports the file and error location.
A file that evaluates to an incompatible value is ignored and reported. An effect declaring
its own `out` is rejected. Custom UGens require language classes and server-compatible plugins.

See [[Rack]], [[Writing Synths|Writing-Synths]] and [[Project Structure|Project-Structure]].
