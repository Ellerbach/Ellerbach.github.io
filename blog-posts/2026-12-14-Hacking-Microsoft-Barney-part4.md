# Bringing Microsoft's ActiMates Barney Back to Life - Part 4: Teaching an Old Dinosaur New Words

In the [third post](./2026-11-25-Hacking-Microsoft-Barney-part3.md), I recovered understandable speech from captured messages. That answered an important question: what had the original game been telling Barney to say?

Now I wanted something slightly more ambitious: **type my own sentence and hear it come out of the actual toy**.

Not a WAV file on my laptop. Not a log saying "success". The purple dinosaur, speaking.

Naturally, this involved speech processing, electrical troubleshooting, and installing software on Windows XP. A perfectly normal evening. 🦖

![Microsoft ActiMates Barney](../assets/Barney.jpg)

## Text is not a Barney command

The original protocol does not offer a convenient command like:

```text
SAY "Hello Barney!"
```

That is an imaginary example, unfortunately. The Pack expects the compact D6 speech frames described in part three, not written words.

I already had an English/French Text2Speech synthesizer for .NET nanoFramework. It turns text into [PCM audio](https://en.wikipedia.org/wiki/Pulse-code_modulation): a sequence of numbers describing a sound waveform.

I explain that project in [Building a Small Speech Synthesizer in C# on .NET nanoFramework](./2026-10-08-Building-a-Small-Speech-Synthesizer-in-csharp-on-nanoFramework.md).

Useful starting point. Wrong output format.

The missing piece was an **audio-to-D6 encoder**.

## Running the speech recipe backwards 🛠️

Decoding D6 means taking energy, pitch and filter settings and producing sound. Encoding means analysing sound and choosing suitable values for those settings.

That second direction is less forgiving. There is no single perfect recipe for every tiny slice of audio.

My lightweight TTS produces 8,000 samples per second. The encoder processes short slices like this:

```text
20 milliseconds of audio
        |
        v
160 input samples at 8 kHz
        |
        v
Resample to 200 analysis samples at 10 kHz
        |
        v
Estimate energy, voicing, pitch and LPC filter settings
        |
        v
Choose representable D6 values and pack a frame
```

That final choice is [quantization](https://en.wikipedia.org/wiki/Quantization_(signal_processing)): replacing a calculated value with one the format can represent. D6 has small lookup tables, not unlimited precision.

The output is a one-byte silence frame, a five-byte unvoiced frame, or a seven-byte voiced frame. Then the MIDI command wrapper, packing and checksum go around it.

The encoder is my approximation, not the original TI production encoder. **A valid frame can still sound bad.** The checksum does not care whether a vowel resembles a distressed kettle.

## A conversation, not a fire hose 🚦

Generating frames was only half the job. Sending all of them as quickly as possible was not a playback strategy.

The controller had to:

1. Discover the Pack.
2. Acquire the toy using the current returned setup value.
3. Check the expected replies.
4. Send speech at a nominal 20-millisecond frame cadence.
5. Honour the Pack's pause and resume indications.
6. Finish with silence and release the session.

The timing remained a **practical working choice, not a measurement** of every internal detail of the toy.

I also kept a way to send the original captured speech frames. That provides a useful comparison: it exercises the playback path without adding uncertainty from my new audio encoder.

Importantly, it reuses **speech data**, not yesterday's setup token or every command in the old recording.

## The ESP32 detour: listening is easier than talking 🔌

The ESP32 recorder from part one was a passive listener. Turning it into a controller required different wiring.

Simply attaching a transmit pin to a line already driven by the PC creates contention. Closing the game does not magically disconnect the PC's electrical output.

An active bridge needs the direct data paths broken and the two directions connected correctly. A level shifter is not an isolation switch.

I also ran into trouble with the BSS138 level-shifter path. A direct ESP32 loopback worked, while a loopback through that path did not.

That did not prove every BSS138 board was unsuitable. It showed that my active electrical setup was not trustworthy. Just look at my mess:

![Electronic cabling](../assets/barney-cabling.jpeg)

Rather than change the protocol to compensate for a wiring problem, I went back to a known-good interface.

I also measured the supposedly 5 V supply reaching the Pack through my USB-powered ESP32-S3 setup: it was closer to **3.5 V**. I added an external 5 V supply for the Pack. Remember the multimeter in the [equipment list from part one](./2026-11-10-Hacking-Microsoft-Barney-part1.md#what-equipment-do-we-need-)? It had just earned its place in the toolbox. Apparently, a "5 V" label is not a measurement. 😉

## Windows XP enters the chat 💾

I still had the old PC with its working sound-card MIDI/game port. Why not let it handle the connection it was designed for?

I built **BarneyXP**, a C# Windows Forms application targeting **32-bit Windows XP and .NET Framework 4.0**. Back to the future, well, to the past. 😀

The application uses Windows' existing [MIDI output API](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/nf-mmeapi-midioutshortmsg) and input callbacks. The original DLLs were a reference for understanding the protocol, not a runtime dependency.

```text
My C# application on the old PC
        |
        | Original sound-card MIDI/game port
        |
Original PC Pack
        |
        | Original wireless link
        |
      Barney
```

![The original ActiMates PC Pack](../assets/Barney-pack.jpg)

No ESP32 or experimental level shifter is needed in this configuration. The original Pack keeps its original connection and power path.

One small trap: selecting the Windows software synthesizer sends music to the PC, not bytes to the Pack. I needed the sound card's external MIDI input and output.

Another: installing .NET Framework 4 on XP first required Windows Imaging Component. Apparently, teaching a dinosaur new words also requires satisfying a vintage installer's dependency collection.

I built the app on modern Windows and copied it across using a USB key. XP belongs on an isolated laboratory setup, not on today's internet (well, I still did to test anyway).

## The dinosaur actually spoke 🎉

This time, the result was not just software decoding on a modern computer. I could send speech through the original Pack and hear it from the real toy.

That was the milestone: **my own application could make Barney speak without running the original game**.

It was not a clone of Barney's original voice. The source voice came from the TTS engine, and both the approximate encoder and the toy's synthesis affected the result. Some words could still be substantially distorted.

Working communication and beautiful speech are two separate achievements. I had made real progress on the first, with plenty still to improve on the second.

## More than one way to find a voice

The desktop app also gave me room to compare speech sources:

| Source | Why try it? |
| --- | --- |
| My lightweight English/French TTS | Small, predictable and suitable for the embedded path |
| A smoother desktop renderer | More processing available for voiced sounds and their transitions |
| Installed Windows speech voices | Another source of audio, using Windows' speech components |

All still needed the D6 encoder. A different voice did not bypass the protocol.

Later experiments improved continuity between adjoining voiced sounds rather than fading every sound back to silence. The smoother voice sounded better to me, but I did not treat that as proof that every sentence was clearer.

No cloud service was needed. Just local speech generation, an old interface, and a dinosaur with a newly expanded vocabulary.

## Next: following the signal into the air 📻

The original Pack was still doing the wireless work. I understood the conversation going into it, but not yet the radio signal coming out.

In the next post, I'll describe listening with a [software-defined radio](https://en.wikipedia.org/wiki/Software-defined_radio) and comparing the wireless recording against the exact commands I had sent.

First I listened to the cable. Now it was time to listen to the air.
