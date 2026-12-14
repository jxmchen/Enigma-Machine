# Enigma Machine

A command-line Java simulation of a simplified version of the World War II German **Enigma** cipher machine. Its rotor wirings come from the M3 Enigma.

You pick a set of rotors and type lines of text, and the program prints the encoded text. Like the real machine, encoding is its own inverse: entering the encoded text with the same rotor settings gives you back the original message.

## How to run

You need a Java JDK (8 or newer).

```bash
javac *.java
java Enigma
```

1. When asked for a rotor configuration, enter rotor numbers from 0 to 8 separated by spaces, e.g. `1 2 3`. Rotor 0 is the identity rotor, which is handy for testing.
2. Type lines of text to encode. Press Ctrl-D to quit.

```
1 2 3
HELLO WORLD
Encoded Result: BUKRV CIQDE
```

`EnigmaEC` is an extended version (the extra-credit part) that adds a plugboard, which swaps pairs of letters.

## Files

| File | Purpose |
|---|---|
| `Enigma.java` | Main program: rotor setup, encoding and rotor stepping |
| `EnigmaEC.java` | Extended version with a plugboard |
| `RotorConstants.java` | Rotor and reflector wirings (provided by course staff) |

## Background

This was a pair-programming school project in an introductory Java course in 2013. Course staff provided `RotorConstants.java` and the method outlines. The students implemented the encoding logic.
