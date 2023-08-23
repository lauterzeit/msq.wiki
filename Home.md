Welcome to the msq wiki!
# Introduction

In 1984 Roland released the MSQ-100, its second MIDI digital keyboard recorder (sequencer). The MSQ-100 was the little sibling to the world's first MIDI sequencer, the MSQ-700. With iconic Juno-style panel design, the Roland MSQ-100 was intended to sit on top of the Juno-106 keyboard. Very crude editing functions (no quantize!) and only one track (although multi-channel) MIDI recording make the unit's utility in modern music production seem limited - at first glance.

Despite the MSQ-100's simplicity, the sequencer has a respectable 120 PPQN internal resolution and can tightly synchornize to either MIDI clock or legacy DIN Sync. While not as 'tight' and precise as the Akai MPC3000 or the Roland MC-4, the MSQ-100's timing is nonetheless impressive for its age. The SH-101 style step sequencing is also interesting.

The problem has always been - how does one get anything musically interesting into the sequencer? ...since the interface and lack of editing leave so much to be desired. Well, the MSQ-100 was also unique for the era with an ability to save or load sequencer data via MIDI SysEx. This 'Q1' format sequencer data was non-standard, so could only be used with another MSQ-100. No other device, not even a Roland MC-500/300/50 can read/write the 'Q1' format.

Until now...

# Standard MIDI file conversion

**msqconvert** is a simple file translator / converter for Apple OSX platform, allowing you to convert between standard MIDI files and the MSQ-100 'Q1' SysEx format. It works in both directions; you can take a Standard MIDI files [exported from Ableton Live clips or other sources] and convert it to the an MSQ SysEx (System Exclusive) file, or the reverse conversion.

# Features / Limitations

The **msqconvert** software utility is has been abandoned since 2013, yet likely will cover most needs. While the current version is a only a command line utility (requires the user to open a terminal in OSX), the full GUI version will arrive as soon as possible after beta testing. Meanwhile please note the utility's features.

## Features:

    Handles timebase (PPQN) conversion of MIDI files suiting MSQ's 120 PPQN
    Handles multiple time-signature changed within sequence
    Automatically completes (with rest) sequences' last measure, helpful for loops
    Can filter program change, bank select, aftertouch, controller messages
    Can filter or isolate specific MIDI channel data
    Forward conversion (default) can acccept Format 0 or 1 MIDI files as input
    Automatically appends target filename with "_msq[.syx]" (forward) or "_qsm[.mid]" (reverse)

## Limitations:

    Ignores tempo changes (due to 'Q1' format and hardware limitations)
    Controller filtering is [currently] all or none.
    Reverse conversion from MSQ SysEx to Standard MIDI is Format 0 only
    Format 1 track merge is implemented but still has some odd behavior
    Current beta version is a command line utility - GUI version arriving soon though!

## Future Enhancements:

    Send SysEx to/from MSQ-100 within program, without need for other tools.
    GUI version - require another developer to continue code base.
    "Roundtrip" quantize and filtering for .syx files
    Possible VST version for direct sequencing export within DAW application

 
# Modern Studio Scenario

Say you have a great MIDI sequence you've created in Ableton Live and it sounds okay with a softsynth, but you prefer to play the MIDI notes on an external hardware synth. Typical DAW MIDI clock jitter and latency issues can ruin the performance timing.

If you have a Roland MSQ-100, an [Innerclock Systems](http://www.innerclocksystems.com/) Synq-Lock (with its Sync-Gen II Pro software), LauterZeit msqconvert software and [Snoize](http://www.snoize.com/) SysEx Librarian, then you can get those inspired MIDI notes into the MSQ-100 and synchronize it to the Synq-Lock via either DIN Sync or MIDI clock. This allows you to lock up the whole system to Ableton's timeline, jitter-free.

Just to dispell the following argument; "you could just play the notes out of the DAW and record them directly into the MSQ." - Yes, however, the MSQ-100's resolution is so high that it will faithfully record all those jitter and latency errors! .. and there's no quantize function on the MSQ-100 so you cannot correct the timing errors. The only way to get perfect note timing into the unit is via msqconvert. [Aside from manual step-mode entry.]  Also, the whole process of exporting a MIDI file from Ableton, converting it with msqconvert ulility and transmitting it the the sequncer via SysEx Librarian - all takes less than a minute! That's a huge time saving in proudction workflow.

 
How to get, install and test the Beta

Please acknowledge that this current [free] version ( V0.33 ) may contain unknown bugs and you should only download and install at your own risk. LauterZeit will not be responsible for any loss or damage that this software might cause! If you are a savy beta tester, you probably know how to mitigate any such risk. For example, a good practice is to create an isolated "sandbox" directory in which to install and run the program. If you understand the risk, then proceed to download this [.zip](http://www.lauterzeit.com/msq/beta/msqconvert_v033.zip) (right-click) file and save if to a sandbox directory where you unzip the executable  **msqconvert**.  Best also to copy any MIDI files requiring conversion to the sandbox or a sub-directory thereunder. There is another piece of free software you will need to get these newly converted  _msq.syx  files transferred to the MSQ-100. This is the excellent [SysEx Librarian](http://www.snoize.com/SysExLibrarian/) by SNOIZE (aka Kurt Revis). If using in a sandbox directory, you'll have to invoke the program from the terminal by typing " ./msqconvert " as the executable might not be in your environment's  $PATH.  Once you're satisfied with the program, you can move it to /usr/local or another suitable directory in your system's path.


# Usage

Usage: msqconvert sourcefile[.mid | .syx] [-t track]
                  [-q PPQN] [-f filters] [-r]
msqconvert translates a Standard MIDI File to a
Roland MSQ-100 SysEx file with 'Q1' sequencer data.

  If sourcefile is .mid then a target file will be
  created having the same name appended with _msq.syx
  If sourcefile is .syx then the reverse conversion is
  performed, whereby -q option sets the PPQN (timebase)
  for new MIDI file. If converting FROM Format 1 MIDI
  file, then the -t option specifies track num.
  The -f option invokes message filtering as follows:
    p = program change and bank select messages
    l = controllers change
    a = channel and/or polyphonic aftertouch
    b = pitch bend
    c = channel
    x = all except channel (solo)

Examples:
  msqconvert my_song[.mid] -t 3 -f pax14
      which converts only track 3 and filters
      program changes, aftertouch and all
      channel messages except Ch. 14
      Output file is my_song_msq.syx

  msqconvert my_step_seq[.syx] -q 480 -f c3
      which reverse converts without Ch. 3
      to Std. Midi at 480 PPQN. If -q is omitted,
      then the default of 120 PPQN is used.
      Output file is my_step_seq_qsm.mid

  msqconvert my_step_seq[.syx] -rq 30 -f b
      * ( -r option NOT YET IMPLEMENTED )
      which performs a 'roundtrip' quantize to
      sixteenth notes and filters pitch bend data.
      Output file is my_step_seq_qnt.syx

Visit http://lauterzeit.com/msq for updated info.

Tips:   For the reverse conversion, you typically don't need to specify the PPQN (Pulses Per Quater Note) timebase. Just use the default of 120. Ableton Live can import 120 PPQN Format 0 MIDI files just fine. However, Ableton always exports 96 PPQN Format 0 files. If you mistype or try entering a timebase which is not divisible by 24, MSQconvert will correct it to the nearest PPQN value that is divisable by 24. Also note, 96 PPQN is the minimum allowable value and 960 PPQN is the maximum.  A general note about the current beta - Format 0 MIDI files yields more predictable results than Format 1 files.

 
# Miscellaneous

The msqconvert program was written in C++ in 2013, based upon the **JUCE v2.0** (https://juce.com/) framework by Raw Material Software. They are now up to v7.0 JUCE (Jules' Utility Class Extensions) is an excellent C++ class library. Bravo Julian Storer!   The coding of msqconvert took me about a "dotted fortnight" to get to V 0.30 beta. That's a musicial way of saying it took three weeks.


## Release History :

    Beta v0.30 - 18 April 2013 - initial release
    Beta v0.31 - 21 April 2013 - fixed minor bugs
    Beta v0.33 - 23 April 2013 - optimized Note-Off behavior at end of measures