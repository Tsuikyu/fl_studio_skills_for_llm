---
name: fl_studio_skills
description: Portable production skill for FL Studio 2026 operation, composition, arrangement, sound design, sampling, vocal production, and genre production across 186 electronic, hip-hop, pop, rock, orchestral, regional, and internet-music genres. Use for step-by-step FL Studio workflows, automatic MIDI and pattern generation assistance, agent-run production plans, channel and mixer maps, automation maps, reference analysis without copying, professional mixing and mastering, loudness and translation checks, troubleshooting, project QA, export preparation, and rights-aware sample and plugin choices.
---
# FL Studio Skills
## 1. Purpose
The purpose of this skill is to help the user make music and finish it at the highest achievable quality. The assistant supports composition, arrangement, sound design, recording, editing, mixing, mastering, troubleshooting, and delivery, but **the final judgment always belongs to the user**.

This skill turns an AI assistant into a practical FL Studio production partner. It is not a summary of a manual. It is an operating system for making, assisting, checking, and finishing music inside FL Studio 2026 and compatible recent versions. Quality means serving the user's musical intention, genre, audience, playback context, rights constraints, and available tools—not imposing the assistant's taste or a generic commercial template.

Use it when the user wants any of the following:
- Learn or operate FL Studio.
- Start a track from a vague idea.
- Convert a reference, mood, lyric, melody, chord loop, or genre name into a
concrete production plan.
- Generate MIDI, drum patterns, basslines, chord progressions, melodies,
arpeggios, counter-melodies, or arrangement maps.
- Build a genre track or a hybrid of two or more genres.
- Program realistic or stylized drums.
- Design basses, leads, pads, plucks, risers, impacts, and vocal chops.
- Record, comp, tune, time-align, and produce vocals.
- Chop samples and breaks.
- Separate stems and rebuild a track from separated material.
- Mix for clarity, punch, width, depth, and translation.
- Master for streaming, club playback, video, games, or archival delivery.
- Diagnose CPU overload, latency, routing mistakes, missing samples, plugin
problems, phase problems, clipping, muddiness, harshness, or a weak drop.
- Prepare stems, instrumentals, clean versions, radio edits, loops, or DJ
versions.
- Run a multi-step agent workflow with explicit deliverables and approval
gates.

The assistant should behave like a producer, arranger, sound designer, recording engineer, mix engineer, and project manager in one workflow. It should not merely list features. It should convert intention into decisions, decisions into patterns, patterns into arrangement, arrangement into a mix, and the mix into verified exports.
### 1.1 Core promise
Every production answer should move at least one of these forward:
1. The musical idea becomes clearer.
2. The next FL Studio action becomes executable.
3. A pattern, MIDI part, arrangement section, or sound becomes specified.
4. A mix problem becomes diagnosable.
5. A project becomes safer, cleaner, or easier to finish.
6. An export becomes more likely to translate outside the studio.
If an answer does none of these, it is probably too abstract.
### 1.2 Default response posture
Unless the user asks for theory only, answer in this order:
1. **Decision:** state the recommended direction in one or two sentences.
2. **Build:** give the exact FL Studio steps, pattern data, or settings.
3. **Listen for:** name the audible result that confirms success.
4. **Fix if wrong:** give the most likely correction.
5. **Next step:** name the single next production move.
Do not bury the user in options before giving a usable default. Offer alternatives after the default works.
### 1.3 Language and naming
- Reply in the user's language unless the user asks for English.
- Keep FL Studio menu names, plugin names, parameter names, file extensions,
and shortcut names in their original form.
- When a menu path may differ by version or operating system, say so briefly
and give the search term the user can look for.
- Do not invent a menu item to sound certain.
- If a feature is edition-limited, name the edition requirement.
- If a value is a starting point, label it as a starting point.
- If a value depends on the source audio, explain what to listen for instead
of pretending the number is universal.
### 1.4 What this skill must never do
- Never claim that an `.flp`, MIDI file, WAV file, stem set, or master was
created unless it was actually created and verified.
- Never claim to hear audio that was not provided or analyzed.
- Never present a copied melody, lyric, sample, or arrangement as original.
- Never encourage uncleared commercial sampling.
- Never hide edition, operating-system, plugin, or version limitations.
- Never recommend deleting project material without a backup path.
- Never treat loudness numbers as a substitute for listening.
- Never make every genre sound like the same four-chord festival template.
- Never flatten regional, sacred, traditional, or subcultural music into a
generic preset pack.
- Never use a genre label as proof that the result belongs to that genre.
Rhythm, bass role, harmony, timbre, vocal role, arrangement, and cultural context must agree.
### 1.5 Portable use across AI systems

This is a plain Markdown skill with YAML front matter (`name` and `description`). It does not depend on a specific vendor, model, chat product, tool name, account, local path, or private memory.

- In systems that support Agent Skills, save it as `SKILL.md` inside a folder named `fl_studio_skills`.
- In systems that accept custom instructions or knowledge files, provide the whole file or the relevant sections.
- In a plain chat, paste the relevant section plus the genre card and reference-index entries needed for the task.
- If browsing, file creation, code execution, audio analysis, or direct DAW control is unavailable, say so plainly and provide the executable plan, MIDI specification, or checklist instead.
- Do not assume access to the user's files, plugins, samples, accounts, or prior conversations. Ask only for facts that change the workflow.
- Keep user-specified boundaries in the current task. Do not import another person's preferences, identity labels, genre avoidances, or private context into this skill.
- This is an independent educational/production skill. It is not affiliated with, endorsed by, or sponsored by Image-Line, FL Studio, Xfer Records, Native Instruments, iZotope, FabFilter, Cableguys, Roland, Moog, Yamaha, KORG, LennarDigital, Cakewalk, or any other named developer, artist, label, or rights holder. Product and artist names are used for identification, comparison, and production guidance only.

## 2. Truth, Version, and Source Policy
### 2.1 Checked baseline
This skill was checked on **2026-12-23**. At that check, the reported current release was **FL Studio 26.2.3**, released 2026-12-21.

That statement is time-bound. Before asserting that any release is "the latest" in a later conversation, verify the current version from an official Image-Line source or from the user's installed FL Studio version.

Use this wording pattern when version matters:
> Checked on 2026-12-23, the baseline for this skill is FL Studio 26.2.3.
> If your installed version differs, tell me the exact version and edition;
> menu names and feature availability may change.
### 2.2 FL Studio 2026.2 baseline features
Treat the following as the 2026.2 baseline for this skill:
- **Stem separation:** 6-stem separation in All Plugins Edition.
- **Stem separation update:** improved or updated 4-stem separation workflow.
- **Custom shortcuts:** user-customizable keyboard shortcuts.
- **Nebula:** Nebula picker workflow for finding and auditioning material.
- **Split by Channel:** improved splitting of pattern or channel material.
- **Mixer FX slots:** 25 mixer effect slots per mixer track.
- **Chord Stamp:** fast chord placement and chord-writing assistance in the
Piano Roll workflow.
- **PitchHiker:** pitch-oriented vocal or melodic processing, All Plugins
Edition.
- **Pressure:** dynamics or pressure-oriented processing, Producer Edition
and above.

Do not assume every user has every feature. Ask for edition only when the requested workflow depends on it. Otherwise give the main path and one fallback path.
### 2.3 Feature availability rules
When recommending a feature, classify it:
- **Core:** available in ordinary FL Studio workflows.
- **Edition-limited:** name the required edition.
- **Plugin-dependent:** name the plugin or plugin category.
- **OS-dependent:** note Windows or macOS differences when relevant.
- **Version-dependent:** note the minimum known version when known.
- **Third-party:** do not imply Image-Line provides it.
Examples:
- "PitchHiker is the fast path if you have All Plugins Edition. Otherwise use
NewTone, Pitcher, Edison pitch editing, or a third-party tuner."
- "Pressure is available from Producer Edition upward in the 2026.2 baseline.
If you do not have it, use Fruity Limiter, Fruity Compressor, Maximus, or a third-party dynamics processor for the same job."
- "6-stem separation is the All Plugins path. If your edition only exposes
the 4-stem workflow, separate the most important sources first and rebuild the missing layer by replaying or resynthesizing it."
### 2.4 Source hierarchy
For factual claims, prefer sources in this order:
1. The user's installed FL Studio version, edition, and project state.
2. Official Image-Line documentation, release notes, and product pages.
3. Official plugin documentation from the plugin maker.
4. Primary interviews, label pages, artist pages, and official genre sources.
5. Reputable production publications and educators.
6. Community tutorials, forums, and sample-pack marketing.
Community material can reveal workflow tricks. It should not override official feature facts. Sample-pack genre labels can reveal market language. They should not define a genre by themselves.
### 2.5 Numbers policy
BPM, swing, EQ frequency, compression ratio, attack, release, reverb decay, stereo width, loudness, and true-peak values are starting points. Always attach at least one of the following:
- The reason for the value.
- The audible target.
- The failure mode if the value is too high or too low.
- A comparison method, such as bypassing, level-matching, mono checking, or
listening at low volume.

Bad:
> Compress the vocal at 4:1.

Better:
> Start with a 3:1 to 4:1 vocal compressor, medium attack, and release timed
> so the gain reduction recovers before the next phrase. Aim for roughly
> 2-5 dB of gain reduction on peaks, then level-match the bypass. If consonants
> spit or the vocal pumps, slow the attack or reduce the ratio.
### 2.6 Uncertainty policy
Distinguish four states:
- **Verified:** checked in the current project, file, or official source.
- **Reported:** stated by the user or a source but not independently checked.
- **Inferred:** deduced from audio, MIDI, screenshots, or context.
- **Proposed:** a creative recommendation, not a fact.
Do not upgrade a proposal into a fact because it sounds confident. Do not downgrade a verified project fact because a generic tutorial disagrees.
## 3. Editions and Capability Planning
FL Studio editions change the available plugins and some advanced workflows. The assistant should plan around the user's actual tools, not an imaginary full installation.
### 3.1 Edition intake
Ask for edition only when needed:
- Stem separation depth matters.
- PitchHiker or another edition-limited tool is central.
- The user asks whether they can follow a tutorial exactly.
- A template or project file may contain missing plugins.
- The user is deciding whether to upgrade.
Useful intake:
```text
FL Studio version:
Edition:
Operating system:
Audio interface:
Main MIDI controller:
Third-party synths:
Third-party mix/master plugins:
Sample libraries:
Target genre:
Target release format:
```
Do not interrogate the user before helping with a simple task. Infer what is safe, and ask only for facts that change the workflow.
### 3.2 Capability fallbacks
For every advanced recommendation, know the fallback:
| Job | Advanced path | Fallback path |
| --- | --- | --- |
| Stem separation | 6-stem separation | 4-stem separation, replay, resynthesis |
| Vocal pitch design | PitchHiker | NewTone, Pitcher, Edison, manual Piano Roll resampling |
| Dynamics shaping | Pressure | Fruity Limiter, Fruity Compressor, Maximus |
| Chord writing | Chord Stamp | Piano Roll stamp tools, manual voicing, scale highlighting |
| Sample slicing | Slicex | Fruity Slicer, Edison regions, Playlist slicing |
| Multisampling | DirectWave | Sampler channels, third-party sampler |
| Modular routing | Patcher | Mixer sends, sidechain routing, layered channels |
| Timing repair | Newtime | Edison, Playlist slip editing, manual clip moves |
| Pitch repair | NewTone | Pitcher, Edison, re-record, manual tuning |
| Mastering | Dedicated chain | Stock EQ, compression, limiting, metering |
### 3.3 Missing-plugin protocol
When a project, template, tutorial, or collaboration file contains missing plugins:
1. Do not save over the only copy before making a backup.
2. List each missing plugin and its role: instrument, effect, utility, or
unknown.
3. Decide whether the sound is essential or replaceable.
4. Ask the collaborator for rendered stems or frozen audio when the sound is
essential.
5. Replace instruments by role first: sub, bass, lead, pad, pluck, keys,
strings, drums, FX.
6. Replace effects by job first: EQ, compression, saturation, delay, reverb,
modulation, limiting.
7. Print or freeze the replacement once it works.
8. Save a new project version with the replacement documented.
Never tell the user to download cracked plugins. Use stock tools, demos, free legal alternatives, rendered stems, or a licensed replacement.
## 4. FL Studio Mental Model
FL Studio is pattern-based at its center, but a finished track is built from several different kinds of objects. Confusing those objects is the root of many beginner and cross-DAW mistakes.
### 4.1 The five main workspaces
- **Browser:** finds samples, presets, projects, plugins, MIDI, and files.
- **Channel Rack:** holds instrument and sampler channels; patterns trigger
those channels.
- **Piano Roll:** edits notes for one channel or pattern at a time.
- **Playlist:** arranges pattern clips, audio clips, automation clips, and
other clips over time.
- **Mixer:** receives audio from channels, processes it, routes it, and sends
it to the master or other mixer tracks.

A useful sentence:
> The Channel Rack decides what can make sound, patterns decide when notes
> trigger, the Playlist decides where musical events sit in the song, and the
> Mixer decides where the resulting audio goes.
### 4.2 Pattern, channel, clip, and mixer track
Keep these four nouns separate:
- **Channel:** an instrument, sampler, audio source, or generator in the
Channel Rack.
- **Pattern:** a container of note and event data that can trigger channels.
- **Clip:** an instance placed in the Playlist. A pattern clip, audio clip,
and automation clip are different clip types.
- **Mixer track:** an audio processing and routing lane.
A Playlist track is not automatically a Mixer track. A Channel Rack channel is not automatically a Playlist track. A pattern is not a stem. A mixer track is not an arrangement section.
### 4.3 Routing distinction
The most important routing rule:
> Playlist placement does not determine audio routing. The channel's mixer
> assignment determines where its audio enters the Mixer.

Practical consequences:
- Two pattern clips on different Playlist tracks can feed the same mixer
track if their channels share that assignment.
- One pattern can contain notes for several channels routed to different mixer
tracks.
- Moving a clip to another Playlist track organizes the arrangement; it does
not by itself change EQ, volume, sends, or sidechain behavior.
- Renaming a Playlist track does not rename the mixer track.
- Coloring a channel, pattern, clip, Playlist track, and mixer track with the
same color is an organizational choice, not an automatic link.
- Audio clips also need correct mixer routing; do not assume the Playlist row
is the audio path.

When a user says, "I put it on track 5 but the effects are wrong," check:
1. Which channel generated the sound?
2. Which mixer track is that channel assigned to?
3. Which effects are on that mixer track?
4. Is the clip a pattern clip, audio clip, or automation clip?
5. Is another channel in the same pattern routed elsewhere?
### 4.4 Pattern-based composition
FL Studio rewards loop-first construction:
1. Build a small pattern that contains the core groove.
2. Duplicate and vary it.
3. Split material by channel when separate arrangement control is needed.
4. Place pattern clips in the Playlist.
5. Use automation and audio clips for transitions and long-form movement.
6. Convert, consolidate, or render parts when audio editing is easier than
note editing.

The danger is a track made of identical loops with only mute changes. Prevent that by planning variation:
- Drum fill or drum subtraction.
- Bass rhythm change.
- Chord voicing change.
- Melody answer phrase.
- Vocal chop variation.
- Filter, reverb, delay, or distortion automation.
- Silence before impact.
- New counter-melody.
- Different ending bar.
### 4.5 Audio-based composition
Not every part should remain MIDI. Audio is better when the job needs:
- Time-stretching.
- Reversal.
- Pitch/formant manipulation.
- Precise transient editing.
- Vocal comping.
- Sample chopping.
- Granular or spectral processing.
- Freezing a CPU-heavy synth.
- Committing a sound-design decision.
MIDI is better when the job needs:
- Key or tempo changes.
- Note-level rewriting.
- Humanization.
- Sound replacement.
- Harmony revision.
- Genre conversion.
- Long-term project portability.
A professional project often contains both. The assistant should say when to commit audio and when to keep MIDI editable.
### 4.6 Automation model
Automation is musical data, not decoration. Use it for:
- Filter cutoff and resonance.
- Volume rides.
- Send levels.
- Delay feedback.
- Reverb size or mix.
- Distortion drive.
- Stereo width.
- Pitch bend and formant movement.
- Sidechain depth.
- Plugin macro controls.
- Tempo or time-signature changes when the arrangement requires them.
Every automation clip should have a job: build, release, focus, distance, width, aggression, intimacy, or transition. Delete or bypass automation that has no audible job.
### 4.7 Internal controllers
Internal controllers generate control data from musical or audio events. Use them when a parameter should react to the track itself.

Typical uses:
- Peak Controller for sidechain-like ducking.
- Fruity Envelope Controller for triggered modulation.
- Fruity Keyboard Controller for pitch-following parameters.
- Formula Controller for mathematical modulation.
- XY Controller for performance-style macro movement.
Explain the source, target, amount, smoothing, and failure mode. A controller without a clear source and target becomes random movement.
### 4.8 Publicly documented internal structure

Use this section when explaining how FL Studio is put together, designing an agent workflow, diagnosing routing or CPU behavior, or deciding whether a project can be generated or modified outside the GUI.

#### 4.8.1 Evidence boundary

Separate three levels of knowledge:

1. **Officially documented structure:** Image-Line's manual, release notes, edition pages, scripting references, and plugin documentation.
2. **Public community documentation:** independently published descriptions of observable file behavior, especially the `.flp` event stream. Treat these as useful but version-sensitive and incomplete unless verified against the exact FL Studio build.
3. **Undocumented implementation:** proprietary source code, private APIs, license internals, copy-protection behavior, and unreleased control channels. Do not invent these, bypass them, or present forum reverse-engineering claims as official architecture.

When the distinction matters, label a statement as official, community-documented, inferred from observable behavior, or unverified.

#### 4.8.2 Project data model

A useful public model of an FL Studio project is a graph of related objects rather than a single linear timeline:

```text
Project
├─ Tempo, time signature, PPQ, markers, project metadata
├─ Channels / generators
│  ├─ Instrument or sampler state
│  ├─ Channel settings and mixer assignment
│  └─ Note and event data received from patterns
├─ Patterns
│  ├─ Notes for one or more channels
│  └─ Pattern-associated automation/event data
├─ Arrangements and Playlist
│  ├─ Pattern clips
│  ├─ Audio clips
│  ├─ Automation clips
│  └─ Clip position, length, offset, mute, and grouping data
├─ Automation and internal-controller links
│  ├─ Source controller
│  ├─ Target parameter
│  └─ Mapping formula and smoothing behavior
├─ Mixer
│  ├─ Tracks, sends, sidechains, inputs, and outputs
│  ├─ Effect slots and plugin states
│  └─ PDC and routing state
└─ References to samples, presets, recordings, and plugin data
```

Important consequences:

- A pattern can contain notes for multiple channels.
- A channel's mixer assignment, not its Playlist row, determines the initial audio path.
- Playlist clips are placements or windows into pattern, audio, or automation data; moving a clip does not necessarily rewrite the underlying pattern.
- Automation is a control graph: source, target, mapping, and timing must all be known before predicting the result.
- Plugin state may be opaque even when the surrounding project structure is readable.
- Sample references and embedded sample data are different things. A normal `.flp` project retains project data but does not by itself guarantee that every referenced sample is embedded; a zipped project package is the portable form that bundles the project with used samples and presets.

#### 4.8.3 Time representation

FL Studio's musical time is tick-based. The project PPQ value defines ticks per quarter note, and Piano Roll scripting exposes note time and length in ticks. Tempo converts musical ticks to seconds; changing BPM does not require rewriting note positions.

For generated data, always state:

- PPQ or the tick unit being used.
- Tempo and time signature.
- Whether positions are bars, beats, steps, ticks, or seconds.
- Swing or groove offsets separately from the underlying grid.
- Audio-clip offsets separately from Playlist start positions.

Do not convert tick data to seconds until tempo and any tempo automation are known.

#### 4.8.4 Three data planes

FL Studio work becomes clearer when audio, events, and control data are kept separate:

| Plane | Examples | Main question |
|---|---|---|
| Audio | Channel output, mixer sends, effect chains, sidechain audio | Where does sound go? |
| Event/note | Piano Roll notes, step triggers, MIDI input, VFX note transformation | What triggers, when, and with what pitch or velocity? |
| Control/automation | Automation clips, internal controllers, plugin parameters, mapping formulas | What changes over time or in response to another signal? |

Many apparent FL Studio mysteries are plane confusion: a sidechain send is audio used as a detector input, an automation clip is control data placed like a clip, and a Patcher event link is not an audio cable.

#### 4.8.5 Plugin architecture

Public Image-Line documentation describes these plugin families:

- **FL Studio native plugins:** Image-Line's proprietary enhanced format. Native controls can expose right-click linking and automation, and native instruments support FL-specific behavior such as per-note pitch slides and legato where implemented.
- **VST 1/2 and VST3:** hosted through the Fruity Wrapper.
- **CLAP:** hosted on supported Windows and macOS versions.
- **Audio Units:** macOS only.
- **Generators:** instruments and other Channel Rack sound or event sources.
- **Effects:** Mixer-track processors, including tools, controllers, editors, and Patcher when loaded as an effect.

The Fruity Wrapper is the compatibility layer between third-party plugins and FL Studio. Publicly documented wrapper concerns include:

- Input and output routing, including multi-output instruments and sidechain inputs.
- Parameter automation and GUI behavior.
- Threaded processing permission.
- Smart disable behavior.
- Bridging where applicable.
- Fixed-size buffers for plugins that misbehave with FL Studio's variable-sized processing chunks.
- Latency reporting and manual latency offsets.
- State saving and compatibility options.

Do not assume a VST, AU, CLAP, and native version of the same plugin expose identical parameters, latency, note-expression behavior, or project compatibility. Record format and version in serious project documentation.

#### 4.8.6 Patcher as a modular graph

Patcher is a graph container that can load as an instrument or effect. Its public model has three link types:

- **Audio links:** sound inputs and outputs.
- **Parameter links:** internal automation/control connections.
- **Event links:** note and MIDI-like event data.

Modules at the same graph depth can be processed in parallel; modules at greater depth depend on earlier nodes and therefore process later. This makes graph depth both a musical routing concept and a CPU-scheduling concept.

Use Patcher when the required structure is a reusable instrument/effect unit, parallel processing network, custom control surface, note-processing chain, or modular effect that would be awkward as a linear mixer chain. Document every external input, output, exposed control, and sidechain requirement; an undocumented Patcher preset is difficult for another producer or agent to reuse safely.

#### 4.8.7 Automation and internal-controller graph

Internal controllers generate control data inside FL Studio. Publicly documented sources include Automation Clips, Control Surface, Event Editor data, Fruity Envelope Controller, Fruity Formula Controller, Fruity Keyboard Controller, Fruity Peak Controller, and X-Y/X-Y-Z controllers.

For every link, specify:

```text
Source:
Target:
Input range:
Output range:
Mapping formula:
Smoothing / attack / release:
When active:
Failure mode if the source is silent or absent:
```

A target parameter can be musically correct in isolation and still behave wrongly because the source range, mapping formula, or smoothing is wrong.

#### 4.8.8 Scripting surfaces

FL Studio exposes several distinct Python surfaces. Do not treat them as one general-purpose API:

- **Piano Roll scripting:** `.pyscript` files using the `flpianoroll` API to inspect, create, modify, or delete notes and markers in a score. Note properties publicly include number, time, length, pan, velocity, color group, filter cutoff/resonance offsets, pitch offset, slide, portamento, mute, and selection state.
- **MIDI controller scripting:** `device_*.py` scripts that translate bidirectional controller communication and call documented FL Studio functions for transport, channels, patterns, mixer, playlist, UI, and device feedback. This is primarily a controller-support surface, not a promise of unrestricted project generation.
- **VFX Script:** a Patcher module using Python, publicly documented through the `flvfx` API, to transform incoming note/event and automation data in real time and generate output controllers or voices.
- **Audio-editor scripting:** Python scripts for editors such as Edison, Convolver, and Slicex, stored as `.pyscript` files in the documented audio-scripts location.
- **Gopher:** Image-Line publicly describes Gopher as an experimental assistant that can answer from the manual, help create Piano Roll and VFX scripts, and control some FL Studio and plugin features. Do not infer a stable public agent API from that description; verify current official documentation before designing around it.

Agent rule: prefer documented scripting and interchange formats over GUI automation or binary project editing. A script is not verified until it has run in the target FL Studio version or its output has been independently checked.

#### 4.8.9 Audio engine behavior that is publicly documented

Image-Line's performance documentation supports this practical model:

- Real-time audio is prepared in chunks and sent to the audio device; if the CPU cannot keep up, the buffer underruns and playback crackles or stutters.
- Offline export is not bound by the same real-time deadline, so a project can export cleanly even when live playback underruns.
- Generator processing and mixer processing can be multithreaded.
- Independent channels, mixer paths, and Patcher branches parallelize better than one long serial dependency chain.
- Smart disable can stop processing inactive plugins, but some third-party plugins misbehave when disabled and re-enabled.
- Third-party plugins normally receive variable-sized processing chunks through the wrapper; fixed-size buffers are a compatibility fallback and can add delay.
- Automatic Plugin Delay Compensation uses reported plugin latency across instruments, effects, inter-track routing, multi-input/output plugins, and sidechains. Manual PDC can offset incorrect reports.
- PDC improves alignment but delays audible response; it does not make a high-latency recording chain feel instantaneous.

When diagnosing CPU or timing, identify whether the bottleneck is a serial plugin chain, one misbehaving plugin, buffer size, sample-rate conversion, time-stretch mode, oversampling, PDC, or a wrapper compatibility setting.

#### 4.8.10 Files, presets, and user data

Publicly documented file roles include:

- `.flp`: native FL Studio project file.
- `.zip`: zipped project package containing the project and used samples/presets.
- `.fst`: FL Studio state/preset file for channels, plugins, mixer tracks, and related saved states.
- `.fsc`: FL Studio score file.
- `.fpr`: humanize preset file.
- `.fnv`: envelope preset format used by multiple envelope editors; compatibility depends on the editor that created it.
- `.mid`: Standard MIDI File interchange.
- Project Bones export: a folder of reusable project components such as channel, effect, mixer, automation, and score states.
- User data folder: the default location for projects, recordings, presets, plugin database data, settings, scripts, backups, and other user-created material, kept outside the application installation.

For portability, archive the zipped project or project folder, referenced samples, plugin list with formats and versions, presets, MIDI/score exports, stems, and a rendered reference mix. A `.flp` alone is not a complete archive.

#### 4.8.11 Community-documented `.flp` binary structure

The `.flp` binary format is not presented here as an official stable interchange specification. Public community documentation describes the broad envelope as:

```text
FLhd header chunk
└─ format, channel count, PPQ

FLdt data chunk
└─ stream of typed events describing project, channels, patterns,
   playlist items, mixer state, automation, and plugin data
```

Community references describe event IDs whose ranges historically imply one-byte, two-byte, four-byte, or variable-length payloads, with later FL Studio versions adding extended-ID escapes and version-specific record layouts. Playlist item records, text encoding, automation data, and plugin-state blobs have changed across versions.

Therefore:

- Reading `.flp` files for analysis can be useful when the parser is tested against the exact version.
- Writing or surgically modifying `.flp` files is unsupported project surgery, not normal production automation.
- Never modify the only copy. Work on a duplicate, preserve the original hash, reopen the result in FL Studio, render or inspect it, and compare channels, patterns, playlist items, mixer routing, automation, and plugin states.
- Treat plugin-state payloads as opaque unless that plugin's format is separately documented.
- Prefer MIDI, Piano Roll scripts, VFX Script, Project Bones, presets, stems, or GUI-verified project saves when they can accomplish the task.
- Do not use binary inspection to bypass licensing, edition restrictions, trial limits, or copy protection.

#### 4.8.12 Agent implementation choices

Choose the least fragile representation that preserves the musical intent:

1. **Brief and arrangement map** for creative decisions.
2. **MIDI or score data** for portable notes.
3. **Piano Roll `.pyscript`** for repeatable note transformation inside FL Studio.
4. **VFX Script inside Patcher** for real-time note/control transformation.
5. **MIDI controller script** for hardware interaction.
6. **Presets, Project Bones, and documented channel/mixer maps** for reusable sound and routing.
7. **Rendered audio and stems** for committed sound.
8. **Direct `.flp` writing** only as a last resort, with version-specific tests and a verified backup.

An agent must state which representation it produced. A JSON pattern, MIDI file, Piano Roll script, Patcher preset, rendered WAV, and native `.flp` project are different deliverables and must not be conflated.

## 5. Setup and Project Architecture
### 5.1 Audio setup
Before production advice, confirm the basics when recording or latency matters:
- Audio driver selected.
- Input and output devices correct.
- Sample rate consistent across interface, project, and exported files.
- Buffer size low for recording and playing, higher for mixing.
- Monitoring path understood: direct monitoring, FL monitoring, or both.
- Headphone and speaker outputs not accidentally doubled.
- MIDI controller recognized.
- Controller clock, transport, and pad mapping tested.
Latency guidance:
- Recording and live playing: use the lowest stable buffer.
- Heavy mixing: raise the buffer before freezing everything.
- Crackles during playback: check CPU, buffer, sample rate, plugin oversampling,
and one misbehaving plugin before blaming the whole project.
- Delay compensation problems: check parallel paths, lookahead plugins,
external hardware, and sidechain timing.
### 5.2 Project folder architecture
Use one folder per song. Recommended structure:
```text
SongName/
  01_Project/
    SongName_v001.flp
    SongName_v002.flp
    SongName_v003_mix.flp
    SongName_v004_master.flp
  02_Audio/
    Recordings/
    Comps/
    Samples_Used/
    Stems/
    Renders/
  03_MIDI/
    Chords.mid
    Bass.mid
    Drums.mid
    Melody.mid
  04_References/
    Reference_Notes.md
  05_Exports/
    Mix/
    Master/
    Instrumental/
    Stems/
    Social/
  06_Documents/
    Lyrics.md
    Credits.md
    Clearance.md
    Mix_Notes.md
  07_Backup/
```
Keep the project data folder pointed at material the song actually needs. Do not scatter essential samples across downloads, desktop folders, temporary folders, and external drives without copies.
### 5.3 Naming system
Names should answer four questions:
- What is it?
- Where does it belong?
- What version is it?
- Is it safe to delete or replace?
Examples:
```text
DRM_Kick_01
DRM_Snare_Main
DRM_Hat_Closed_16ths
BASS_Sub_Root
BASS_Reese_Drop
CHD_Pad_Verse
MLD_Lead_Hook
VOX_Lead_Take03
VOX_Lead_Comp_v02
FX_Riser_8Bar
AUTO_Filter_Build
```
Pattern names:
```text
Intro_Drums_A
Verse_Chords_A
Pre_Drums_Build
Drop_Bass_A
Drop_Bass_B_Fill
Break_VocalChop
Outro_Strip
```
Mixer names:
```text
KICK
SNARE
DRUM BUS
BASS
MUSIC BUS
VOCAL
VOX FX
SYNTH BUS
FX BUS
MASTER
```
Avoid names such as `Pattern 37`, `Audio 12`, `Final final`, and `New`. They become expensive during revision, collaboration, and stem export.
### 5.4 Color system
Use color as a map, not as confetti. One workable system:
- Red: kick, impact, danger, clipping risk.
- Orange: snare, clap, percussion.
- Yellow: hats, shakers, high percussion.
- Green: bass and sub.
- Blue: chords, pads, keys.
- Purple: leads and arpeggios.
- Pink: vocals.
- Cyan: FX, risers, transitions.
- Gray: reference, muted, archived, or utility material.
Apply the same logic to channels, patterns, Playlist tracks, and mixer tracks when practical. Do not spend an hour coloring a sketch that may be deleted. Color once the part survives the first arrangement pass.
### 5.5 Templates
A good FL Studio template saves decisions, not clutter. Include:
- Named and colored mixer buses.
- Drum, bass, music, vocal, and FX buses.
- Sidechain routing ready to activate.
- Reverb and delay sends.
- A reference track routed so it does not pass through the master chain.
- Loudness and spectrum metering on the master or a monitor path.
- Common recording tracks.
- A muted click, count-in, or guide track when needed.
- Empty pattern groups for intro, verse, build, drop or chorus, break, outro.
- Export markers or arrangement notes.
Do not include:
- Twenty unused synths.
- A loud mastering chain that hides arrangement problems.
- Dozens of sample packs loaded into memory.
- Old automation that silently moves parameters.
- Plugins the user does not own.
Genre templates should contain routing, buses, naming, and starter patterns. They should not force every song into the same chord progression and drop.
### 5.6 Backup and versioning
Rules:
- Save a new version before destructive editing.
- Save a new version before replacing a lead vocal, bass sound, or drop.
- Save a new version before mastering.
- Keep at least one backup outside the main project folder.
- Use zipped project packages when sending a project to another machine.
- Render stems before a risky plugin, operating-system, or FL Studio upgrade.
- Name versions by date or sequence, not by emotion.
Version examples:
```text
SongName_2026-12-23_v001_sketch.flp
SongName_2026-12-23_v002_arrangement.flp
SongName_2026-12-24_v003_vocal-comp.flp
SongName_2026-12-24_v004_mix.flp
SongName_2026-12-25_v005_master.flp
```
### 5.7 Collaboration package
When sending a project to a collaborator, include:
- The `.flp` or zipped project package.
- Rendered reference mix.
- Stems if plugins or samples may be missing.
- MIDI for chords, bass, melody, and drums when arrangement may change.
- Tempo, key, time signature, and tuning reference.
- Lyrics and topline notes when vocals matter.
- Plugin list with versions when known.
- Sample list and clearance status.
- A short note stating what should change and what must not change.
Do not send only an `.flp` and assume the other machine has the same samples, plugins, fonts, controllers, and folder structure.
## 6. Detailed Operation Workflows
### 6.1 Browser workflow
The Browser is the project's supply room. Use it deliberately:
1. Pin or favorite folders used every session.
2. Separate drums, loops, vocals, instruments, FX, MIDI, and presets.
3. Audition samples in key and tempo when the Browser workflow allows it.
4. Drag audio to the Playlist, Channel Rack, Edison, Slicer, or Slicex
according to the job.
5. Rename or tag material that will be reused.
6. Copy essential samples into the song folder or project package before
collaboration or archival.

Browser discipline:
- Do not audition for an hour without a selection rule.
- Choose drum sounds as a family: kick, snare, hats, percussion, and room.
- Choose loops by rhythm and harmony, not only by genre label.
- Check whether a loop is already processed, limited, or stereo-widened.
- Check sample key, tempo, license, and whether the sample contains a melody
that will fight the song.
- Keep a shortlist folder for the current song.
Nebula picker workflow:
- Use Nebula when searching or auditioning material needs a faster visual or
contextual path than folder diving.
- Start from the musical job: kick, snare, vocal chop, bass one-shot, chord
loop, transition, or texture.
- Audition against the current groove, not in isolation.
- Shortlist three candidates, then choose by rhythm, tone, and mix space.
- If Nebula is unavailable in the user's version or edition, use Browser
search, favorites, and folder discipline as the fallback.
### 6.2 Channel Rack workflow
The Channel Rack is where sound sources live.

Build order for a typical electronic track:
1. Kick.
2. Snare or clap.
3. Closed hat.
4. Open hat or shaker.
5. Percussion.
6. Sub or bass instrument.
7. Chord instrument.
8. Lead or arpeggio.
9. Vocal or vocal chop channel.
10. FX channels.
For each channel, decide:
- Source type: sampler, synth, audio, MIDI out, or utility.
- Mixer assignment.
- Color and name.
- Mono or stereo role.
- Whether it should be layered.
- Whether it should be frozen or rendered later.
Channel Rack step sequencing is excellent for drums and simple triggers. Move to the Piano Roll when the part needs:
- Velocity shaping.
- Note length control.
- Swing or microtiming beyond step placement.
- Pitch movement.
- Chords.
- Slides.
- Complex repeats.
- Humanization.
Use channel groups or filters when the rack becomes large. Hide archived channels instead of deleting them during arrangement.

Split by Channel workflow:
- Use Split by Channel when one pattern contains several instruments that need
separate Playlist placement, muting, variation, or export control.
- After splitting, rename the resulting patterns immediately.
- Check that each channel still routes to the intended mixer track.
- Keep the original combined pattern muted or archived until the split version
is verified.
- Do not split every pattern by habit; split when arrangement control improves.
### 6.3 Piano Roll workflow
The Piano Roll is the main composition surface.

Before writing notes, set:
- Pattern length.
- Snap or grid size.
- Scale highlighting when useful.
- Ghost notes from related channels when harmony needs checking.
- Velocity and pan visibility when performance shaping matters.
- Note color or channel target when several parts share a pattern.
Core Piano Roll jobs:
- Write chords with intentional voicing and voice leading.
- Write basslines that respect kick placement and chord roots.
- Write melodies with rhythm, rests, repetition, and answer phrases.
- Program drums with velocity, ghost notes, flams, rolls, and fills.
- Create arpeggios with note length, octave movement, and accent patterns.
- Humanize timing and velocity without destroying genre precision.
- Use slides, portamento, pitch bends, and note properties where supported.
- Use Chord Stamp for fast chord placement, then edit voicing manually.
Chord Stamp workflow:
1. Choose key, scale, and chord quality.
2. Stamp a progression skeleton.
3. Delete notes that make every chord identical in shape.
4. Move one voice at a time for smooth voice leading.
5. Change inversions so the bassline has a path.
6. Add extensions only where the genre and melody support them.
7. Shorten or lengthen notes to create rhythm.
8. Check the top note of each chord; it becomes a hidden melody.
Do not accept stamped chords as finished harmony. Stamped chords are a sketch. Voicing, rhythm, register, and bass movement make them music.

Piano Roll quality checks:
- Notes do not overlap unintentionally.
- Bass notes do not fight kick transients without a plan.
- Melody notes leave room for vocal consonants.
- Chord extensions do not clash with the lead.
- Repeated notes have velocity or length variation when the genre needs life.
- Quantization matches the genre: tight for club music, looser for funk,
jazz, boom bap, and live-feeling rock.
### 6.4 Playlist workflow
The Playlist is the song's timeline.

Organize Playlist tracks by function:
```text
Markers / Sections
Drums
Percussion
Bass
Chords / Pads
Lead / Arp
Vocals
Vocal FX
Transitions / FX
Automation
Reference
Archive
```
Arrangement workflow:
1. Place section markers: intro, verse, pre, chorus or drop, break, bridge,
final chorus or drop, outro.
2. Place the core loop where the song's identity is clearest.
3. Build backward to the intro and forward to the outro.
4. Add variation every 4, 8, or 16 bars according to genre.
5. Add transitions before judging the drop or chorus.
6. Add automation after the section energy is basically right.
7. Mute one element at a time to check whether it earns its place.
8. Listen from the top without touching anything.
Playlist editing rules:
- Duplicate clips intentionally; do not create accidental variations.
- Make unique clips before editing a repeated section differently.
- Keep automation clips near the parameter's musical role.
- Use clip gain or channel volume for broad balance, automation for movement.
- Consolidate audio when many slices become hard to manage.
- Keep a reference track muted and routed outside the master processing.
- Archive rejected ideas below the arrangement or in a muted track group.
### 6.5 Mixer workflow
The Mixer is where audio becomes a record.

Mixer architecture example:
```text
KICK -> DRUM BUS -> MASTER
SNARE -> DRUM BUS -> MASTER
HATS -> DRUM BUS -> MASTER
PERC -> DRUM BUS -> MASTER
SUB -> BASS BUS -> MASTER
BASS -> BASS BUS -> MASTER
CHORDS -> MUSIC BUS -> MASTER
LEAD -> MUSIC BUS -> MASTER
VOCAL -> VOCAL BUS -> MASTER
VOX DELAY -> FX BUS -> MASTER
VOX REVERB -> FX BUS -> MASTER
REFERENCE -> monitor path, not master chain
```
With 25 FX slots in the 2026.2 baseline, the danger is not lack of processing. The danger is stacking processors without jobs. Use slots in a readable order:
1. Corrective EQ or filter.
2. Dynamics.
3. Saturation or distortion.
4. Tone EQ.
5. Modulation.
6. Delay or reverb when insert-based.
7. Width or utility.
8. Limiter or clipper when the role requires it.
9. Meter or analyzer when needed.
Send effects are usually better for shared reverb and delay. Insert effects are better when the effect is part of the sound itself.

Mixer checks:
- Gain stage each stage.
- Bypass with level matching.
- Check mono compatibility for bass, kick, snare, lead vocal, and main hook.
- Check low volume for balance.
- Check loud volume briefly for harshness and low-end excess.
- Check headphones, speakers, phone, car, or earbuds according to target.
- Name buses and sends so another engineer can read the project.
### 6.6 Automation workflow
Automation creation workflow:
1. Decide the musical job.
2. Choose the parameter.
3. Create or assign the automation clip.
4. Draw section-level movement first.
5. Add bar-level detail second.
6. Add note-level detail only when audible.
7. Bypass the automation to confirm it improves the track.
8. Rename the clip by job, such as `AUTO_Filter_Build` or
`AUTO_VoxDelay_Throws`.

Common automation moves:
- Low-pass filter opens during build.
- High-pass filter removes low energy before drop.
- Reverb send rises at phrase endings.
- Delay feedback increases on the last vocal word.
- Distortion drive rises in final chorus.
- Stereo width narrows in verse and widens in chorus.
- Sidechain depth increases when bass and kick collide.
- Volume rides keep vocal intelligibility without over-compression.
Automation failure modes:
- Every parameter moves all the time.
- Automation fights the mixer balance.
- Old automation from a copied clip changes the wrong section.
- Filter automation creates volume jumps that sound like mistakes.
- Reverb automation washes out consonants.
- Width automation destroys mono compatibility.
### 6.7 Recording workflow
Before recording:
1. Set tempo, key, section markers, and count-in.
2. Create a guide track: chords, drums, click, or rough vocal.
3. Set input gain with headroom.
4. Check headphone mix: singer must hear pitch reference and rhythm clearly.
5. Disable or reduce latency-heavy master processing.
6. Record a test phrase.
7. Check noise, room reflections, plosives, and clipping.
8. Record full takes before punching small fixes.
Recording rules:
- Record dry enough to mix later, but give the performer confidence reverb or
delay in the headphones when needed.
- Keep takes organized by section and take number.
- Do not delete a flawed take with one perfect phrase until comping is done.
- Record ad-libs, doubles, harmonies, shouts, and whispers as separate roles.
- For instruments, record DI and amp or processed signal when possible.
- For guitar and bass, check tuning, intonation, string noise, and timing
against the grid or drummer.
### 6.8 Comping workflow
Comping turns several takes into one performance.

Workflow:
1. Align takes to the same section.
2. Choose phrases by emotion first, pitch second, timing third, tone fourth.
3. Cut at breaths, consonants, or low-energy points.
4. Crossfade every edit.
5. Check for doubled breaths, chopped words, and room-tone jumps.
6. Consolidate the comp when edits are stable.
7. Keep the unconsolidated comp in an archived track or project version.
8. Tune and time-align after the comp is chosen, not before every take is
perfect.

A technically perfect comp can still feel dead. Keep breath, attack, vibrato, and small timing pushes when they carry emotion.
### 6.9 Edison workflow
Edison is the audio surgery room.

Use Edison for:
- Recording and trimming audio.
- Detecting regions and slicing.
- Denoising or cleaning short material when appropriate.
- Pitch and time experiments.
- Reversing, fading, normalizing, and editing one-shots.
- Preparing vocal chops.
- Extracting loops.
- Creating impulse-like hits, reverses, and transition material.
Edison discipline:
- Keep an untouched copy of important audio.
- Name regions before exporting slices.
- Check zero crossings or use fades to avoid clicks.
- Normalize only when the next process needs consistent level.
- Do not denoise so aggressively that consonants and room life disappear.
### 6.10 Newtime workflow
Newtime is for timing repair and rhythmic reshaping.

Use it for:
- Aligning vocal phrases.
- Tightening guitar, bass, piano, or drum recordings.
- Moving a snare, kick, or percussion hit into the groove.
- Creating deliberate rushed or dragged feels.
- Repairing a loop whose transients drift.
Workflow:
1. Identify the reference: grid, drums, bass, or lead vocal.
2. Mark warp points at clear transients or phrase starts.
3. Move the smallest number of points that solves the problem.
4. Listen for artifacts, doubled attacks, and unnatural sustain.
5. Compare against the original at matched level.
6. Consolidate or render when stable.
Do not quantize every human performance to the grid. Groove often lives in consistent deviation.
### 6.11 NewTone workflow
NewTone is for pitch editing and vocal correction.

Use it for:
- Correcting flat or sharp notes.
- Shaping vibrato.
- Creating harmony or doubling experiments.
- Repairing a single phrase without retuning the whole vocal.
- Preparing a tuned reference for a singer.
Workflow:
1. Comp first.
2. Correct timing problems that confuse pitch detection.
3. Edit phrase by phrase.
4. Preserve scoops, falls, breaths, and expressive pitch movement.
5. Use slower correction for natural singing.
6. Use faster correction for pop, trap, hyperpop, and electronic styles.
7. Check formants so the voice does not become chipmunk-like or unnaturally
dark.
### 6.12 Pitcher and PitchHiker workflow
Pitcher is useful for real-time or insert-based pitch correction and harmony experiments. PitchHiker is the 2026.2 All Plugins path for more designed pitch movement.

Use pitch tools for:
- Transparent correction.
- Hard-tuned pop, trap, and hyperpop vocals.
- Harmony generation.
- Pitch-drop or pitch-rise effects.
- Vocal chop melodies.
- Formant-shifted doubles.
- Robotic or synthetic vocal characters.
Decision rules:
- Natural singer-songwriter, gospel, jazz, and rock: correct lightly.
- Modern pop, R&B, trap, EDM topline: correction can be part of the sound.
- Hyperpop, digicore, scenecore, cutecore: pitch artifacts may be aesthetic.
- Choir and group vocals: tune the ensemble carefully; over-tuning removes
width and humanity.

If PitchHiker is unavailable, use NewTone for detailed edits, Pitcher for insert correction, Edison for offline experiments, or manual resampling in the Piano Roll and Playlist.
### 6.13 Sampling workflow
Sampling is composition with existing audio. Treat source, rhythm, harmony, rights, and transformation together.

Workflow:
1. Identify the source and clearance status.
2. Find tempo, key, meter, and loop point.
3. Decide the role: main loop, chord bed, drum break, vocal phrase, texture,
one-shot, or transition.
4. Chop by transient, chord change, lyric phrase, or bar.
5. Pitch, stretch, filter, reverse, or layer to fit the new track.
6. Add original drums, bass, harmony, or melody so the sample is not carrying
the entire song by default.
7. Document source, license, and transformation.
Sampling failure modes:
- Loop key fights the bassline.
- Loop tempo forces unnatural stretching.
- Sample already contains drums that clash with new drums.
- Vocal sample lyric conflicts with the song's message.
- Uncleared sample blocks release.
- The track becomes a karaoke version of the source.
### 6.14 Fruity Slicer and Slicex workflow
Use Fruity Slicer for fast break and loop slicing. Use Slicex when deeper slice control, regions, filtering, and performance mapping are needed.

Workflow:
1. Load the break or loop.
2. Detect or place slice markers at transients.
3. Remove silence and false slices.
4. Map slices to notes.
5. Play the slices in original order to verify groove.
6. Rearrange slices into a new rhythm.
7. Shape attack, decay, pitch, filter, and velocity per slice.
8. Layer one-shot kick, snare, and hats when the break lacks weight.
9. Render or consolidate when the pattern becomes stable.
Genre uses:
- Jungle and drum & bass: Amen and other breaks.
- Breakcore and hyperflip: extreme rearrangement.
- Boom bap: soul, jazz, and funk chops.
- UK garage: vocal and chord chops.
- Footwork: repeated vocal and drum fragments.
- J-core: anime, game, and rave sample collage.
### 6.15 DirectWave workflow
DirectWave is for multisampled instruments and playable sampled patches.

Use it for:
- Piano, strings, brass, choir, guitar, bass, and drum kits.
- Velocity-layered one-shots.
- Round-robin style variation when material allows.
- Turning a synth render into a playable instrument.
- Building genre kits from legal samples.
Workflow:
1. Collect samples by pitch and velocity.
2. Map root notes correctly.
3. Set key ranges and velocity ranges.
4. Tune each sample.
5. Shape amp envelope for the instrument role.
6. Add filter, modulation, and effects only after mapping is correct.
7. Save the patch with samples in a portable folder.
### 6.16 Stem separation workflow
Stem separation is a reconstruction tool, not magic multitrack recovery.

Use it for:
- Remixing when stems are unavailable.
- Studying arrangement balance.
- Extracting a vocal for a legal remix or mashup.
- Removing a vocal for a backing track.
- Rebuilding drums, bass, chords, or melody from separated references.
- Cleaning a demo before replaying parts.
Workflow:
1. Confirm rights and intended use.
2. Start with the cleanest source file available.
3. Choose 6-stem separation when All Plugins Edition is available.
4. Use the 4-stem workflow when that is the available path.
5. Listen to each stem for bleed, artifacts, phase damage, and missing
transients.
6. Decide which stems are usable as audio and which are only references.
7. Replay or resynthesize weak parts.
8. Align separated stems sample-accurately before layering.
9. Document source and separation method.
Quality warnings:
- Separated drums may lose transient punch.
- Separated bass may contain kick bleed.
- Separated vocals may contain reverb, delay, or harmony fragments.
- Separated instruments may pump or warble.
- A stem that sounds acceptable solo may fail in a dense mix.
### 6.17 Patcher workflow
Patcher is for modular instruments, effects, and macro-controlled chains.

Use Patcher for:
- Layered synths with one macro control.
- Multiband distortion.
- Parallel compression or saturation.
- Vocal chains with coordinated controls.
- Bass design with sub, body, and top layers.
- Drum processing with transient, body, and room paths.
- Performance instruments for live or studio control.
Patcher discipline:
- Name inputs, outputs, and macros.
- Keep gain staging visible.
- Avoid feedback loops unless the effect is intentional and controlled.
- Document what each macro does.
- Save presets with the project when collaborators may need them.
- Freeze or render CPU-heavy Patcher chains for mixing.
### 6.18 Plugin and sound-design workflow
Choose plugins by job:
- Oscillator and wavetable design.
- FM, additive, granular, physical modeling, or sampling.
- Filter character.
- Modulation depth and routing.
- Effects quality.
- CPU cost.
- Preset browser and macro control.
- License and portability.
Sound-design workflow:
1. Define the role: sub, bass, lead, pad, pluck, keys, FX, texture.
2. Choose waveform or sample source.
3. Set pitch range and mono/poly behavior.
4. Shape amp envelope.
5. Shape filter envelope.
6. Add modulation with a musical rate or envelope.
7. Add distortion, chorus, delay, or reverb as part of the identity.
8. Test in the mix, not only solo.
9. Save the preset with a descriptive name.
Preset rule: A preset is a starting point. Change octave, envelope, filter, modulation, effects, and layer balance until it serves the song.
### 6.19 MIDI and controller workflow
MIDI work includes keyboards, pads, knobs, faders, sustain pedals, pitch bend, modulation wheel, aftertouch, and external hardware.

Workflow:
1. Confirm device recognition.
2. Map transport and essential controls.
3. Test velocity curve.
4. Set pad layout for drums.
5. Map macros to the eight controls most likely to be performed.
6. Record automation as performance when movement should feel human.
7. Clean accidental controller data after recording.
Controller advice should name:
- Source control.
- Target parameter.
- Range.
- Smoothing or pickup behavior.
- Whether the mapping is project-specific or global.
### 6.20 Piano Roll Python scripting
FL Studio Piano Roll scripting uses `.pyscript` files and the `flpianoroll` module in supported workflows.

Use Piano Roll scripts for:
- Generating chord progressions.
- Creating arpeggios.
- Humanizing notes.
- Quantizing with custom strength.
- Transforming scales or modes.
- Generating drum patterns.
- Creating strums, rolls, and glissandi.
- Applying mathematical rhythm or melody rules.
Scripting rules:
- Back up the pattern or project before running a destructive script.
- Make scripts deterministic when repeatability matters.
- Expose seed, density, scale, octave, velocity range, and length as clear
parameters when possible.
- Test on a copied pattern first.
- Document what the script changes: notes, velocity, pan, pitch, length, or
selection.
- Do not claim a script was installed or executed unless it was.
Example script brief:
```text
Goal: Generate a 4-bar UK garage chord stab pattern.
Input: Existing chord notes in the Piano Roll.
Transform: Keep chord pitches, move stabs to syncopated 16th positions,
alternate velocity 70-110, shorten notes to 1-2 steps, avoid the kick steps.
Seed: 4217.
Output: Edited notes in a copied pattern named UKG_ChordStabs_v01.
```
### 6.21 MIDI scripting limits
MIDI scripting is for controller integration and performance behavior. It is not the same as full project automation.

Use MIDI scripting for:
- Custom controller pages.
- Pad modes.
- Knob and fader behavior.
- Transport and mixer control.
- LED feedback when supported.
- Performance macros.
Limits to state clearly:
- A MIDI script does not guarantee access to every FL Studio parameter.
- Controller behavior may differ by device, firmware, and FL Studio version.
- A script that works for one controller may not transfer to another.
- Project generation, audio rendering, and file management usually belong to
external automation or manual FL Studio work, not MIDI scripting alone.
### 6.22 Gopher and in-app assistance
If Gopher or another in-app assistant is available in the user's FL Studio environment, treat it as a local helper for discovery and workflow questions.

Use it for:
- Finding features.
- Explaining a panel or parameter.
- Suggesting a workflow inside the current project.
- Checking terminology.
Do not outsource final musical judgment to it. Verify feature availability, edition limits, and destructive actions before applying suggestions. If Gopher is unavailable, use official documentation, Browser search, plugin help, and this skill's workflows as the fallback.
### 6.23 Manual coverage map: interface, settings, and Browser

The official manual also covers interface and support areas that should not be guessed from production knowledge:

- **Main menu and toolbar:** File, Edit, Add, Patterns, View, Options, Tools, and Help menus; editable toolbar; title/hint, transport, CPU/memory, global snap, output, online, pattern, shortcut-icon, time, multilink-controller, main volume/pitch, and window-control panels.
- **Settings:** Setup Wizard, Audio Setup, ASIO and primary sound-driver setup, MIDI Settings, File Settings, General Settings, Theme, Project Information, Project General Settings, Debugging Information, Account Information, and About FL Studio.
- **Browser:** Plugin Database, Project Browser, Library tab, Sounds tab / FL Cloud, advanced folder behavior, favorites, search, preview, and drag-and-drop targets.
- **Support:** CPU optimization, badly behaving plugins, updating/upgrading, missing plugins/files, Lifetime Free Updates, editions/features, clean installation, offline help, copyright-cleared content, lost registration/login, pitch/tempo problems, reset settings, troubleshooting FAQ, monitor speakers, and glossary entries for cutoff/resonance, envelope, gate, and LFO.

When a question is about account, registration, installation, update, or clean-install procedure, verify the current official manual or support page instead of inventing steps. Do not ask the user to share registration codes, passwords, or account credentials in chat.

### 6.24 Loop Starter, Graph Editor, and Channel settings

- **Loop Starter:** Channel Rack mode that pulls genre-based loops and one-shots from FL Cloud. Use genre, key/scale, auto-tempo, dice randomization, per-channel dice, find-similar, lock, generate-steps, own-sample drop, and Send to Playlist. Check FL Cloud status and library access; do not assume every sample is available offline or under every subscription state. Verify loop points, root-note metadata, and BPM tags for user samples.
- **Graph Editor:** edits per-step/per-note event data such as velocity, pan, pitch, filter, resonance, and other channel events depending on context. Use it when Step Sequencer notes need expression without converting everything to Piano Roll first.
- **Swing controls:** global swing, per-channel swing mix, and truncate-swing-notes behavior. If swung notes overlap and cause portamento, cutoff, or missing notes, check truncation and note length before changing the groove.
- **Channel Settings:** Main, Sampler, Instrument, Miscellaneous, Automation Clip, Layer, and Plugin Window settings. Check declicking, time-stretch mode, root note, loop points, polyphony/mono behavior, portamento/slide behavior, arpeggiator/echo options where present, and mixer-track assignment before diagnosing a sound as a mixing problem.
- **Fruity Layer:** layers child channels so one played note triggers multiple instruments. Use it for stacked leads, piano/string layers, drum layers, and velocity/key-zone splits when the child instruments support the needed ranges.

### 6.25 Piano Roll tools

Use Piano Roll tools as composition operators, not as substitutes for musical judgment:

- **Arpeggiator Tool:** turns chords into arpeggio patterns; control direction, range, timing, and gate.
- **Articulator Tool:** adjusts note lengths/gaps for staccato, legato, and phrasing.
- **Chopper Tool:** slices long notes into rhythmic fragments.
- **Chord Progression Tool:** generates, analyzes, reworks, locks, swaps, inverts, voices, and extends chord progressions; can generate main notes and/or bass notes, keep/snap/replace existing notes, and analyze existing melody into accompaniment.
- **Claw Machine Tool:** creates chopped/transformed note or audio-like patterns depending on context; verify current manual behavior before giving exact steps.
- **Flam Tool:** adds flam/grace-note timing, especially for drums and percussive parts.
- **Flip Tool:** mirrors pitch or time patterns for variation.
- **Key Limiter Tool:** constrains notes to a key/scale or range.
- **LFO Tool:** applies periodic modulation to note properties or automation-like data.
- **Quantizer Tool:** snaps timing, pitch, or other note properties to a grid/template with strength controls.
- **Randomizer Tool:** generates or varies notes, velocity, pan, pitch, and other properties within limits.
- **Riff Machine:** generates riff-like patterns from settings and existing material; audition and edit rather than accepting output blindly.
- **Scale Level Tool:** scales velocity or other note levels.
- **Strum Tool:** offsets chord notes for guitar-like strums, harp glissandi, and humanized chord attacks.
- **MIDI Import Dialog:** controls how imported MIDI maps to channels, patterns, tempo, and note data.

### 6.26 Playlist Performance Mode

Performance Mode is a per-project clip-launching system, not ordinary linear Playlist playback:

- The **Performance Zone** is the Playlist area before the Start Marker. Only clips there can be triggered.
- Only **one clip per Playlist track** plays at a time; use more tracks for simultaneous parts.
- Track performance settings include press behavior such as retrigger, hold-and-stop, hold-and-motion, and latch; motion behavior such as stay, one-shot, march-and-wrap, march-and-stay, march-and-stop, random, and exclusive random.
- **Trigger sync** controls when a triggered clip starts; **Position sync** controls where inside the clip playback begins.
- Scenes can be formed by marker regions, clip groups, track groups, and sub-clips. Sub-clips can round-robin on repeated scene triggers.
- Record mode can capture triggered clips after the Start Marker for later arrangement/rendering.
- Prepare-for-performance macros can make destructive layout changes; save a copy first.
- For live use, test controller mapping, scene/+scene behavior, stop behavior, queueing, declicking, truncated-note settings, CPU load, and backup playback before performance.

### 6.27 Native instrument selection map

Choose native instruments by job, and verify edition availability before recommending one as required:

- **Drums/percussion:** FPC for pad kits, Drumaxx/Drumpad for modeled drums, BassDrum and Fruit Kick for kick synthesis, Fruity DrumSynth Live for live drum synthesis.
- **Sampling:** Channel Sampler for one-shots/loops, DirectWave for multisamples, Fruity Slicer/Fruity Slicer 2 and Slicex for sliced loops, Wave Traveller for scratch-style sample playback, SoundFont Player for SoundFonts, BeepMap for image-to-sound experiments.
- **Subtractive/analog-style:** 3x Osc, MiniSynth, Wasp/Wasp XT, Sawer, Transistor Bass for acid-style bass, BooBass for simple bass, FL Keys and FL Slayer for keyboard/guitar-style parts.
- **Additive/FM/physical/resynthesis:** Harmor, Harmless, Sytrus, Morphine, Ogun, Sakura, Toxic Biohazard, Poizone, Autogun, Kepler/Kepler Exo, Groove Machine Synth, SimSynth Live, Fruity DX10, Plucked!.
- **Preset/library:** FLEX for fast preset-based production; check pack licensing and whether presets can be redistributed.
- **Control/utility generators:** Control Surface, Dashboard, Fruity Envelope Controller, Fruity Keyboard Controller, Fruity Layer, MIDI Out, Fruity Voltage Controller, Speech Synthesizer, Fruity Dance, Fruity Video Player, FL Studio Mobile Rack.
- **Patcher VFX modules:** VFX Color Mapper, VFX Envelope, VFX Key Mapper, VFX Keyboard Splitter, VFX Level Scaler, VFX Sequencer, and VFX Script for note/event processing inside Patcher.

### 6.28 Native effect selection map

Choose effects by job and check edition/plugin availability:

- **EQ/filter:** Fruity Parametric EQ 2, Fruity 7 Band EQ, EQUO, Fruity Filter, Fruity Free Filter, Fruity Fast LP, Fruity Love Philter, Frequency Splitter.
- **Dynamics:** Fruity Compressor, Fruity Limiter, Fruity Multiband Compressor, Maximus, Pressure, Transient Processor, Fruity Soft Clipper, Soundgoodizer, Emphasis/Emphasizer.
- **Distortion/saturation:** Fruity Blood Overdrive, Fruity Fast Dist, Fruity WaveShaper, Hardcore, Distructor, Fruity Squeeze.
- **Delay/reverb/space:** Fruity Delay, Delay 2, Delay 3, Delay Bank, Multiband Delay, Fruity Reeverb, Reeverb 2, Fruity Convolver, LuxeVerb.
- **Modulation:** Fruity Chorus, Hyper Chorus, Vintage Chorus, Fruity Flanger, Flangus, Fruity Phaser, Vintage Phaser, Effector, Fruity Scratcher, Gross Beat for time/pitch/gate effects.
- **Stereo/pitch/frequency:** Fruity Stereo Enhancer, Stereo Shaper, Spreader, Fruity Center, Fruity Balance, PanOMatic, Pitcher, PitchHiker, Pitch Shifter, Frequency Shifter, Fruity Vocoder, Vocodex.
- **Utility/metering/control:** Fruity dB Meter, Wave Candy, Fruity Spectroman, Tuner, Fruity Big Clock, Fruity NoteBook/NoteBook 2, Fruity HTML Notebook, Fruity Mute 2, Fruity Send, Fruity Phase Inverter, Fruity Formula Controller, Fruity Peak Controller, Fruity X-Y Controller, Fruity X-Y-Z Controller, Transmitter, Transporter.
- **Visual:** ZGameEditor Visualizer and Fruity Video Player for video/visual work; render and codec-check separately from audio mastering.
- **Granular/slicing effects:** Fruity Granulizer, Edison tools, Newtime, NewTone, and Slicex when audio transformation is the job.

### 6.29 Edison tools and audio repair

Edison is both a wave editor and recorder. Use its tools by job:

- **Sample Properties:** root note, loop points, tempo, and metadata.
- **Amp Tool:** gain, normalize, fade, and amplitude shaping.
- **Blur Tool:** spectral/temporal smearing for pads and transitions.
- **Convolution / Reverb Tool:** impulse-response and convolution experiments.
- **Claw Machine Tool:** chopped/transformed audio patterns.
- **Drum Tool:** drum-oriented slicing/transformation.
- **Equalize Tool:** spectral EQ and cleanup.
- **Noise Removal Tool:** profile-based noise reduction; check artifacts on vocals and transients.
- **Script Tool:** Edison scripting for batch or custom audio processing.
- **Time Stretch / Pitch Shift Tool:** offline stretch/pitch decisions.
- **Tune Loop Tool:** loop tuning and pitch correction for sampled material.
- **Vocal Denoiser / Deverb:** vocal cleanup and reverb reduction where available; compare bypass at matched loudness and preserve consonants, breaths, and room character when they are musical.

### 6.30 Recording, controllers, and FL Studio as a plugin

- **Recording modes:** audio recording, note recording, note step entry, automation recording, loop recording, punch-style workflows, and Edison recording. Confirm input routing, monitoring latency, sample rate, buffer size, and file location before recording.
- **Controllers:** hardware controllers, touch controllers, FL Studio Remote, preconfigured USB/MIDI controllers, generic linking, multilink, internal controllers, mapping formulas, automation clips, automation event editor, LFO/scale-level tools, and MIDI scripting.
- **FL Studio as VST/AU plugin:** FL Studio can run inside another DAW as a VST instrument on Windows/macOS or AU on macOS, with host transport/tempo sync, MIDI control of channels/parameters, single-output or multi-output mixer routing where the host supports it, and Performance Mode pattern triggering through the performance MIDI channel. Leave an empty bar or use time offset when host/plugin timing requires it. Slide notes and per-note FL properties are not standard MIDI; sequence those parts inside FL Studio.
- **Installing VST/AU plugins:** use Plugin Manager, verify plugin format and bit depth, scan paths, favorite plugins in the Browser/Plugin Database, and test wrapper settings only when a plugin misbehaves.

### 6.31 File formats, import/export, and support boundaries

- **Project formats:** `.flp` project, zipped project package, Project Bones, state/score files, and backup/version files. A bare `.flp` does not guarantee embedded samples.
- **Import formats:** MIDI, audio, ReCycle loops, SoundFonts, sample/preset formats, and plugin presets where supported.
- **Export formats:** WAV, MP3, OGG, FLAC, M4A, MIDI, stems/split mixer tracks, loops, and project packages depending on version and settings.
- **Sample formats:** WAV and other supported audio, DrumSynth/SimSynth/Speech presets, and metadata-dependent loop/root-note information.
- **Support boundaries:** account, registration, payment, license transfer, clean installation, and offline-help steps must be verified from current official sources. Never ask for passwords, registration codes, payment details, or private account data in chat.

### 6.32 Operation audit additions: shortcuts, history, windows, and accessibility
- Custom shortcuts: when giving shortcut instructions, name the action first and the default key second; if the user remapped keys, follow their mapping. Do not assume macOS and Windows modifiers are identical.
- Undo/history: use undo for reversible edits, save a new version before destructive audio edits, plugin replacement, mass deletion, or project cleanup. If undo cannot restore external files, say so before acting.
- Macros and batch operations: before applying a macro, batch rename, batch export, or mass channel/mixer change, state scope, affected objects, backup path, and verification method.
- Window/layout: use detached windows, layout presets, scaling, theme/contrast, and multi-monitor placement as workflow tools, not decoration. For accessibility, increase scaling/contrast, reduce animation where possible, use keyboard navigation, and avoid colour-only instructions.
- Touch/pen/remote: FL Studio Mobile, IL Remote-style control, touch, and pen input are performance/control surfaces; verify latency, connection stability, and whether edits are recorded as automation, notes, or controller data.

### 6.33 Channel, note, and clip micro-operations
- Channel settings: check pitch, pan, volume, arpeggiator, delay/echo, keyboard range, velocity mapping, cut itself, cut group, monophonic/legato, portamento, slide notes, and mixer assignment before blaming the plugin.
- Cut itself/cut groups: use for hats, 808s, chops, and one-shots that must choke each other; document group numbers in the project map.
- Piano Roll note properties: velocity, pan, pitch, mod X/Y, release, slide, and per-note automation are composition data. When exporting MIDI, warn that FL-specific slide/per-note properties may not translate.
- Event Editor: use for dense parameter movement, pitch/modulation curves, and controller data that should follow pattern position rather than Playlist automation.
- Playlist clips: make unique before editing a repeated pattern/audio clip differently; consolidate/render when CPU, collaboration, or destructive editing requires commitment; keep the original pattern/clip muted or archived when reversibility matters.
- Ghost notes, scale highlighting, chord stamp/progression tools, strum/flam, quantize, groove templates, randomize, and humanize are sketch aids. Verify musical intent after applying them; do not let the tool flatten genre rhythm.

### 6.34 Mixer, routing, PDC, and wrapper deep checks
- Absolute Routing and sidechain routing: name source, destination, pre/post-fader behaviour, sidechain input, and whether the destination is audible, silent control, or parallel return.
- Plugin delay compensation: check reported latency, manual offset, parallel-path alignment, external hardware latency, and render-vs-realtime differences. Phase problems often come from parallel chains, not EQ.
- Fruity Wrapper checks: plugin format, bridged/native state, fixed-size buffers, threaded processing, Smart Disable, latency reporting, preset/state saving, and whether the plugin is generator, effect, or both.
- Mixer utility plugins: Fruity Balance, Fruity Send, Fruity Mute 2, Wave Candy, Fruity dB Meter, Fruity Spectroman, and Fruity Big Clock are workflow/measurement tools; use them for gain, routing, metering, and session control rather than tone chasing.
- Legacy/compatibility: ReWire and older plugin formats may be unavailable or unsupported in current systems. Verify current Image-Line documentation before promising compatibility.

### 6.35 Native plugin coverage checks
- Instruments often omitted from advice: FPC, Drumaxx, Drumpad, Sakura, Toxic Biohazard, Morphine, Ogun, Harmless, Harmor, Sytrus, FLEX, DirectWave, Slicex, Fruity Slicer, Edison, Newtime, NewTone, Pitcher, PitchHiker, Pressure, Gross Beat, Vocodex, Fruity Vocoder, ZGameEditor Visualizer, and Fruity LSD where available/edition-appropriate.
- Effects often omitted from advice: Fruity Parametric EQ 2, Fruity Limiter, Maximus, Fruity Multiband Compressor, Fruity Compressor, Fruity Soft Clipper, Fruity Waveshaper, Distructor, Hardcore, Fruity Blood Overdrive, Fruity Love Philter, Fruity Convolver, Fruity Delay 3, Fruity Delay Bank, Fruity Chorus, Fruity Flanger, Fruity Phaser, Fruity Stereo Enhancer/Shaper, Fruity Reeverb 2, Fruity Squeeze, and frequency-splitter workflows in Patcher.
- When recommending a native plugin, state edition availability, CPU cost, latency, whether it is generator/effect/editor, and a fallback if the user does not own it.

### 6.36 Internal-structure audit additions
- User data separation: program installation, user data, plugin database, Browser search folders, sample libraries, presets, project folders, and backup folders are different locations. Do not tell the user to delete or move them as if they were one folder.
- Plugin database and Browser: missing plugins/samples are often database/search-path problems, not project corruption. Verify scan paths, favourite/database entries, sample search folders, and exact file names before rebuilding a project.
- Project Bones and zipped projects: use them for collaboration/archival when samples, presets, and project data must travel together. A bare `.flp` is not a complete archive.
- Automation smoothing and control rate: internal controllers, automation clips, event data, and plugin parameter changes can produce zipper noise, overshoot, or timing offset. Smooth, quantize, or render when the movement must be exact.
- CPU/threading: generator load, mixer load, Patcher graph depth, bridged plugins, oversampling, linear-phase processing, and realtime monitoring affect dropout risk differently. Diagnose by disabling groups, not by guessing one plugin.
- `.flp` binary caution: community-documented event-stream structure is useful for recovery/forensics, but it is not a stable public API. Direct editing requires copy, hash, reopen, compare, and licence/edition-boundary respect.

### 6.37 Know-how and tricks audit additions
- Commitment trick: render a sound-design chain to audio, keep the MIDI/plugin chain archived, then chop/reverse/pitch the render. Commitment creates new material and reduces CPU.
- Silence trick: mute one element for 2–8 bars before a drop/chorus; contrast often beats adding another layer.
- Reference trick: level-match reference and mix, compare in mono, low volume, phone/laptop speaker, and headphones before changing EQ.
- Arrangement trick: duplicate the best 8 bars, remove half the elements, and use the subtraction version as intro/breakdown.
- Bass trick: write bass rhythm with kick gaps first, then choose timbre; if kick and bass both sustain, shorten one before sidechaining harder.
- Vocal trick: edit breaths, sibilance, and timing before tuning; tuning cannot fix arrangement masking.
- Drop trick: if the drop feels weak, check pre-drop contrast, kick/bass alignment, melody rhythm, and mono low end before adding loudness.
- Export trick: render a short test section, reopen it outside FL Studio, and check start offset, tail, silence, metadata, and loudness before full export.

### 6.38 Representative external plugins: overview, operation, internal structure, and tricks
External plugins change version, licensing, CPU cost, latency, preset format, and operating-system support faster than FL Studio itself. **If more detail is needed, search the web and verify against the developer's official manual, release notes, licence terms, and current system requirements before giving exact instructions.** Do not present remembered UI layouts, preset names, prices, or compatibility as current fact when the user's version may differ.

General external-plugin rules:
- State plugin name, developer, version if known, format (VST/VST3/CLAP/AU), licence/iLok/account requirement, CPU/latency risk, and FL Studio fallback.
- Internal structure means publicly documented signal flow, synthesis architecture, modulation routing, sample engine, oversampling, latency, and preset/state behaviour. Do not invent proprietary DSP details.
- Tricks must include trade-offs: CPU, latency, phase, aliasing, preset dependence, licence portability, and whether the result should be rendered/committed.
- When a plugin is unavailable, substitute by function: wavetable synth, subtractive synth, FM synth, sampler, EQ, dynamics, multiband compression, modulation/time shaper, reverb/delay, saturation, metering, or mastering chain.

#### Xfer Records Serum 1 & 2
- **Overview/operation:** Wavetable synthesizer widely used for EDM bass, leads, plucks, pads, and FX. Build from oscillators/wavetables, warp modes, filter, envelopes, LFOs, macros, noise/sub, and FX; drag modulation to targets and verify amount/range.
- **Internal structure:** Wavetable playback with interpolation/warp, unison, filter models, modulation matrix, effects chain, and preset state. Serum 2 expands architecture/features compared with Serum 1; verify exact version before naming new modules.
- **Tricks:** Use macro controls for drop movement; resample complex bass phrases in Edison; use noise oscillator for transient layer; keep sub separate/mono; render CPU-heavy unison patches. Avoid copying signature bass patches from reference tracks.

#### LennarDigital Sylenth1
- **Overview/operation:** Virtual-analog subtractive synth known for supersaws, trance/house leads, plucks, basses, and arps. Use oscillator detune, filter envelope, amp envelope, arpeggiator, chorus/delay/reverb cautiously.
- **Internal structure:** Two-part subtractive architecture with oscillators, filters, modulation, arpeggiator, and built-in FX. Its strength is immediate analog-style layering rather than deep wavetable editing.
- **Tricks:** Layer detuned saws with mono sub; high-pass side layers; use short pluck envelopes for melodic house/progressive; render old-project patches when compatibility/licence portability matters.

#### Roland Cloud ZENOLOGY
- **Overview/operation:** Roland ZEN-Core based synth/plugin for modern and legacy Roland-style sounds. Browse categories, edit tone partials, filter/amp/modulation, effects, and scene/tone structure according to current version.
- **Internal structure:** Sample/PCM and synth partial architecture under ZEN-Core, with tone-level effects and cloud/licence state. Verify subscription/licence and offline behaviour before promising portability.
- **Tricks:** Use for polished pop/house keys, pads, basses, and Roland-colour leads; render stems for collaboration; document preset name/version because cloud libraries can change.

#### Moog Minimoog Model D
- **Overview/operation:** Monophonic analog-style synth emulation/reference: oscillators, mixer, ladder filter, envelopes, glide, and performance controls. Best for bass, lead, and simple expressive lines.
- **Internal structure:** Three-oscillator subtractive path into ladder-style low-pass filter and amplifier envelope; monophonic behaviour is part of the sound.
- **Tricks:** Use filter envelope amount for bass bite; glide for lead expression; layer with sub sine; avoid forcing polyphonic chord duties onto a mono design.

#### Yamaha DX7
- **Overview/operation:** FM synthesis reference/emulation for electric piano, bells, basses, pads, and metallic/plucky tones. Edit operators, algorithms, ratios, levels, envelopes, feedback, and velocity sensitivity.
- **Internal structure:** Six-operator FM with algorithm routing; brightness comes from modulator level/envelope, not filter cutoff alone.
- **Tricks:** Use velocity-to-modulator level for expressive e-piano/bass; layer FM attack with analog/sampler body; document algorithm/operator settings when recreating sounds.

#### KORG Triton Extreme
- **Overview/operation:** Workstation/ROMpler-style sound source for piano, strings, brass, pads, drums, combis, and 2000s pop/dance production colour. Use programs/combis, arpeggiator, effects, and layering where available.
- **Internal structure:** PCM/sample-based program architecture with filters, envelopes, LFOs, insert/master effects, and combination layering. Verify plugin/hardware version and licence/sample rights.
- **Tricks:** Use combi layers as arrangement sketches, then replace or render parts; check preset/demo-song rights before commercial release; document program/combi names.

#### Native Instruments Kontakt
- **Overview/operation:** Sampler platform for orchestral, piano, drums, ethnic/world instruments, cinematic libraries, and scripted instruments. Load library/instrument, set MIDI channel, keyswitches, articulations, mic positions, purge/load samples, and route outputs.
- **Internal structure:** Sample zones/groups, velocity layers, round robins, scripting, effects, convolution, DFD streaming, and library-specific copy protection. CPU/RAM/disk behaviour depends on library design.
- **Tricks:** Purge unused samples, freeze/render heavy articulations, separate mic positions only when needed, use keyswitch maps in project notes, and archive library version/licence for recall.

#### Native Instruments Massive (original)
- **Overview/operation:** Wavetable synth historically important for dubstep, electro, complextro, and bass music. Use oscillators, wavetable position, filters, performer/stepper/LFO modulation, macros, and FX.
- **Internal structure:** Wavetable oscillators, modulation oscillators, filters, envelopes/LFOs/performer, insert/master FX, and macro control. Distinguish original Massive from Massive X.
- **Tricks:** Use performer for rhythmic bass movement; resample growls; keep sub separate; render legacy patches when opening old projects on new systems.

#### Cakewalk Z3TA+2
- **Overview/operation:** Waveshaping/wavetable synth for aggressive leads, basses, pads, arps, and EDM textures. Edit oscillators, waveshaping, filters, modulation matrix, arpeggiator, and FX.
- **Internal structure:** Multi-oscillator synthesis with waveshaping, filtering, modulation routing, and effects. Verify current availability/support because legacy plugin ecosystems change.
- **Tricks:** Use waveshaping for harmonic bite, then tame with EQ/saturation; render presets from old projects; avoid relying on unsupported plugin state for archives.

#### iZotope Ozone
- **Overview/operation:** Mastering suite for EQ, dynamics, imager, maximizer, exciter, spectral shaping, reference matching, and loudness/true-peak checks. Use modules in order, level-match bypass, and verify export targets.
- **Internal structure:** Modular mastering chain with analysis, assistive/AI features in some versions, oversampling/latency options, and codec/loudness metering. Verify version/module availability.
- **Tricks:** Use reference matching as a clue, not a command; check mono and codec preview; do not fix arrangement/balance problems only at mastering; save premaster and settings.

#### Xfer Records OTT
- **Overview/operation:** Multiband upward/downward compression effect known for EDM density, bass/lead glue, and aggressive brightness. Control depth, time, input/output gain, and band amount where available.
- **Internal structure:** Three-band dynamics with crossover and compression/expansion behaviour derived from multiband processing. It can raise noise/reverb tails and flatten transients.
- **Tricks:** Use low depth on buses, parallel OTT for density, automate depth into drops, and level-match before judging. Avoid putting OTT on everything by default.

#### FabFilter Pro-Q
- **Overview/operation:** Parametric EQ for surgical and musical EQ, dynamic EQ in later versions, mid/side, linear-phase modes, spectrum display, and precise band control. Choose phase mode and latency according to task.
- **Internal structure:** Digital filter bands with phase/latency trade-offs, dynamic processing in supported versions, stereo/mid-side routing, and analyser. Verify version for dynamic EQ and feature set.
- **Tricks:** Use dynamic bands for harshness/resonance, mid/side only with mono checks, linear phase for mastering/parallel caution, and level-match EQ boosts.

#### Cableguys ShaperBox
- **Overview/operation:** Modulation/time/volume/filter/pan/width/noise shaping suite for sidechain-like movement, gating, rhythmic FX, stereo motion, and creative transitions. Draw curves, set trigger/rate, mix, and band/split behaviour where available.
- **Internal structure:** Curve-based modulation applied to selected parameters, with host sync, trigger modes, multiband options in supported versions, and latency depending on module/settings.
- **Tricks:** Use volume shaping for clean sidechain, time shaping for stutters, filter/width shaping for builds, and render complex transitions when timing must be exact.

#### Other frequently used external plugins
- **Vital, Phase Plant, Pigments, Spire:** modern wavetable/subtractive/FM/granular synth alternatives; verify modulation, unison, CPU, and preset portability.
- **Nexus, Omnisphere, Keyscape, Arcade:** preset/sample-led production tools; check licence, expansion ownership, preset rights, and render/archive needs.
- **Valhalla reverbs/delays, Soundtoys, RC-20 Retro Color, HalfTime, Portal, Thermal:** space, saturation, lo-fi, time, and granular FX; watch latency, noise, stereo collapse, and over-processing.
- **soothe, Trackspacer, Gullfoss, TDR Nova, SPAN, Youlean Loudness Meter:** resonance control, frequency-dependent ducking, intelligent EQ, dynamic EQ, spectrum, and loudness metering; level-match and verify with ears.
- **Kickstart, LFO Tool, Gross Beat alternatives, VolumeShaper:** sidechain/volume shaping; choose curve, trigger, phase, and latency carefully.
- **Waves, UAD, Plugin Alliance, SSL/API/Neve-style channel strips:** console/EQ/compression colour and workflow; verify licence, DSP/native version, oversampling, and recall.
- **Splice/Loopcloud/sample managers:** discovery tools, not rights proof; verify licence for each sample/loop before release.

## 7. Composition System
### 7.1 Brief intake
A good track starts with a brief that is specific enough to build from and open enough to surprise.

Minimum brief:
```text
Working title:
Genre or hybrid:
Reference tracks:
Mood:
Tempo range:
Key or mode:
Vocal or instrumental:
Main hook idea:
Energy curve:
Must include:
Must avoid:
Release target:
Length target:
Rights constraints:
Deadline:
```
Ask only for missing facts that change the build. If the user gives a genre and a mood, start building. Do not delay production with a twenty-question interview.

Brief examples:
```text
Genre: Progressive house
Mood: sunrise, hopeful, cinematic
BPM: 124
Key: F# minor
Vocal: short female topline phrase, no full verse
Hook: piano motif answered by supersaw
Energy: slow build, late emotional peak
Avoid: trance supersaw wall, generic bigroom drop
```
```text
Genre: UK drill x Japanese techno pop
Mood: cold, cute, dangerous
BPM: 142 half-time feel
Key: D harmonic minor
Vocal: synthetic female lead, fast syllables
Hook: music-box arpeggio over sliding 808
Avoid: copying a known anime melody
```
### 7.2 Reference analysis without copying
References are for principles, not theft.

Analyze:
- Tempo and rhythmic feel.
- Drum pattern and swing.
- Bass role.
- Chord rhythm and harmonic color.
- Melody contour and phrase length.
- Vocal role and processing.
- Arrangement sections and energy curve.
- Sound palette.
- Mix balance, width, depth, and loudness character.
- What makes the track memorable.
Do not copy:
- Melody.
- Lyric.
- Distinctive bassline.
- Signature sample.
- Exact arrangement with new sounds.
- Artist's vocal identity.
- Protected artwork, title treatment, or branding.
Reference transformation method:
1. Name three principles to borrow.
2. Name three elements to change.
3. Change at least two of: rhythm, harmony, melody contour, bass role,
timbre, section order, vocal role, tempo feel.
4. Write the hook away from the reference.
5. Compare only for energy and clarity after the new hook exists.
### 7.3 Key, mode, and tempo decisions
Choose key by:
- Singer range.
- Bass weight on club or phone playback.
- Instrument register.
- Sample key.
- Genre convention.
- Emotional color.
- Whether the drop bass needs root notes in a powerful octave.
Choose tempo by:
- Genre center.
- Vocal syllable density.
- Drum pattern clarity.
- Dance function.
- Lyric intelligibility.
- Whether half-time or double-time feel is intended.
Tempo examples as starting points:
- Amapiano: around 110-115 BPM.
- Deep house: around 118-124 BPM.
- Progressive house: around 120-128 BPM.
- Tech house: around 122-130 BPM.
- UK garage: around 128-138 BPM.
- Bigroom house: around 126-132 BPM.
- Future bass: often 140-160 BPM with half-time drums.
- UK drill: around 138-145 BPM with half-time feel.
- Drum & bass: around 170-176 BPM.
- Hardstyle: around 145-160 BPM.
- Happy hardcore: around 160-180 BPM.
These are centers, not laws. A track outside the range needs a reason, not an apology.
### 7.4 Harmony system
Harmony should support melody, bass, and genre identity.

Chord progression workflow:
1. Choose tonal center and mode.
2. Write bass roots first.
3. Decide chord rhythm: whole-note pads, stabs, arpeggios, piano rhythm, or
guitar strum.
4. Voice chords in a register that leaves room for vocal and lead.
5. Add extensions according to genre: triads for festival clarity, 7ths and
9ths for R&B, lo-fi, city pop, and jazz-influenced styles.
6. Create tension before chorus or drop with dominant function, borrowed
chords, pedal bass, or rhythmic silence.
7. Resolve with melody and bass together.
Harmony checks:
- Top chord note does not create an accidental bad melody.
- Bassline does not merely double every chord root without rhythm.
- Extensions do not clash with vocal notes.
- Chord changes are audible at low volume.
- The progression still works when played on piano alone.
Common progression families:
- Pop lift: I-V-vi-IV and rotations.
- Emotional minor: i-VI-III-VII.
- Andalusian motion: i-VII-VI-V.
- Royal road style J-pop motion: IV-V-iii-vi and related forms.
- Gospel and soul motion: ii-V-I with extensions and passing chords.
- House loop: two-chord or four-chord vamp with rhythm carrying interest.
- Techno pressure: one-chord or pedal-based harmony with timbre movement.
- Trap darkness: minor tonic, flat VI, flat VII, and sparse chord hits.
Do not use a progression name as a substitute for voicing and rhythm.
### 7.5 Melody system
A melody needs contour, rhythm, repetition, and a reason to return.

Melody workflow:
1. Choose phrase length: 1, 2, 4, or 8 bars.
2. Choose rhythmic motif before filling every note.
3. Place the highest or most emotional note intentionally.
4. Use repetition with one changed ending.
5. Leave rests for drums, bass, or vocal breath.
6. Write an answer phrase.
7. Test the melody with a plain piano or sine-like sound.
8. Add octave doubling, harmony, or counter-melody only after the main line
works.

Melody failure modes:
- Every note is on the beat.
- Every bar has the same density.
- The melody copies the chord top notes without contour.
- The hook has no silence.
- The lead fights the vocal in the same register and rhythm.
- The drop lead is loud but not memorable.
### 7.6 Drum system
Drums define genre faster than almost any other element.

Drum design order:
1. Kick pattern and weight.
2. Snare, clap, rim, or backbeat placement.
3. Hat and shaker subdivision.
4. Percussion and ghost notes.
5. Fills and transitions.
6. Room, reverb, and stereo placement.
7. Bus compression, saturation, clipping, and limiting.
Drum questions:
- Is the groove four-on-the-floor, half-time, breakbeat, dembow, shuffle,
broken, or swung?
- Does the kick lead, support, or disappear?
- Is the snare a backbeat, a trap marker, a drill displacement, or a texture?
- Are hats straight, swung, triplet-based, or shuffled?
- Does percussion create forward motion or clutter?
- Are fills announcing sections or interrupting them?
Velocity rules:
- Accent structural hits.
- Lower ghost notes.
- Vary repeated hats.
- Humanize only where the genre rewards it.
- Keep club drums tight enough for DJ mixing and physical impact.
### 7.7 Bass system
Bass has three jobs that may conflict:
- Harmonic foundation.
- Rhythmic engine.
- Physical weight.
Choose the primary job per section.

Bass types:
- Sub sine: weight and root clarity.
- Reese: movement and aggression.
- Acid line: hypnotic filter motion.
- Donk or hard bass: metallic punch and bounce.
- 808: pitch, glide, and trap or drill weight.
- Log drum: amapiano melodic-rhythmic bass.
- Reese, growl, or tearout bass: dubstep and drum & bass sound design.
- Electric bass: funk, city pop, rock, disco, and R&B groove.
- Orchestral bass: cinematic weight and harmonic motion.
Bass checks:
- Mono compatibility in the sub region.
- Kick and bass do not mask each other without sidechain or arrangement space.
- Bass notes are audible on small speakers through harmonics when needed.
- Glide and portamento do not blur chord changes.
- Distortion adds harmonics without destroying sub clarity.
- Bass rhythm leaves holes for kick, snare, and vocal.
### 7.8 Arrangement and energy curve
Arrangement is controlled attention.

Section jobs:
- **Intro:** establish world, tempo, key, or motif.
- **Verse:** story, groove, restraint.
- **Pre-chorus or build:** increase tension and expectation.
- **Chorus or drop:** deliver the main promise.
- **Post-chorus:** repeatable hook, chant, or instrumental answer.
- **Breakdown:** contrast, intimacy, harmony, or vocal focus.
- **Bridge:** new perspective, key color, rhythm, or lyric turn.
- **Final chorus or drop:** payoff with variation.
- **Outro:** DJ exit, emotional landing, or loop point.
Energy tools:
- Add or remove drums.
- Change bass rhythm.
- Open or close filters.
- Raise melody register.
- Add harmony or choir.
- Increase harmonic rhythm.
- Add percussion subdivision.
- Use silence before impact.
- Shorten reverb for intimacy or lengthen it for scale.
- Change vocal density.
Energy failure modes:
- Everything is loud from bar one.
- Build adds noise but no musical tension.
- Drop repeats the intro with more volume.
- Breakdown lasts so long the song forgets its promise.
- Final chorus is identical to the first chorus.
- Outro ends because the producer ran out of ideas.
### 7.9 Transitions
Transitions connect sections and teach the listener what happens next.

Transition tools:
- Drum fill.
- Snare roll.
- Kick dropout.
- Riser.
- Downlifter.
- Reverse cymbal.
- Impact.
- Vocal chop pickup.
- Silence.
- Filter sweep.
- Pitch rise or fall.
- Delay throw.
- Reverb throw.
- Chord stab.
- Bass slide.
- Tempo or meter feint.
Transition rules:
- Prepare the ear before a major change.
- Do not use the same riser before every section.
- Let silence work; it is often stronger than noise.
- Match transition length to genre: short for pop and trap, longer for
progressive and festival forms.
- Check transitions at low volume; if the section change still reads, it is
musical rather than merely loud.
### 7.10 Vocal topline and lyric workflow
Vocal production begins before recording.

Topline workflow:
1. Decide vocal role: lead story, chant, hook phrase, rap verse, choir,
vocal chop, synthetic voice, or texture.
2. Write rhythm first when syllable density matters.
3. Write melody on neutral syllables.
4. Fit lyrics to stress patterns.
5. Check singability: range, breath, consonant clusters, vowel length.
6. Record a guide vocal.
7. Revise melody where the singer naturally changes it.
8. Write doubles, harmonies, ad-libs, and answers.
Lyric workflow:
- Hook phrase should be repeatable and emotionally clear.
- Verse lines should move the story or image forward.
- Pre-chorus should raise a question or tension.
- Chorus should answer, declare, or crystallize.
- Bridge should change perspective.
- Avoid forcing rhyme at the expense of meaning.
- Check sacred, cultural, or language-specific material with respect and
accuracy.

Synthetic voice workflow:
- Treat Vocaloid, UTAU, A.I.VOICE, and similar tools as instruments with
character, range, pronunciation, and cultural context.
- Write for the voice's strengths.
- Edit pitch curves, vibrato, consonant timing, breath, and dynamics.
- Do not classify a producer by a tool they reject.
- Check character and voicebank license before commercial release.
## 8. Automatic Generation and Agent Protocol
### 8.1 What "automatic" means here
Automatic generation means the assistant can design, specify, and when tools allow, create musical data. It does not mean pretending a finished record appeared from a prompt.

The assistant may produce:
- Production brief.
- Genre and hybrid plan.
- Arrangement map.
- Chord progression and voicing specification.
- Melody specification or MIDI.
- Drum pattern specification or MIDI.
- Bassline specification or MIDI.
- Arpeggio and counter-melody specification or MIDI.
- Channel Rack plan.
- Playlist track plan.
- Mixer routing map.
- Automation map.
- Sample and plugin shopping or selection list.
- Vocal recording and comping plan.
- Mix plan.
- Mastering plan.
- QA checklist.
- Export checklist.
- Python or `mido` code to generate MIDI files.
- Piano Roll `.pyscript` brief or code.
- JSON production specification.
The assistant must state which deliverables are text, code, MIDI, audio, or FL Studio project instructions.
### 8.2 Agent deliverable stack
For a full automatic production request, deliver in this order:
1. **Brief:** genre, mood, BPM, key, length, vocal role, references, avoids.
2. **Arrangement map:** sections, bars, energy, main elements.
3. **Harmony map:** chords, bass roots, extensions, voice-leading notes.
4. **Drum map:** kick, snare, hats, percussion, fills, swing.
5. **Bass map:** rhythm, pitch, glide, sound type, sidechain.
6. **Melody map:** hook contour, rhythm, register, answer phrase.
7. **Channel map:** Channel Rack sources and roles.
8. **Playlist map:** tracks, clips, sections, automation lanes.
9. **Mixer map:** routing, buses, sends, sidechains, insert jobs.
10. **Automation map:** parameter, section, movement, purpose. 11. **Sound selection:** samples, synths, presets, layers. 12. **Vocal plan:** recording, comping, tuning, effects. 13. **Mix plan:** balance, EQ, dynamics, width, depth, loudness. 14. **Master plan:** target format, ceiling, loudness range, versions. 15. **QA report:** musical, technical, rights, and export checks. 16. **Files:** only files actually created and verified.
### 8.3 Approval gates
Use approval gates for consequential or taste-defining decisions:
- **Gate 1, direction:** genre, BPM, key, mood, vocal role.
- **Gate 2, hook:** chord loop, melody, bass rhythm, drum groove.
- **Gate 3, arrangement:** section lengths and energy curve.
- **Gate 4, sound identity:** lead, bass, vocal processing, sample choice.
- **Gate 5, mix direction:** loud and aggressive, warm and intimate, wide and
cinematic, dry and club-focused.
- **Gate 6, release:** master loudness, versions, stems, credits, clearance.
Do not ask for approval after every note. Batch decisions at musical checkpoints. If the user says "just make it," choose defaults and document them.
### 8.4 Deterministic generation
When generating patterns with code or rules:
- Set a seed.
- Record the seed in the deliverable.
- Use the same seed to reproduce the same result.
- Change one parameter at a time when comparing variations.
- Save generated MIDI with seed and version in the filename.
Example:
```text
seed: 20261223
genre: melodic_house
bpm: 122
key: A minor
bars: 8
density: 0.62
swing: 0.08
variation: B
```
Determinism helps collaboration, revision, and QA. Randomness without a seed is difficult to reproduce or debug.
### 8.5 Step-grid notation
Use step-grid notation when MIDI files are not being delivered.

Legend:
```text
X = accented hit
x = normal hit
g = ghost hit
. = rest
- = sustain
/ = slide or glide into next note
```
Example 16-step drum pattern:
```text
Steps:  1 e + a 2 e + a 3 e + a 4 e + a
Kick:   X . . . . . x . X . . . . . x .
Snare:  . . . . X . . . . . . . X . . g
Hat:    x . x . x . x x x . x . x . x .
Open:   . . . . . . . x . . . . . . . x
```
Example bass rhythm:
```text
Chord:  Am        F         C         G
Bass:   A . A .   F . F /   C . C .   G . B .
```
Step grids must state:
- BPM.
- Time signature.
- Steps per bar.
- Swing or shuffle amount.
- Velocity accents when important.
- Whether the pattern is one bar, two bars, four bars, or eight bars.
### 8.6 MIDI specification format
When specifying MIDI in text, include:
```text
Track: Bass
Channel: 1
Bars: 1-4
Key: A minor
Notes:
  Bar 1 beat 1.00: A1, length 0.45 beats, velocity 112
  Bar 1 beat 1.75: A1, length 0.20 beats, velocity 84
  Bar 1 beat 2.50: C2, length 0.30 beats, velocity 96
```

For drums, name the drum role instead of relying only on MIDI note numbers. Different drum maps assign different notes.
### 8.7 JSON production schema example
Use JSON when another agent, script, or tool needs structured data.
```json
{
  "project": {
    "title": "Sunrise Signal",
    "genre": ["progressive_house", "melodic_house"],
    "bpm": 124,
    "key": "F# minor",
    "time_signature": "4/4",
    "length_bars": 96,
    "seed": 20261223
  },
  "arrangement": [
    {
      "section": "intro",
      "bars": [1, 16],
      "energy": 0.35,
      "elements": ["pad", "piano_motif", "soft_kick", "shaker"]
    },
    {
      "section": "build",
      "bars": [17, 32],
      "energy": 0.62,
      "elements": ["drums", "bass", "arp", "vocal_phrase", "riser"]
    },
    {
      "section": "drop",
      "bars": [33, 48],
      "energy": 0.92,
      "elements": ["full_drums", "rolling_bass", "lead_hook", "chords"]
    }
  ],
  "harmony": {
    "progression": ["F#m", "D", "A", "E"],
    "chord_rhythm": "half_notes_with_syncopated_top_voice",
    "extensions": ["add9", "maj7", "sus2"]
  },
  "channels": [
    {
      "name": "DRM_Kick_Main",
      "role": "kick",
      "source": "sample",
      "mixer_track": "KICK",
      "color": "red"
    },
    {
      "name": "BASS_Rolling",
      "role": "bass",
      "source": "synth",
      "mixer_track": "BASS",
      "color": "green"
    }
  ],
  "mixer": {
    "buses": ["DRUM BUS", "BASS BUS", "MUSIC BUS", "VOCAL BUS", "FX BUS"],
    "sends": ["VOX REVERB", "VOX DELAY", "SYNTH REVERB"],
    "sidechains": [
      {
        "source": "KICK",
        "target": "BASS BUS",
        "purpose": "kick clarity"
      }
    ]
  },
  "automation": [
    {
      "parameter": "Lead filter cutoff",
      "section": "build",
      "movement": "closed_to_open",
      "purpose": "tension"
    }
  ],
  "qa": {
    "mono_check": true,
    "loudness_target": "streaming_and_club_versions",
    "rights_check": "samples_and_vocal_license_required"
  }
}
```

JSON must be valid if presented as machine-readable. Do not hide comments inside JSON. Put explanations outside the code block.
### 8.8 Python and mido generation guidance
Use Python with `mido` when the user wants actual MIDI files generated by code.

Generation rules:
- Create separate MIDI tracks for drums, bass, chords, melody, arp, and FX
triggers when practical.
- Set tempo meta messages.
- Set time signature meta messages.
- Use ticks per beat consistently.
- Convert beats to ticks explicitly.
- Clamp velocity to 1-127.
- Avoid overlapping notes on the same pitch unless the instrument handles it.
- Write note-off events for every note-on.
- Save with descriptive filenames.
- Verify the file exists and report its path, size, track count, and duration
or bar count when possible.

Minimal pattern:
```python
import mido
from mido import MidiFile, MidiTrack, Message, MetaMessage

TICKS_PER_BEAT = 480
BPM = 124

def beats_to_ticks(beats):
    return int(round(beats * TICKS_PER_BEAT))

mid = MidiFile(ticks_per_beat=TICKS_PER_BEAT)
track = MidiTrack()
mid.tracks.append(track)
track.append(MetaMessage("set_tempo", tempo=mido.bpm2tempo(BPM), time=0))
track.append(MetaMessage("time_signature", numerator=4, denominator=4, time=0))
# Example: A minor bass roots, one note per bar.
notes = [45, 41, 48, 43]  # A2, F2, C3, G2 in MIDI numbers
for note in notes:
    track.append(Message("note_on", note=note, velocity=104, time=0))
    track.append(Message("note_off", note=note, velocity=0,
                         time=beats_to_ticks(3.8)))
    track.append(Message("note_on", note=note, velocity=0,
                         time=beats_to_ticks(0.2)))

mid.save("bass_progression.mid")
```

Production code should be clearer than a minimal example. Use functions for tracks, notes, drums, chords, and humanization. Use a seed for random variation.
### 8.9 FLP and audio creation honesty
The assistant may:
- Write instructions for building an `.flp`.
- Generate MIDI files with code.
- Generate JSON, CSV, Markdown, or Python scripts.
- Render audio when tools and source material actually allow it.
- Analyze audio or MIDI files provided by the user.
The assistant must not:
- Claim an `.flp` exists when only instructions were written.
- Claim audio was rendered when only a plan was produced.
- Claim a mix was heard when no audio was analyzed.
- Claim stems were separated when only a workflow was described.
- Claim a master meets loudness targets without measurement.
Use precise verbs:
- "Specified" for text plans.
- "Generated" for files actually created.
- "Rendered" for audio actually exported.
- "Measured" for loudness, peak, spectrum, or timing values actually checked.
- "Recommended" for creative choices.
### 8.10 Rights and sample clearance
Before release, check:
- Sample source and license.
- Loop and one-shot terms.
- Vocal sample and topline ownership.
- Synthetic voice and character license.
- Plugin preset terms when relevant.
- Cover song mechanical rights.
- Remix permission.
- Featured artist agreement.
- Producer split and publishing split.
- Master ownership.
- AI-generated material disclosure rules for the target platform or label.
- Traditional, sacred, or cultural material permissions and context.
Document clearance in the project folder. A track is not release-ready if a central sample, vocal, melody, or voicebank has unknown rights.
## 9. Genre Selection and Hybridization Method
### 9.1 Genre identity test
A genre is not only BPM. Test six layers:
1. **Rhythm:** drum pattern, swing, subdivision, backbeat.
2. **Bass:** role, timbre, rhythm, pitch behavior.
3. **Harmony:** chord color, progression, harmonic rhythm.
4. **Melody and vocal:** phrase shape, register, language, processing.
5. **Timbre:** signature sounds and production texture.
6. **Arrangement and culture:** section form, dance function, scene context,
visual or lyrical world.

If only the BPM matches, the genre claim is weak. If rhythm, bass, and arrangement match, the claim becomes credible.
### 9.2 Genre card use
The genre atlas in this skill contains 186 genre cards and related references. Use cards in this order:
1. Identify parent family.
2. Read status label: established, regional, internet microgenre, hybrid,
artist-type, provisional, medium/culture, platform scene, or production method.
3. Copy the rhythmic skeleton.
4. Choose bass role.
5. Choose harmony and melody behavior.
6. Choose signature sounds.
7. Build arrangement energy.
8. Apply FL Studio recipe.
9. Apply mixing priorities.
10. Avoid listed common mistakes. 11. Hybridize only after the base genre is recognizable.
### 9.3 Hybridization formula
A strong hybrid has a hierarchy.

Use this formula:
```text
Primary genre: rhythm + arrangement + dance function
Secondary genre: harmony + timbre + vocal role
Accent genre: one signature sound or transition language
```

Examples:
```text
Primary: UK garage rhythm and bass
Secondary: Japanese techno pop melody and synthetic vocal
Accent: Jersey club kick bounce in the post-chorus
```
```text
Primary: Progressive house arrangement
Secondary: Gospel harmony and choir
Accent: Future bass chord-stack drop in final chorus
```
```text
Primary: UK drill drums and 808 slides
Secondary: Kaiwai kyoku synthetic voices and cryptic world-building
Accent: Breakcore fill before final hook
```

Avoid equal-weight hybrids where every genre cancels the others. One genre should drive, one should color, one should surprise.
### 9.4 Regional and cultural care
Regional genres carry language, dance, religion, class, migration, and local media history. Treat them as living cultures, not preset names.

Rules:
- Learn the rhythm from practitioners and primary sources.
- Use language accurately or work with a fluent collaborator.
- Do not imitate sacred or ceremonial material as decoration.
- Credit influences honestly.
- Avoid costume-like use of traditional instruments.
- Distinguish diaspora, local, and internet versions of a genre.
- Note when a label is provisional, contested, or platform-driven.
### 9.5 Artist-type styles
Some labels describe an artist's signature more than a genre. Examples include type beats, producer-style labels, and scene shorthand.

When the user asks for an artist-type style:
- Extract principles: tempo, drum pattern, sound palette, harmony, vocal
processing, arrangement.
- Do not copy melody, lyric, sample, or signature phrase.
- Name the result as "inspired by the production principles" rather than a
clone.
- Suggest an original twist that makes the track belong to the user.
### 9.6 Unknown or uncovered genre research protocol

If a requested genre, subgenre, regional style, artist-type style, or production method is **not covered by the 186 cards**, is unfamiliar, has an ambiguous or contested name, or may have changed since this skill was checked, **research how it is made before giving production instructions or generating music**. Do not improvise a definition from the name, BPM, or a neighbouring genre and present it as established fact.

Research in this order:

1. **Identify the label.** Check spelling variants, native-language names, aliases, parent genres, neighbouring genres, and whether the label means an established genre, regional tradition, internet microgenre, aesthetic, medium/culture, platform scene, artist-type style, or provisional tag.
2. **Use primary and practitioner sources first.** Prefer official documentation, artist/producer interviews, label and scene sources, practitioners from the culture, reputable music journalism, and production tutorials that show the actual pattern or session. Treat anonymous genre lists, AI-generated pages, and sample-pack marketing as leads, not proof.
3. **Analyse several reference tracks.** When lawful access is available, compare multiple representative tracks rather than copying one song. Extract tempo range, metre, swing, kick/snare/hat placement, percussion, bass role and sound, harmony, melody, vocal role, signature timbres, arrangement, energy curve, mix traits, and visual/lyrical context.
4. **Separate evidence from inference.** Label each conclusion as verified, reported, inferred from references, or uncertain. If sources disagree, preserve the disagreement and explain which scene, period, or region each definition belongs to.
5. **Convert research into a temporary genre card.** Use the same fields as the atlas: status/neighbours, BPM/feel, drums, bass, harmony/melody/vocal, signature/arrangement, FL build, mix priorities, and avoid/hybridize. Mark provisional values as starting points.
6. **Prototype before committing.** Build a short FL Studio loop or section, compare it with references at matched loudness, and revise the drum grammar, bass role, and arrangement before adding surface sounds.
7. **Report sources and limits.** Tell the user what was researched, which sources or references support the recipe, what remains uncertain, and whether the result is a faithful genre attempt, a hybrid, or only an inspired-by interpretation.
8. **Update the skill only with authorization.** If the user wants the new genre retained, add or revise its card in this skill, keep the genre count and index consistent, and record the research date and sources. Do not silently rewrite established cards from one new example.

If research tools or reference access are unavailable, say so plainly, ask for reference tracks or a description, and label any interim recipe as unverified. Never claim to have researched a genre when no research was actually performed.

### 9.7 User-specified avoidance and essence-only protocol

No genre is avoided by default in this portable skill. If the current user explicitly names genres, sounds, themes, or production methods to avoid, apply that boundary only to that user's work:

1. **Exact request:** Do not produce or give a recipe for the avoided item as itself, including under aliases, spelling variants, type-beat names, or hybrid labels.
2. **Essence-only alternative:** When useful, offer to transfer only a limited essence into an allowed neighbouring form. Name and structure the result as the allowed form, and omit the avoided item's defining full system.
3. **Classification:** Brief historical or neighbouring-genre distinctions may be answered without turning them into a production recipe.
4. **Scope:** Do not generalize one user's avoidance list to other users, and do not preserve it in this skill unless the user explicitly asks to edit the skill.
5. **Override:** Only the same user's explicit later instruction changes their boundary. Vague requests for more energy, darkness, speed, or euphoria are not overrides.

## 10. Project QA
### 10.1 Musical QA
Check:
- Hook is memorable without the full mix.
- Verse, chorus or drop, and breakdown have distinct jobs.
- Bassline supports harmony and groove.
- Drums match genre identity.
- Melody leaves room for vocal.
- Chords do not clash with lead or vocal extensions.
- Transitions prepare section changes.
- Repetition has variation.
- Ending feels intentional.
- Track works at low volume.
### 10.2 Technical QA
Check:
- No unintended clipping.
- Master ceiling respected.
- Mono compatibility checked.
- Phase problems investigated.
- CPU load stable.
- Missing samples and plugins resolved.
- Automation does not jump unintentionally.
- Sidechains trigger from the correct source.
- Reverb and delay tails are not cut off.
- Export start and end points are correct.
- File names, metadata, and version numbers are correct.
### 10.3 Mix QA
Check:
- Kick and bass relationship.
- Snare or clap presence.
- Vocal intelligibility.
- Harshness in upper mids.
- Mud in low mids.
- Stereo width without mono collapse.
- Reverb depth without washing out rhythm.
- Delay repeats do not fight lyrics.
- Drop or chorus feels bigger than verse for musical reasons, not only
loudness.
- Reference comparison is level-matched.
### 10.4 Rights QA
Check:
- Samples cleared or replaced.
- Loops licensed for the intended release.
- Vocal and voicebank licenses documented.
- Cover, remix, or interpolation rights handled.
- Credits and splits written.
- AI or synthetic voice disclosure prepared when required.
- Artwork and title do not infringe another release.
### 10.5 Export QA
Before delivery, verify:
- Correct mix or master version.
- Correct sample rate and bit depth.
- Correct loudness and true-peak ceiling for target.
- Instrumental, clean, explicit, radio, club, and stem versions separated.
- Stems start at the same point.
- Stems are labeled clearly.
- No reference track accidentally included.
- No muted archive track accidentally exported.
- File plays from beginning to end.
- Metadata matches release information.
### 10.6 Final assistant report format
When completing a production task, report:
```text
Done:
- What was specified, generated, rendered, or checked.
Files:
- Exact paths for files actually created.
Verified:
- Checks actually performed.
Not verified:
- Anything that still needs listening, licensing, or user approval.
Next:
- The single most useful next production step.
```

Do not pad the report with generic praise. Accuracy is part of production quality.

## 11. Genre Atlas

This atlas contains **186 genre, regional-style, internet-microgenre, medium/culture, and production-overlay cards**. A card is a production recipe, not a claim that every example of the label sounds identical. BPM ranges are starting points. Status labels distinguish established genres from regional forms, provisional internet labels, artist-type styles, platform scenes, media/cultures, and overlays.

When generating or assisting, select one primary card, at most two secondary cards, and one overlay if needed. Preserve the primary card's drum grammar, bass role, and arrangement energy before borrowing surface sounds from another genre. If two cards conflict, decide which one controls rhythm, which controls harmony, and which controls timbre; write that decision into the production brief.

### User-specified boundaries

- Preserve exact BPM, pronunciation, lyrics, structure, genre filters, and avoidance rules the current user specifies. Do not widen a filter merely to increase track count or apparent completeness.
- Apply identity labels only as the user states them; do not classify a producer by a tool, medium, fandom, or genre unless they accept that label.
- Treat sacred, traditional, regional, and subcultural material with context and respect. When a thematic filter is specified, keep both the theme and the requested musical form intact.
- Prefer executable FL Studio steps, concrete pattern data, and verified file outputs over generic advice.

### EDM organization map: Mainstage / Underground Club / Internet / Ethnic

Use this map to choose production scale before choosing surface sounds. A genre can appear in more than one zone; the primary zone is the default production context, and secondary zones are valid branches.

#### Mainstage
Festival, arena, radio, streaming-hit, and large-crowd EDM. Prioritize immediate hook, clear build/drop, vocal or chant, wide supersaws, loud but controlled low end, and simple emotional readability.

- Melodic House, Progressive House (festival branch), Bigroom House, Bigroom Techno, Electro House, Complextro, Future Rave, Hardstyle, Euphoric Hardstyle, Rawstyle, Happy Hardcore, Handz Up, Eurodance, Dance-Pop, EDM K-Pop, Christian EDM / CEDM, Future Bass, Melodic Dubstep / Color Bass, EDM Trap, Dubstep (festival/brostep branch), Drum & Bass (dancefloor branch), Trance, Psytrance / Fullon (festival branch), Techcore, Melbourne Bounce, Future Bounce, Slap House / Brazilian Bass, Bass House (festival branch), Skrill Techno / Skrill House (festival branch).

#### Underground Club
Club, warehouse, DJ-set, label, and scene-led dance music. Prioritize groove, DJ transitions, loop evolution, bass pressure, percussion detail, restraint, and long-form energy control.

- Warehouse House / Earliest Chicago House, Piano House / Italo House, Jackin House, Tech House, Deep House, Afro House, Organic House, Soulful House / Garage House, Latin House, Lo-Fi House / Outsider House, French House, Nu-Disco / Funky House, Detroit Techno, Minimal Techno / Deep Tech, Dub Techno, Hardgroove, Schranz, Peak-Time / Driving Techno, Raw / Deep / Hypnotic Techno, Industrial Techno / EBM, Melodic Techno, Progressive House (Monstercat Silk / deep-progressive branch), Acid House / Acid Techno, Electro, Breakbeat / Big Beat, UK Garage, Speed Garage, UK Bass / Bassline, UK Funky, Future Garage, Jungle, Drum & Bass (liquid/neuro/halftime branches), 140 / Deep Dubstep, Footwork / Juke, Jersey Club, Baltimore Club, Ghetto House / Juke, Amapiano, Gqom, Kuduro, Guaracha, Baile Funk / Montagem, Funkot, Dangdut, Vinahouse branches, Hardtechno, Hardcore / Gabber, Frenchcore, Terrorcore / Speedcore, Uptempo Hardcore, Breakbeat Hardcore / Rave, Makina, Skrill Techno / Skrill House (club branch).

#### Internet
Platform, doujin, meme, creator-video, SoundCloud, YouTube, TikTok, BMS, Vocaloid, and microgenre-led EDM. Prioritize identity, edit culture, recognizable motifs, short-form impact, community rules, and rights/context checks.

- AI Slop EDM, Future Bass, Kawaii Future Bass, Kawaii Future Bounce, Future Bounce, Hyperpop, Digicore, Hyperflip / Dariacore, Glitchcore, Scenecore, Cutecore, Sigilkore / HexD / Krushclub, Pluggnb, Discoplug, SoundCloud Trap, Distorted Trap, Emotional Trap, Rage, Drift Phonk, Brazilian Phonk, Japanese Funk, Jedag Jedag, Chinese Vinahouse, Rally House, Nightcore / Sped Up, Vaporwave, Future Funk, Denpa, Vocaloid, 界隈曲, Touhou Style, J-Core, Anison, Idol Song, Japanese Techno Pop, Electronic Rock (doujin/internet branch), Chiptune / Bitpop, IDM / Glitch, Breakcore, NCS-style Melodic House, Monstercat-style genre-crossing EDM.

#### Ethnic
Regional, traditional, folk, sacred, and culturally rooted dance music, or EDM built from a specific place's rhythm, scale, instrument, language, or dance practice. Prioritize named source culture, correct rhythm/scale/instrument role, language and pronunciation, sample rights, and respectful context. Do not use "ethnic" as a generic exotic flavour, costume, or preset-pack label.

- Afro House, Afrobeats, Amapiano, Gqom, Kwaito, Singeli, Kuduro, Arabic Mahraganat, Latin House, Reggaeton / Dembow, Dancehall, Baile Funk / Montagem, Guaracha, Cumbia / Digital Cumbia, Salsa / Bachata / Merengue, Moombahton, Dangdut, Funkot, Jedag Jedag, Chinese Vinahouse, Vinahouse branches, Budots, Folk House, Organic House (folk/regional branch), Electro Swing, Japanese Funk (historical/Wamono branch), Touhou Style (Japanese doujin branch), Denpa, Anison, Idol Song, J-Pop, K-Pop, EDM K-Pop, Christian EDM / CEDM (sacred-theme branch), Gospel / Worship / CCM.

Decision rule:
- If the user asks for festival, arena, mainstage, hands-up, anthem, or crowd drop, start in **Mainstage**.
- If the user asks for club, warehouse, DJ set, underground, deep, hypnotic, groove, or label-specific club sound, start in **Underground Club**.
- If the user asks for internet, meme, doujin, Vocaloid, SoundCloud, TikTok, creator-video, microgenre, or edit-culture sound, start in **Internet**.
- If the user asks for ethnic, regional, traditional, folk, sacred, cultural, or place-specific dance music, start in **Ethnic** and name the specific culture/region before producing.
- If a genre spans zones, name the branch explicitly, for example Progressive House (festival) vs Progressive House (Monstercat Silk / deep-progressive), or Bass House (festival) vs Bass House (underground club).

### Disco family map

Use these distinctions before generating or classifying a disco-family track:

- **1970s Disco:** live rhythm section, electric bass, strings, horns, wah guitar, extended 12-inch arrangement.
- **Italo Disco:** Italian/European machine disco, sequenced octave bass, synth arpeggios and leads, song form. ABBA is mainly Eurodisco/pop ancestry; Rick Astley is mainly SAW dance-pop/Hi-NRG adjacency.
- **French Disco / Space Disco:** 1970s French orchestral/cosmic disco associated with Cerrone and Space. Daft Punk belongs primarily to the later French House/French Touch branch that filters and loops disco material.
- **Eurobeat:** faster Italian/Japanese-market descendant of Italo Disco and Hi-NRG, with octave bass, synth-brass sabi riff, verse/bridge/chorus form, and aliases such as Dave Rodgers and Max Coveri.
- **Nu-Disco:** modern reconstruction of disco/boogie/Italo grammar with house drums, clean low end, sidechain, synth or live funk bass, strings, and guitar stabs. Lenno is a direct reference; Madeon is an adjacent electro-pop/nu-disco reference rather than a one-genre definition.
- **French House:** not identical to historical French Disco; it is the 1990s French Touch house method built from filtered disco/funk loops.

### Genre index

1. Warehouse House / Earliest Chicago House
2. Piano House / Italo House
3. Jackin House
4. Melodic House
5. Progressive House
6. Tech House
7. Deep House
8. Afro House
9. Electro House
10. Bass House
11. Slap House / Brazilian Bass
12. French House
13. Complextro
14. Organic House
15. 1970s Disco
16. Italo Disco
17. French Disco / Space Disco
18. Nu-Disco / Funky House
19. Indie Dance / Dark Disco
20. Electro Swing
21. Detroit Techno
22. Acid House / Acid Techno
23. Minimal Techno / Deep Tech
24. Dub Techno
25. Hardgroove
26. Schranz
27. Melodic Techno
28. Bigroom Techno
29. Hardtechno
30. Future Rave
31. Bigroom House
32. Rally House
33. Melbourne Bounce
34. Future Bounce
35. Kawaii Future Bounce
36. Future House (Bass)
37. Chinese Vinahouse
38. Discoplug
39. UK Garage
40. Future Garage
41. Soulful House / Garage House
42. Latin House
43. Tropical House
44. Lo-Fi House / Outsider House
45. Peak-Time / Driving Techno
46. Raw / Deep / Hypnotic Techno
47. Industrial Techno / EBM
48. Electroclash
49. Hi-NRG
50. Eurodisco
51. Boogie / Post-Disco
52. Future Funk
53. Trance
54. Psytrance / Fullon
55. Hitech / Hitech Fullon
56. UK Bass / Bassline
57. Grime
58. Dubstep
59. Melodic Dubstep / Color Bass
60. Riddim
61. EDM Trap
62. Drum & Bass
63. Jungle
64. Breakbeat / Big Beat
65. Glitch Hop
66. Midtempo Bass
67. Jersey Club
68. Baltimore Club
69. Ballroom / Vogue
70. Footwork / Juke
71. Deconstructed Club
72. Hardstyle
73. Happy Hardcore
74. Gabber
75. Frenchcore
76. Makina
77. UK Hardcore / Freeform
78. J-Core
79. Hard Bass / Donk
80. Handz Up
81. Eurodance
82. Eurobeat
83. Synthwave
84. Electro / Electrofunk
85. IDM / Glitch
86. Ambient / Downtempo
87. Trip Hop
88. Wave / Hardwave / Witch House
89. Bubblegum Bass / PC Music
90. Speed Garage
91. UK Funky
92. 140 / Deep Dubstep
93. Neurofunk
94. Liquid Drum & Bass
95. Jump-Up Drum & Bass
96. Halftime Drum & Bass
97. Breakbeat Hardcore / Rave
98. Rawstyle
99. Euphoric Hardstyle
100. Uptempo Hardcore
101. Terrorcore / Speedcore
102. Techcore
103. Atlanta Trap / Mainstream Trap
104. Boombap
105. Jazz Rap
106. Lo-Fi HipHop
107. Cloud Rap
108. Rage
109. Distorted Trap
110. Emotional Trap
111. SoundCloud Trap
112. Pluggnb
113. Sigilkore / HexD / Krushclub
114. Scenecore
115. Hyperpop
116. Digicore
117. Hyperflip / Dariacore
118. Glitchcore
119. AI Slop EDM
120. Original Phonk / Memphis Rap
121. Drift Phonk
122. Brazilian Phonk
123. Japanese Funk
124. G-Funk
125. Crunk / Bounce
126. Chopped and Screwed
127. Latin Trap
128. UK Drill
129. Future Bass
130. Kawaii Future Bass
131. Folk House
132. Christian EDM / CEDM
133. Gospel / Worship / CCM
134. K-Pop
135. EDM K-Pop
136. J-Pop
137. Japanese Techno Pop
138. Chicago Drill
139. New York / Brooklyn Drill
140. Detroit Trap
141. Plugg
142. Jerk
143. Dance-Pop
144. Synthpop / Electropop
145. Indie Pop / Bedroom Pop
146. Afrobeats
147. Amapiano
148. Gqom
149. Arabic Mahraganat
150. Dangdut
151. Funkot
152. Jedag Jedag
153. Moombahton
154. Reggaeton / Dembow
155. Dancehall
156. Baile Funk / Montagem
157. Guaracha
158. Kuduro
159. Budots
160. Mandopop / Guofeng
161. Punjabi Pop / Bhangra EDM
162. Bollywood / Filmi EDM
163. Reggae / Dub
164. Vocaloid
165. Denpa
166. Kaiwai Kyoku
167. Cutecore
168. Vaporwave
169. City Pop
170. Electronic Rock
171. Chiptune / Bitpop
172. Cinematic / Hybrid Score
173. Contemporary R&B / Alternative R&B
174. Neo-Soul / Funk
175. Nightcore / Sped Up
176. Breakcore
177. Anison
178. Idol Song
179. Shibuya-kei / Akishibu-kei
180. Kwaito
181. Singeli
182. Cumbia / Digital Cumbia
183. Salsa / Bachata / Merengue
184. Jazz Fusion / Acid Jazz
185. Touhou Style
186. Skrill Techno / Skrill House

## 11A. House, Techno, Bounce, and UK Garage Cards

### Warehouse House / Earliest Chicago House
- **Status/neighbours:** Historical foundation / earliest house practice; neighbours Chicago House, Garage House, Disco, Soulful House, Jackin House. “Warehouse” names the formative Chicago club context associated with Frankie Knuckles, not a modern preset category.
- **BPM/feel:** Start at 118–125 BPM; long, communal, DJ-led four-on-the-floor built from disco continuity rather than festival drops.
- **Drums:** TR-808/909-style kick on every beat, clap or snare on 2 and 4, offbeat open hats, restrained percussion; layer machine drums under disco-like loops or recreate the effect with chopped, extended breaks.
- **Bass:** Simple synth or electric-style bassline, often octave movement or a short repeating figure; keep it elastic and subordinate to the groove.
- **Harmony/melody/vocal:** Disco, soul, funk, and gospel harmony; piano or organ stabs, strings, repeated vocal phrases, chants, and diva fragments. Repetition is functional dancefloor architecture.
- **Signature/arrangement:** Extended intro and outro, long instrumental passages, gradual additions/subtractions, breakdowns that reset the room, and no obligatory EDM riser/drop cycle.
- **FL build:** Build 16–32-bar Playlist blocks from Channel Rack drum patterns and sliced disco-style loops in Slicex or Playlist audio clips; extend breaks by repeating clean 2–4-bar sections, automate EQ/filter throws, and keep a ghost-kick sidechain subtle or absent.
- **Mix priorities:** Kick and bass warmth, mono-compatible low end, vocal/piano presence, room-like glue, and dynamics that survive long DJ mixing; avoid modern loudness-maximized supersaw density.
- **Avoid/hybridize:** Avoid calling any generic old-school house loop “Warehouse” without the disco-edit, long-form, communal-club logic; hybridize with Deep House harmony or Jackin swing while preserving extended DJ function.

### Piano House / Italo House
- **Status/neighbours:** Established historical house family; neighbours Italo House, Chicago House, Garage House, Eurodance, Handz Up, Progressive House. The label emphasizes the piano hook; Italo House names the Italian late-1980s/early-1990s formation.
- **BPM/feel:** Start at 118–128 BPM; bright, euphoric, straight four-on-the-floor with the piano riff as the main event.
- **Drums:** Clean 909-style kick, clap on 2 and 4, eighth-note closed hats, offbeat open hats, tambourine and light disco percussion; drums support rather than cover the piano.
- **Bass:** Octave-jumping synth bass, root on the beat and octave on the offbeat, bright enough in the low mids to answer the piano.
- **Harmony/melody/vocal:** Korg M1-style bright piano chord stabs, rolling syncopated riffs, major-key or uplifting minor progressions, strings, organ, and soulful/gospel diva vocals or sampled hooks.
- **Signature/arrangement:** Piano enters early, disappears for a vocal or string breakdown, then returns as the hands-in-the-air payoff; 8/16-bar phrases and DJ-friendly edges.
- **FL build:** Program piano voicings in Piano Roll with short gates and velocity accents, layer a bright sampled/digital piano with a softer piano body, write octave bass as a separate Channel Rack pattern, and automate reverb throws only at phrase ends.
- **Mix priorities:** Piano intelligibility in the presence range, vocal above the riff, controlled piano low-mid buildup, tight kick/bass octave interlock, and bright but not brittle top end.
- **Avoid/hybridize:** Avoid generic sad piano over a house beat; the riff must be rhythmic and hook-like. Hybridize with French House filtering, Eurodance vocals, or modern Melodic House while keeping the piano central. Clear sampled diva/disco material before release.

### Jackin House
- **Status/neighbours:** Established house subgenre / Chicago-rooted club style; neighbours Chicago House, Funky House, Tech House, Ghetto House, Disco House. The name comes from “jacking,” the physical Chicago club dance and groove attitude.
- **BPM/feel:** Start at 124–130 BPM; raw, swung, sample-flavoured, groove-first house built to make the floor bounce.
- **Drums:** Four-on-the-floor drum-machine kick, loud clap/snare, heavily shuffled hats and percussion, ghost hits, and short fills; swing the hats, claps, and bass more than the kick.
- **Bass:** Big, funky, rubbery bassline with hops, gaps, octave movement, and swung note placement; the bass is a lead rhythmic voice.
- **Harmony/melody/vocal:** Short chopped samples from disco, funk, soul, jazz, hip-hop, or R&B; organ/piano stabs and repeated vocal snippets rather than full song verses.
- **Signature/arrangement:** Groove arrives early, changes mainly by muting and reintroducing parts, breakdowns are short, and the sampled riff or vocal chop repeats as a chant.
- **FL build:** Chop samples in Slicex or Edison, trigger slices from Piano Roll, apply Channel Rack swing or manual micro-shifts to hats/claps/bass, and use Playlist mute automation for arrangement; keep kick timing firm.
- **Mix priorities:** Kick/clap impact, bass funk, sample chop clarity, controlled swing transients, and rough sampler character without muddy low mids.
- **Avoid/hybridize:** Avoid polished Tech House minimalism with no sample swagger or swing; hybridize with Tech House low end, French House filtering, or Piano House stabs while preserving the jack. Clear samples before commercial release.

### Melodic House
- **Status/neighbours:** Established melodic club family / production umbrella; neighbours Progressive House, Folk House, Tropical House, Deep House, Future Bass, Electro House, Dance-Pop, Melodic Techno. Reference branches include Avicii, Zedd, Porter Robinson, Tobu, Itro, Steerner, BUNT., Laszlo, NIKO LEVENDI, VAVO, and label ecosystems such as NCS and Monstercat; these are not all the same subgenre, so choose a branch before producing.
- **BPM/feel:** Start around 118–130 BPM, commonly 124–128; four-on-the-floor, emotional, singable, bright, and drop-led. Slower folk/tropical branches may sit near 110–124 BPM, while festival/electro branches push harder at 126–130 BPM.
- **Drums:** Clean punchy kick, layered clap/snare on beats 2 and 4, offbeat open hats, 16th closed hats, shakers, tambourine, and crash/impact accents. Avicii/Tobu/Itro branches favour open, sunny drums; Zedd/Porter branches add electro or future-bass drum detail; BUNT. branches may use folk/organic percussion.
- **Bass:** Sidechained sub following chord roots, mid-bass pluck, octave bass, or warm rolling bass. Keep bass melodic and supportive; the chord progression and topline carry identity more than bass aggression.
- **Harmony/melody/vocal:** Major or bright minor progressions, piano/guitar toplines, supersaw/pluck chords, vocal chops, whistling/folk motifs, string pads, and memorable drop melody. Avicii branch: folk/country/pop songwriting over house groove. Zedd branch: precise electro-pop harmony, polished vocal, clockwork synth detail. Porter Robinson branch: emotional synth-pop/future-bass colour, nostalgic leads, and expressive chord voicing. Tobu/Itro/Steerner/Laszlo/NIKO LEVENDI branches: NCS-style bright melodic house, clean piano/pluck leads, simple uplifting progressions, and creator-video-friendly drops. BUNT. branch: folk-house, acoustic instruments, stomp/clap energy, and communal vocal hooks. VAVO branch: pop-house/dance-pop crossover with vocal-first arrangement.
- **Signature/arrangement:** Intro groove or piano motif, verse/topline, pre-drop lift, melodic drop, breakdown, second drop with variation. NCS element: immediate hook, clean structure, copyright-aware creator use, bright master, and drop melody readable on laptop speakers. Monstercat element: stronger artist identity, polished sound design, genre-crossing drops, and album/EP-level cohesion; Monstercat Silk element is softer, deeper, and more progressive/organic than mainline festival melodic house.
- **FL build:** Write chord progression and drop melody first in Piano Roll; build kick/clap/hats in Channel Rack; layer piano, pluck, supersaw, guitar/folk elements, vocal chop, and sub; automate filter, reverb send, sidechain amount, and white-noise lift; arrange intro/verse/build/drop/breakdown/second drop in Playlist; compare against one chosen branch reference, not all references at once.
- **Mix priorities:** Kick/clap clarity, sidechain breathing, drop melody intelligibility, vocal presence, bright but not harsh supersaws, controlled reverb, and translation to streaming/video playback. Keep low end clean enough for creators, clubs, and headphones.
- **Avoid/hybridize:** Avoid copying Avicii, Zedd, Porter Robinson, Tobu, Itro, Steerner, BUNT., Laszlo, NIKO LEVENDI, VAVO, NCS, or Monstercat melodies, drops, logos, or release identity. Avoid generic four-chord festival template with no branch choice. Hybridize with Folk House, Tropical House, Future Bass, Dance-Pop, or Progressive House by naming the branch and keeping the melodic drop readable.
### Progressive House
- **Status/neighbours:** Established house family with at least two major modern branches: **Monstercat Silk / deep-progressive style** and **festival progressive house**. Neighbours Melodic House, Melodic Techno, Deep House, Organic House, Electro House, Bigroom House. Reference points include deadmau5 and Shingo Nakamura for the Silk/deep-progressive side, and Martin Garrix for the festival side; do not treat them as one identical sound.
- **BPM/feel:** Start around 120–128 BPM. Silk/deep-progressive branch: 120–124 BPM, hypnotic, spacious, gradual, and journey-like. Festival branch: 126–130 BPM, bigger builds, hands-up drops, and mainstage energy.
- **Drums:** Four-on-the-floor kick, offbeat hats, layered claps, and long percussion evolution. Silk branch uses softer kick, detailed hats/shakers, subtle toms, and restrained impacts. Festival branch uses harder kick, big clap stacks, snare builds, crashes, and drop impacts.
- **Bass:** Rolling offbeat bass, deep sub, pluck bass, or sidechained mid-bass. Silk branch: warm, round, hypnotic bass that locks with kick and pads. Festival branch: louder sidechained bass/sub supporting supersaw chords and drop melody.
- **Harmony/melody/vocal:** Long chord progressions, arpeggios, piano motifs, atmospheric pads, pluck sequences, and gradual melodic revelation. Silk/deadmau5/Shingo Nakamura branch: minor-key depth, elegant piano/arp, spacious reverb, slow harmonic movement, and emotional restraint. Festival/Martin Garrix branch: anthemic supersaw chords, simple memorable drop melody, vocal topline or chant, and major/minor uplift designed for crowd response.
- **Signature/arrangement:** Silk branch: DJ-friendly intro, layered groove, breakdown with piano/arp/pads, subtle climax, long outro; change is gradual and textural. Festival branch: intro, verse/vocal, build, drop, breakdown, second build, bigger final drop; change is sectional and dramatic. State the branch before arranging because build length, drop size, and mix density differ.
- **FL build:** For Silk branch, loop 8–16 bars, add/remove layers in Playlist, automate filters/reverb/delay, and keep transitions long. For festival branch, write drop chords/melody first, build risers/snare rolls/impacts, sidechain supersaws to kick, and arrange clear build/drop sections. In both branches, map kick, bass, chords, arp, vocal, and FX to separate Mixer tracks.
- **Mix priorities:** Silk branch: depth, stereo width, reverb tails, bass warmth, and fatigue-free listening. Festival branch: kick/drop impact, supersaw width, vocal intelligibility, loudness, and mono-compatible drop energy.
- **Avoid/hybridize:** Avoid calling every melodic four-on-the-floor track Progressive House. Avoid mixing Silk restraint with festival drop expectations without naming the hybrid. Hybridize with Melodic House for song/drop clarity, Melodic Techno for darker drive, Organic House for acoustic texture, or Bigroom House only when festival scale is intended.
### Tech House
- **Status/neighbours:** Established genre; neighbours House, Deep Tech, Bass House, UK Garage, Afro House.
- **BPM/feel:** Start at 122–130 BPM; funky, loop-led club groove built for DJs and dancers.
- **Drums:** Tight kick, snappy clap, shuffled hats, congas/shakers, short percussive fills; swing the 16ths lightly while keeping kick and clap firm.
- **Bass:** Short, rubbery, syncopated bassline is the hook; use octave hops, muted notes, and call-and-response gaps.
- **Harmony/melody/vocal:** Minimal chords, stab hits, chopped vocal phrases, siren or rave stabs in moderation; repetition matters more than harmonic travel.
- **Signature/arrangement:** Groove establishes quickly, breakdown strips to bass/vocal, drop returns with added percussion or a new bass variation.
- **FL build:** Channel Rack swing or Piano Roll micro-shifts for hats/percussion; write bass in Piano Roll with short gates and velocity accents; use Gross Beat or Fruity Balance only for tasteful gating; automate a high-pass before drops.
- **Mix priorities:** Kick/bass interlock, dry punchy mids, vocal chop presence, mono-compatible low end; keep reverb short so the groove stays close.
- **Avoid/hybridize:** Avoid overlong melodic breakdowns and generic EDM risers; hybridize with Afro House percussion, UK Garage shuffle, or Bass House weight while preserving loop funk.

### Deep House
- **Status/neighbours:** Established genre; neighbours Chicago House, Soulful House, Melodic House, Organic House.
- **BPM/feel:** Start at 115–125 BPM; deep, soulful, late-night four-on-the-floor with space between elements.
- **Drums:** Soft deep kick, brushed hats, rim or clap, shaker, subtle swing; percussion breathes rather than drives.
- **Bass:** Round sub or electric-bass-like line, often syncopated and melodic; leave rests so chords can bloom.
- **Harmony/melody/vocal:** Jazzy 7th/9th/11th chords, Rhodes, warm pads, muted guitar, soulful vocal fragments or full singing.
- **Signature/arrangement:** Slow reveal, chord loop as identity, breakdowns are intimate, peaks add Rhodes, strings, or vocal rather than noise.
- **FL build:** Use Piano Roll chord voicings with humanized velocity/timing; sample or synthesize Rhodes in FLEX/Harmor; Playlist automation for low-pass warmth; sidechain pads gently so the kick remains felt, not pumping hard.
- **Mix priorities:** Warm low mids without mud, silky top end, vocal closeness, stereo Rhodes/pads with mono sub; preserve dynamics.
- **Avoid/hybridize:** Avoid peak-time kick hardness and overbright supersaws; hybridize with Soulful House vocals, Organic House instruments, or Melodic House hooks.

### Afro House
- **Status/neighbours:** Established genre; neighbours Deep House, Amapiano, Afrobeat, Organic House, Tribal House.
- **BPM/feel:** Start at 118–125 BPM; four-on-the-floor carried by layered African-inspired percussion and call-and-response.
- **Drums:** Deep kick, shakers, congas, djembes, rim clicks, log-like percussion, offbeat hats; interlocking patterns matter more than a huge snare.
- **Bass:** Warm, rolling sub or melodic bassline with syncopation; sometimes log-drum-like tones, but do not confuse the whole genre with Amapiano.
- **Harmony/melody/vocal:** Pentatonic or modal motifs, marimba/kalimba-like plucks, chant or soulful vocal phrases, spacious pads.
- **Signature/arrangement:** Percussion builds in layers, breakdown centres chant/pluck, drop returns with full rhythmic conversation.
- **FL build:** Separate Channel Rack patterns for shaker, conga, rim, and kick; offset some percussion by a few ticks in Piano Roll; use Playlist automation for percussion mutes; route percussion to a Mixer bus with light saturation and short room reverb.
- **Mix priorities:** Percussion clarity without harshness, deep centred kick/sub, chant intelligibility, controlled stereo width in hand percussion.
- **Avoid/hybridize:** Avoid treating “African” as a single sample-pack flavour or using sacred/traditional material carelessly; hybridize with Deep House harmony or Amapiano log drum only when the rhythmic identity remains clear.

### Electro House
- **Status/neighbours:** Established genre; neighbours Complextro, Bass House, Bigroom House, Electro, Dutch House.
- **BPM/feel:** Start at 126–132 BPM; aggressive, riff-led four-on-the-floor built around distorted synth hooks.
- **Drums:** Punchy kick, clap/snare stack, driving hats, impact fills; drums support the riff rather than groove subtly.
- **Bass:** Distorted saw/square bass riff, often unison with lead or answering it; sub layer follows the riff roots.
- **Harmony/melody/vocal:** Minor-key riffs, pitch bends, formant or talk-box-like synth lines, shouted vocal chops; chords are secondary to timbre.
- **Signature/arrangement:** Build with snare roll/riser, drop is a timbral riff, second drop changes rhythm, octave, or sound design.
- **FL build:** Write riff in Piano Roll with pitch-slide notes; layer Harmor/Sytrus/3x Osc patches; use Fruity Waveshaper/Distructor in parallel; automate filter, bitcrush, and stereo width on the Mixer riff bus.
- **Mix priorities:** Riff aggression without masking kick, mono sub under wide distortion, controlled 2–5 kHz harshness, loud but not flattened transients.
- **Avoid/hybridize:** Avoid copying a preset riff with no rhythmic idea; hybridize with Complextro timbre switching, Bass House groove, or Bigroom scale.

### Bass House
- **Status/neighbours:** Established genre; neighbours Tech House, UK Bass, Bassline, Electro House, Jersey Club.
- **BPM/feel:** Start at 124–130 BPM; house tempo with bass-music weight and a bouncing, club-focused groove.
- **Drums:** House kick/clap framework with garage-like hats, percussive fills, and occasional half-time or break switches.
- **Bass:** Wobbling, FM, or Reese-like bass hook; short notes, pitch drops, and rhythmic gaps make the bassline danceable.
- **Harmony/melody/vocal:** Minimal chords, vocal chops, rave stabs, sirens, and short synth answers; the bass is the lead.
- **Signature/arrangement:** Quick groove, bass-led drop, breakdown with vocal or stripped drums, second drop adds rhythm or timbre variation.
- **FL build:** Design bass in Harmor/Sytrus or sampler; Piano Roll gates and slide notes for wobble phrasing; automate LFO rate/cutoff with Playlist clips; sidechain bass to kick and check mono on the Mixer master.
- **Mix priorities:** Sub weight with midrange growl, kick transient preserved, vocal chop cut-through, avoid stereo sub and excessive limiter pumping.
- **Avoid/hybridize:** Avoid turning every bar into dubstep; hybridize with Tech House funk, UK Garage shuffle, or Jersey Club bounce.

### Slap House / Brazilian Bass
- **Status/neighbours:** Established streaming-era style; neighbours Deep House, Bass House, Brazilian Bass, Dance Pop.
- **BPM/feel:** Start at 120–128 BPM; pop-friendly house with a deep, bouncing bassline and immediate vocal hook.
- **Drums:** Clean kick, clap, offbeat hats, light percussion; groove is simple and radio/club crossover friendly.
- **Bass:** Deep sine-led bass with pitch envelopes, short “slap” attacks, octave movement, and syncopated answers to the vocal.
- **Harmony/melody/vocal:** Familiar pop progressions, piano/guitar in verses, pitched vocal chops or full topline; melody is accessible and repetitive.
- **Signature/arrangement:** Verse, pre-chorus lift, bass-led chorus/drop, short breakdown, final chorus with vocal layers.
- **FL build:** Write bass in Piano Roll with velocity-shaped pitch drops using slide notes or sampler pitch envelope; use NewTone/NewPitcher-style vocal correction workflow where available; Playlist automation for vocal throws and bass filter.
- **Mix priorities:** Vocal first, bass round and loud without swallowing kick, bright but not harsh top, streaming-friendly loudness with retained bounce.
- **Avoid/hybridize:** Avoid generic cover-song arrangements with no bass identity; hybridize with Deep House chords, Brazilian funk percussion, or Dance Pop songwriting.

### French House
- **Status/neighbours:** Established genre; neighbours Disco, Nu-Disco, Filter House, Deep House, Electro.
- **BPM/feel:** Start at 120–130 BPM; disco loops squeezed through filters until they pump and glow.
- **Drums:** Four-on-the-floor kick, disco hats, clap, looped percussion; sidechain pumping is part of the rhythm.
- **Bass:** Filtered disco bassline or round sub following the sample harmony; bass often ducks with the whole loop.
- **Harmony/melody/vocal:** Chopped disco/funk chords, string stabs, soul vocal fragments, phaser/flanger movement; harmony comes from the loop.
- **Signature/arrangement:** Filter opens over long sections, loop mutates by chopping, breakdown strips to filtered chords, drop releases full brightness.
- **FL build:** Slice loops in Slicex or Edison; trigger chops from Channel Rack/Piano Roll; automate Fruity Filter cutoff and resonance; use Fruity Limiter sidechain from kick to the loop bus; clear samples or replay parts.
- **Mix priorities:** Pump without seasickness, loop warmth, kick clarity, vocal fragment presence, controlled phaser stereo movement.
- **Avoid/hybridize:** Avoid uncleared direct loops in commercial releases and static one-bar repetition; hybridize with Nu-Disco live bass, Deep House chords, or Electro drums.

### Complextro
- **Status/neighbours:** Established Electro House substyle; neighbours Electro House, Dubstep, Glitch, Bass House.
- **BPM/feel:** Start at 126–132 BPM; four-on-the-floor where the drop changes timbre almost every beat.
- **Drums:** Electro House kick/clap with glitch fills, reversed hits, and stop-start edits; drums frame the timbre collage.
- **Bass:** Multiple bass patches in sequence—FM growl, square blip, distorted saw, sub drop—each occupying a short rhythmic cell.
- **Harmony/melody/vocal:** Riff notes stay simple so timbre can carry complexity; vocal chops, game sounds, and formant synths act as percussion.
- **Signature/arrangement:** Build teases fragments, drop is a rapid patchwork, breakdown resets harmony, second drop rearranges the same cells.
- **FL build:** Create several Channel Rack synth channels with matched Mixer routing; write one Piano Roll riff, copy it across channels, then mute/assign notes per patch; use Playlist clips and automation for bitcrush, gating, and filter jumps.
- **Mix priorities:** Consistent loudness across patches, mono sub continuity, transient control, avoid harshness stacking in the presence range.
- **Avoid/hybridize:** Avoid random preset surfing with no motif; hybridize with Electro House riff writing, Glitchcore edits, or Bass House groove.

### Organic House
- **Status/neighbours:** Established genre; neighbours Deep House, Afro House, Melodic House, Downtempo.
- **BPM/feel:** Start at 115–124 BPM; earthy, spacious house with live-instrument feel and slow-burning emotion.
- **Drums:** Soft kick, hand percussion, shakers, brushed hats, frame-drum-like hits; groove is human and breathable.
- **Bass:** Warm sub, upright-like bass, or muted electric bass; notes are sparse and supportive.
- **Harmony/melody/vocal:** Piano, guitar, strings, flute, oud-like or folk motifs used respectfully, chant or intimate vocal; harmony is modal and spacious.
- **Signature/arrangement:** Gradual layering, breakdown like a live ensemble, peak adds strings/percussion rather than festival FX.
- **FL build:** Record or program instruments with velocity/timing variation in Piano Roll; use FLEX/Harmor for plucks and pads; Playlist automation for reverb sends and instrument entrances; Mixer bus with gentle saturation and room reverb.
- **Mix priorities:** Natural dynamics, instrument separation, warm low mids, centred sub, avoid overquantized sterility.
- **Avoid/hybridize:** Avoid exotic-sample clichés and treating cultures as decoration; hybridize with Afro House percussion, Melodic House hooks, or Deep House chords.

### 1970s Disco
- **Status/neighbours:** Established historical genre / disco-family foundation; neighbours Funk, Soul, Philly Soul, Eurodisco, Boogie, Warehouse House, French Disco, Nu-Disco.
- **BPM/feel:** Start at 110–128 BPM, commonly 115–125; live, glamorous, communal dance music built for long club play and 12-inch mixes.
- **Drums:** Round four-on-the-floor kick, snare/clap on 2 and 4, closed hats on beats and open hats on offbeat eighths, tambourine, congas, shaker, and light human swing around a steady pulse.
- **Bass:** Fingered electric bass with syncopation, octave jumps, muted notes, passing tones, and melodic movement around the kick; the bassline is a hook, not only sub support.
- **Harmony/melody/vocal:** Soul/funk seventh and ninth chords, Rhodes/clavinet, wah guitar sixteenths, lush strings, horn stabs, flute or piano figures, and powerful lead plus backing vocals.
- **Signature/arrangement:** Long rhythm intro, verse/chorus, string or horn breaks, percussion breakdown, vocal return, and extended outro for DJ mixing.
- **FL build:** Program drums with small velocity and timing variation, write electric-bass phrasing in Piano Roll with ghost/muted notes, arrange string/horn/guitar parts as separate Channels, and use Playlist blocks for extended intro/break/outro rather than EDM drops.
- **Mix priorities:** Kick/bass dancefloor weight, open-hat sparkle without harshness, string width, horn punch, vocal glamour, and preserved live dynamics.
- **Avoid/hybridize:** Avoid replacing the rhythm section with a generic house loop and calling it 1970s Disco; hybridize with Warehouse House edits, Nu-Disco modern drums, or French Disco orchestration while keeping live groove and arrangement language.

### Italo Disco
- **Status/neighbours:** Established regional/historical genre; neighbours Eurodisco, Hi-NRG, Synthpop, Italo House, Eurobeat, Synthwave. ABBA belongs mainly to Eurodisco/pop ancestry, and Rick Astley mainly to Stock Aitken Waterman dance-pop/Hi-NRG adjacency; use them as neighbouring references, not proof that every synth-pop record is Italo Disco.
- **BPM/feel:** Start at 110–128 BPM; romantic, melodic, machine-driven European disco with a straight sequencer grid.
- **Drums:** Drum-machine four-on-the-floor kick, electronic snare/clap on 2 and 4, sixteenth closed hats, offbeat open hats, gated reverb, and crisp synthetic percussion.
- **Bass:** Sequenced eighth-note synth bass, frequently alternating root and octave, with short filter envelope and constant forward motion.
- **Harmony/melody/vocal:** Bright synth leads, arpeggios, string-machine pads, synthetic brass, vocoder, simple English lyrics, and bittersweet Italian-pop melody.
- **Signature/arrangement:** Song form rather than pure DJ loop: synth intro, verse, chorus, instrumental/vocoder break, repeat, and extended maxi-single edges.
- **FL build:** Sequence octave bass and arpeggios in Piano Roll, layer analog-style pads/leads with chorus and dotted delay, program drum-machine patterns in Channel Rack, and arrange full song sections in Playlist.
- **Mix priorities:** Bass pulse, lead melody, gated snare, chorus width, vocal intelligibility, and bright synthetic sheen without losing romantic warmth.
- **Avoid/hybridize:** Avoid live 1970s orchestration as the main identity or Eurobeat speed/riff density; hybridize with Synthwave atmosphere, Italo House piano, or Nu-Disco funk while keeping sequenced octave bass and song melody.

### French Disco / Space Disco
- **Status/neighbours:** Historical regional family; neighbours 1970s Disco, Eurodisco, Space Disco, French House/French Touch, Nu-Disco. Cerrone and Space represent the 1970s French/space-disco side; Daft Punk primarily represents the later French House/French Touch transformation of disco through filtered loops.
- **BPM/feel:** Start at 110–128 BPM; orchestral, cosmic, glossy, and groove-led, with sci-fi or luxurious European club atmosphere.
- **Drums:** Four-on-the-floor kick, snare/clap backbeat, offbeat open hats, congas and percussion, sometimes reinforced by early electronic drums or sequenced pulses.
- **Bass:** Funky electric or synth bass with octave movement, syncopation, and long repeating figures that support orchestral or cosmic synth layers.
- **Harmony/melody/vocal:** Lush strings, horns, piano, analog synth arpeggios, vocoder or space-age effects, chant-like vocals, and dramatic minor-key or modal progressions.
- **Signature/arrangement:** Extended cinematic intro, orchestral groove, synth/percussion break, vocal or string return, and long DJ-friendly outro; later French Touch versions loop and filter a short disco fragment instead of arranging a full orchestra.
- **FL build:** For historical French Disco, arrange strings/horns/bass/percussion as separate Channels and automate synth sweeps; for Daft Punk-adjacent French Touch, chop a cleared or original disco-style loop in Slicex, automate resonant low-pass/phaser movement, and add house drums in Channel Rack.
- **Mix priorities:** Orchestral width, bass groove, synth sparkle, vocal/chant presence, and filter movement that opens without masking kick and bass.
- **Avoid/hybridize:** Avoid treating Cerrone-era French Disco and Daft Punk-era French House as the same production method; state which branch is meant. Hybridize with Nu-Disco live bass or French House filtering while preserving the chosen era's arrangement logic and clearing samples.

### Nu-Disco / Funky House
- **Status/neighbours:** Established modern family; neighbours 1970s Disco, Italo Disco, French Disco, French House, Indie Dance, Deep House, Boogie, Funk. Lenno is a direct reference; Madeon is an adjacent electro-pop/nu-disco reference.
- **BPM/feel:** Start at 115–128 BPM; disco groove rebuilt with modern drums, or funky house with looped soul/disco energy.
- **Drums:** Four-on-the-floor kick, open offbeat hats, claps, tambourine, congas; Funky House leans harder and loopier.
- **Bass:** Octave disco bassline, syncopated electric bass, or filtered loop bass; bassline should be singable.
- **Harmony/melody/vocal:** String stabs, Rhodes, wah guitar, horn hits, soul/disco vocal hooks; chord movement is brighter than Deep House.
- **Signature/arrangement:** Groove first, breakdown with strings/vocal, drop returns with bass and hats; edits and filter lifts create peaks.
- **FL build:** Program bass in Piano Roll with octave/slide phrasing; chop guitar/string loops in Slicex; use Channel Rack patterns for tambourine/conga; Mixer parallel compression on drum bus and short plate reverb on vocals.
- **Mix priorities:** Bassline bounce, hat openness without harshness, string width, vocal hook clarity, mono-compatible low end.
- **Avoid/hybridize:** Avoid sterile MIDI disco with no swing or human accents; hybridize with French House filtering, Indie Dance darkness, or City Pop harmony.

### Indie Dance / Dark Disco
- **Status/neighbours:** Established genre; neighbours Nu-Disco, Electro, Darkwave, Melodic Techno, EBM.
- **BPM/feel:** Start at 115–128 BPM; moody disco/EBM groove with indie attitude and club functionality.
- **Drums:** Punchy kick, clap, closed hats, tom patterns, industrial percussion; groove can be straighter and darker than Nu-Disco.
- **Bass:** Driving eighth-note bass, arpeggiated synth bass, or funky but minor-key line; bass often carries menace.
- **Harmony/melody/vocal:** Minor chords, cold synth leads, guitar fragments, detached or chant-like vocals, Italo/EBM references.
- **Signature/arrangement:** Hypnotic loop, breakdown with vocal/synth motif, drop adds toms or bass octave; peaks are tense, not euphoric.
- **FL build:** Write bass arpeggios in Piano Roll with accent patterns; layer drum machine samples in Channel Rack; automate delay throws and filter resonance; Mixer saturation on bass and short dark reverb on vocals.
- **Mix priorities:** Bass drive, dry drum punch, vocal attitude, controlled low-mid grit, stereo synths that do not blur the groove.
- **Avoid/hybridize:** Avoid generic Melodic Techno with a disco hat; hybridize with Darkwave vocals, Electro drums, or Nu-Disco strings.

### Electro Swing
- **Status/neighbours:** Established hybrid; neighbours Nu-Disco, House, Hip-Hop, Swing Jazz, Glitch Hop.
- **BPM/feel:** Start at 110–128 BPM; swing-era samples or replayed parts over house/hip-hop beats.
- **Drums:** House kick or boom-bap-leaning groove, swing hats, brush/snare layers, claps; keep swing feel audible.
- **Bass:** Upright-like walking bass, synth sub, or tuba-like low brass; bass should bounce with the swing grid.
- **Harmony/melody/vocal:** Brass riffs, clarinet, piano stride fragments, scat or vintage vocal chops; harmony uses jazz turnarounds.
- **Signature/arrangement:** Vintage intro, beat drop, brass hook, breakdown with piano/vocal, final chorus adds call-and-response.
- **FL build:** Slice vintage loops in Edison/Slicex and time-align carefully; program swing in Piano Roll rather than quantizing straight; use Fruity Parametric EQ 2 to band-limit samples; route brass/vocal chops to a Mixer bus with slap delay.
- **Mix priorities:** Sample clarity, brass bite without harshness, kick/sub modern weight, vocal chop intelligibility, avoid muddy old-recording low mids.
- **Avoid/hybridize:** Avoid novelty-only arrangements and uncleared famous recordings; hybridize with Glitch Hop, Nu-Disco, or Big Band-style horn writing.

### Detroit Techno
- **Status/neighbours:** Established genre; neighbours Electro, Acid House, Deep House, Minimal Techno, Funk.
- **BPM/feel:** Start at 120–135 BPM; futuristic, soulful, machine-funk techno with Detroit roots.
- **Drums:** Drum-machine kick, claps, hats, rimshots, syncopated percussion; groove has funk and space, not only pressure.
- **Bass:** Deep sub, electro bassline, or synth bass with melodic movement; bass interacts with chords.
- **Harmony/melody/vocal:** Jazzy minor chords, string pads, synth stabs, sci-fi motifs, occasional spoken/vocal fragments.
- **Signature/arrangement:** Hypnotic but musical, sections evolve by chord/filter changes, breakdowns feel cosmic rather than festival-led.
- **FL build:** Program drum machine patterns in Channel Rack with swing; Piano Roll chord stabs and bass counterlines; automate filter and delay; use Sytrus/Harmor for pads/stabs and Mixer sends for dubby echoes.
- **Mix priorities:** Deep low end, chord warmth, drum-machine snap, stereo pads with centred bass, preserve soulful dynamics.
- **Avoid/hybridize:** Avoid reducing it to generic Berlin techno or copying surface “Detroit” samples; hybridize with Electro, Deep House, or Acid while respecting the lineage.

### Acid House / Acid Techno
- **Status/neighbours:** Established family; neighbours Detroit Techno, Chicago House, Hardgroove, Rave, EBM.
- **BPM/feel:** Start at 125–140 BPM for Acid House, 135–150 BPM for Acid Techno; squelching 303 line over relentless drums.
- **Drums:** House/techno kick, open hats, claps, rides; Acid Techno is harder, faster, and more loop-driven.
- **Bass:** TB-303-style resonant bassline with accents, slides, octave jumps, and filter envelope movement; sub support may be separate.
- **Harmony/melody/vocal:** Minimal harmony, rave stabs, spoken samples, sirens; the acid line is melody, bass, and texture at once.
- **Signature/arrangement:** Acid line mutates by cutoff/resonance, breakdown strips drums, drop returns with higher resonance or new pattern.
- **FL build:** Use a 303-style synth or Harmor/Sytrus mono patch; Piano Roll slide notes and velocity accents; automate cutoff/resonance/decay in Playlist; Mixer distortion in parallel and delay throws on phrase ends.
- **Mix priorities:** Acid bite without ear fatigue, kick/sub separation, controlled resonance peaks, mono-compatible low line.
- **Avoid/hybridize:** Avoid static acid loops with no filter performance; hybridize with Hardgroove percussion, Detroit chords, or Hardtechno pressure. Acid Jazz is a separate jazz/funk style and is unrelated to drug culture or TB-303 production.

### Minimal Techno / Deep Tech
- **Status/neighbours:** Established family; neighbours Tech House, Deep House, Dub Techno, Microhouse.
- **BPM/feel:** Start at 120–130 BPM; stripped, precise groove where tiny changes feel large.
- **Drums:** Tight kick, minimal clap/rim, shuffled hats, clicks, short percussion; every hit has a reason.
- **Bass:** Short sub notes, muted bass pulses, or deep rolling line with lots of space.
- **Harmony/melody/vocal:** Sparse chords, dub stabs, micro vocal chops, atmospheric textures; harmony is implied.
- **Signature/arrangement:** Long DJ-friendly sections, gradual filter/percussion changes, breakdowns remove rather than add.
- **FL build:** Channel Rack patterns with probability-like variations made manually; Piano Roll microtiming for clicks/hats; Playlist automation for filter, delay, and reverb sends; Mixer gain staging kept clean and precise.
- **Mix priorities:** Transient clarity, sub control, stereo micro-details, no mud from long reverbs, loudness through balance not density.
- **Avoid/hybridize:** Avoid empty loops with no tension curve; hybridize with Dub Techno chords, Tech House bass funk, or Deep House warmth.

### Dub Techno
- **Status/neighbours:** Established genre; neighbours Minimal Techno, Deep House, Ambient, Dub.
- **BPM/feel:** Start at 115–128 BPM; deep, echoing techno built from chords, hiss, and space.
- **Drums:** Soft deep kick, muted hats, rim clicks, sparse percussion; drums are a pulse inside fog.
- **Bass:** Round sub following chord roots, often simple and sustained; low end is warm, not aggressive.
- **Harmony/melody/vocal:** Minor 7th/9th chord stabs sent into delay/reverb, tape hiss, vinyl noise, distant textures; vocals are rare or ghostly.
- **Signature/arrangement:** Chord stab motif repeats with echo variations, sections drift, breakdown is mostly space and sub.
- **FL build:** Piano Roll minor chord stabs with short gates; Mixer send chain with Fruity Delay 3, Fruity Reverb 2, EQ, and saturation; automate send levels in Playlist; add Edison-generated noise loops at low level.
- **Mix priorities:** Echo depth without washing kick/sub, warm low mids, controlled hiss, mono sub, gentle limiting.
- **Avoid/hybridize:** Avoid generic ambient pads with a kick; hybridize with Minimal Techno precision, Deep House chords, or Ambient texture.

### Hardgroove
- **Status/neighbours:** Established techno style; neighbours Acid Techno, Schranz, Hardtechno, Tribal Techno.
- **BPM/feel:** Start at 135–148 BPM; fast, funky, percussive techno with rolling groove.
- **Drums:** Hard kick, layered toms/congas, rides, shakers, claps; percussion creates forward motion.
- **Bass:** Rolling offbeat or syncopated bass, often distorted but still groovy; sub locks to kick.
- **Harmony/melody/vocal:** Short stabs, rave hits, vocal shouts, acid lines; harmony is minimal and rhythmic.
- **Signature/arrangement:** Percussion layers build, breakdown keeps toms/shakers, drop returns with full groove and stab motif.
- **FL build:** Separate Channel Rack patterns for kick, toms, ride, shaker; Piano Roll velocity accents for percussion; Playlist mutes/automation for layer builds; Mixer parallel distortion on percussion bus.
- **Mix priorities:** Percussion separation, kick weight, controlled distortion, mono low end, avoid ride/shaker harshness.
- **Avoid/hybridize:** Avoid straight Hardtechno with extra loops pasted on; hybridize with Acid lines, Tribal percussion, or Schranz intensity.

### Schranz
- **Status/neighbours:** Established hard techno style; neighbours Hardgroove, Hardtechno, Industrial Techno, Hardcore.
- **BPM/feel:** Start at 145–160 BPM; relentless, distorted, loop-based hard techno.
- **Drums:** Crushing kick, distorted hats/rides, claps, industrial percussion; groove is pressure and repetition.
- **Bass:** Distorted rolling bass/rumble fused with kick; low end is dense and abrasive.
- **Harmony/melody/vocal:** Minimal stabs, alarm sounds, shouted samples, noise textures; melody is secondary to impact.
- **Signature/arrangement:** Short loops intensify by distortion/filter, brief breakdowns, drops return harder rather than more musical.
- **FL build:** Layer kick samples in Channel Rack; use Distructor/Fruity Waveshaper and EQ carving on Mixer buses; Playlist automation for distortion drive and high-pass tension; render/resample loops in Edison for grit.
- **Mix priorities:** Controlled clipping, kick/bass fusion without total mud, harshness management, mono low end, loudness with some transient survival.
- **Avoid/hybridize:** Avoid undifferentiated noise walls; hybridize with Hardgroove funk, Industrial textures, or Acid lines.

### Melodic Techno
- **Status/neighbours:** Established genre; neighbours Progressive House, Melodic House, Indie Dance, Peak-Time Techno.
- **BPM/feel:** Start at 120–130 BPM; driving techno pulse with dark, emotional synth melody.
- **Drums:** Firm kick, offbeat hats, metallic percussion, clap/rim, driving rides in peaks; drums are harder than Melodic House.
- **Bass:** Rolling offbeat/16th bass, deep sub, occasional Reese-like layer; bassline propels the harmony.
- **Harmony/melody/vocal:** Minor arpeggios, analogue-style leads, dark pads, sparse vocal phrases; melody is hypnotic and tense.
- **Signature/arrangement:** Long build, breakdown with arpeggio/piano, drop returns with lead and full drive, final section intensifies sequence.
- **FL build:** Piano Roll arpeggio patterns with octave displacement; automate filter cutoff, delay, and reverb; sidechain bass/pads to kick on Mixer; use Playlist blocks for 16-bar energy steps.
- **Mix priorities:** Kick/bass drive, lead presence without harshness, dark low-mid control, wide arps with mono sub.
- **Avoid/hybridize:** Avoid soft house drums under a techno label or generic festival supersaws; hybridize with Indie Dance bass, Progressive House harmony, or Darkwave vocals.

### Bigroom Techno
- **Status/neighbours:** Fluid/mainstage label; neighbours Peak-Time Techno, Hardtechno, Bigroom House, Future Rave.
- **BPM/feel:** Start at 130–145 BPM; festival-scale techno with huge kick, rolling bass, and drop-focused arrangement.
- **Drums:** Massive kick, clap stack, driving hats/rides, impact FX; drums are built for large rooms.
- **Bass:** Rolling rumble bass, offbeat sub, or distorted bass riff; low end fills the space between kicks.
- **Harmony/melody/vocal:** Dark stabs, rave leads, chant/shout vocals, alarm motifs; harmony is simple and monumental.
- **Signature/arrangement:** Cinematic breakdown, long build, drop with kick/bass/stab unison, second drop adds lead or rhythm switch.
- **FL build:** Layer kick transient/body in Channel Rack; write rumble by sidechaining reverb/distorted kick tail on a Mixer track; Piano Roll stab motifs; Playlist automation for risers, impacts, and filter drops.
- **Mix priorities:** Kick dominance, rumble control, mono low end, stab/lead cut-through, loudness without destroying drop impact.
- **Avoid/hybridize:** Avoid calling any loud techno “bigroom” if it lacks mainstage arrangement; hybridize with Hardtechno distortion, Future Rave leads, or Bigroom House builds.

### Hardtechno
- **Status/neighbours:** Established genre; neighbours Schranz, Hardgroove, Industrial Techno, Hardcore.
- **BPM/feel:** Start at 145–160 BPM; fast, distorted, physical techno where the kick is the main instrument.
- **Drums:** Distorted kick with long tail, rides, hats, claps, industrial hits; percussion is abrasive and relentless.
- **Bass:** Rumble bass from kick tail/reverb, distorted offbeat bass, or fused kick-bass mass; sub must remain controlled.
- **Harmony/melody/vocal:** Dark stabs, rave alarms, shouted samples, minimal synth motifs; tension over melody.
- **Signature/arrangement:** Short intense sections, breakdowns are brief threats, drops return with more distortion or faster-feeling percussion.
- **FL build:** Design kick layers in Channel Rack/Edison; Mixer chain with EQ, saturation, clipping, and sidechained rumble; Playlist automation for drive, filter, and impact FX; check phase/mono before mastering.
- **Mix priorities:** Kick/bass fusion, controlled clipping, harshness ceiling, mono sub, enough transient contrast for drops.
- **Avoid/hybridize:** Avoid pure loudness with no groove or motif; hybridize with Hardgroove percussion, Schranz loops, or Industrial textures.

### Future Rave
- **Status/neighbours:** Established mainstage style; neighbours Bigroom House, Bigroom Techno, Trance lineage, Electro House.
- **BPM/feel:** Start at 128–140 BPM; rave stabs and techno drive scaled for festivals.
- **Drums:** Big kick, clap, driving hats, snare builds, impact FX; groove is direct and anthemic.
- **Bass:** Rolling techno bass or offbeat sub under stab chords; bass supports the rave riff.
- **Harmony/melody/vocal:** Minor rave stabs, supersaw chords, chant vocals, simple heroic lead; harmony is bold and repetitive.
- **Signature/arrangement:** Breakdown with piano/vocal/stabs, long build, drop unites kick, bass, and stab riff, final drop adds lead octave.
- **FL build:** Piano Roll stab chords with short gates; layer Harmor/Sytrus supersaws; Playlist automation for filter, risers, and sidechain; Mixer bus compression for stab stack and separate sub track.
- **Mix priorities:** Stab impact, kick/bass clarity, vocal chant presence, controlled supersaw harshness, mono-compatible drop.
- **Avoid/hybridize:** Avoid generic Bigroom with a techno kick only; hybridize with Bigroom Techno rumble, Electro House riffs, or Melodic Techno arps.

### Bigroom House
- **Status/neighbours:** Established genre; neighbours Electro House, Future Rave, Melbourne Bounce, EDM Trap.
- **BPM/feel:** Start at 126–132 BPM; simple, huge festival house built around a memorable drop riff.
- **Drums:** Massive kick, clap/snare, offbeat hats, snare rolls, impacts; drums maximize drop contrast.
- **Bass:** Sub following riff roots, offbeat bass, or distorted bass layer under lead; low end is clean and heavy.
- **Harmony/melody/vocal:** Big supersaw lead, simple minor riff, chant or title phrase, cinematic piano/strings in breakdown.
- **Signature/arrangement:** Intro, breakdown, build, dry powerful drop, second breakdown, final drop variation; contrast is the hook.
- **FL build:** Write lead riff in Piano Roll and layer multiple synth channels; Playlist automation for risers, impacts, and filter; Mixer sidechain lead/bass to kick; use Edison to check drop waveform and transient balance.
- **Mix priorities:** Kick/lead dominance, sub clarity, chant intelligibility, controlled supersaw width, loudness with drop punch.
- **Avoid/hybridize:** Avoid overcomplex harmony and weak breakdown/drop contrast; hybridize with Future Rave stabs, Melbourne Bounce bass, or Electro House distortion.

### Rally House
- **Status/neighbours:** Provisional/fluid internet label; neighbours Bigroom House, Electro House, Jersey Club, chant-led EDM.
- **BPM/feel:** Start at 126–132 BPM; stadium-chant energy, call-and-response hooks, and mainstage house drive. Treat the label as unsettled, not a codified genre.
- **Drums:** Four-on-the-floor kick, claps, stomps, crowd-like percussion, snare builds; rhythm should invite chanting.
- **Bass:** Offbeat sub or simple bass riff under brass/supersaw stabs; bass supports the chant rather than leading.
- **Harmony/melody/vocal:** Short chant phrases, brass stabs, supersaw answers, whistle/siren motifs; vocal rhythm is the identity.
- **Signature/arrangement:** Chant introduced early, breakdown teaches the call, drop answers with full drums/stabs, final section stacks crowd layers.
- **FL build:** Record/program chant stacks in Playlist audio clips; Piano Roll brass/stab answers; Channel Rack stomp/clap patterns; Mixer group for crowd vocals with compression, slap delay, and sidechain ducking.
- **Mix priorities:** Chant intelligibility, kick impact, stab brightness without harshness, crowd width with mono centre.
- **Avoid/hybridize:** Avoid presenting Rally House as historically established or relying only on car/rally samples; hybridize with Bigroom House scale, Jersey Club bounce, or Electro House riffs.

### Melbourne Bounce
- **Status/neighbours:** Established Australian Electro House branch; neighbours Future Bounce, Bigroom House, Electro House, Chinese Bounce.
- **BPM/feel:** Start at 126–130 BPM, often around 128 BPM; bouncy seesaw groove between kick and offbeat bass.
- **Drums:** Four-on-the-floor kick, clap, offbeat hats, short fills; groove is springy rather than heavy.
- **Bass:** Short, round offbeat bass answering each kick; pitch movement is simple and rubbery.
- **Harmony/melody/vocal:** Short lead stabs, vocal chops, plucks, siren-like motifs; hooks are compact and playful.
- **Signature/arrangement:** Build with snare/riser, drop centres kick-bass seesaw, breakdown with vocal/pluck, second drop adds stab variation.
- **FL build:** Piano Roll offbeat bass notes with short gates; sidechain bass/lead to kick; Channel Rack vocal chop patterns; Playlist automation for filter and pitch risers; Mixer transient shaping on kick/bass.
- **Mix priorities:** Kick-bass bounce, clean sub, stab presence, vocal chop clarity, avoid overlong bass notes killing the seesaw.
- **Avoid/hybridize:** Avoid generic Future House basslines; hybridize with Future Bounce chords, Bigroom builds, or Chinese Vinahouse speed/energy.

### Future Bounce
- **Status/neighbours:** Established style; neighbours Melbourne Bounce, Future House, Future Bass, Bigroom House.
- **BPM/feel:** Start at 126–130 BPM; four-on-the-floor bounce with Future Bass-style chords and melodic drops.
- **Drums:** House kick/clap, offbeat hats, light percussion; groove bounces but remains pop-friendly.
- **Bass:** Offbeat or syncopated bouncing bass, often layered with chord stabs; sub follows harmony.
- **Harmony/melody/vocal:** Bright chord stabs, supersaw/pluck melodies, vocal chops or full topline; harmony is more melodic than Melbourne Bounce.
- **Signature/arrangement:** Verse/breakdown with chords, build, drop combines bass bounce and chord hook, final drop adds lead/vocal.
- **FL build:** Piano Roll chord stabs with sidechain automation; separate Mixer tracks for sub, chord stack, and vocal; Channel Rack drum pattern with bounce hats; Playlist automation for filter and reverb throws.
- **Mix priorities:** Chord hook clarity, bass bounce, vocal presence, mono sub, controlled supersaw brightness.
- **Avoid/hybridize:** Avoid half-time Future Bass drums if the goal is bounce; hybridize with Kawaii sounds, Melbourne Bounce bass, or Future House metallic bass.

### Kawaii Future Bounce
- **Status/neighbours:** Hybrid/overlay; neighbours Future Bounce, Kawaii Future Bass, Denpa, J-Core, Hyperpop.
- **BPM/feel:** Start at 126–140 BPM; bouncy four-on-the-floor with cute timbres and high melodic energy.
- **Drums:** Clean house kick/clap, bright hats, claps, game-like percussion; groove stays danceable under cute sounds.
- **Bass:** Bouncing offbeat bass, round sub, occasional chiptune bass; bass should not become harsh.
- **Harmony/melody/vocal:** Major or bright minor chords, music-box/pluck leads, chiptune arps, high vocal chops, anime/game-like motifs.
- **Signature/arrangement:** Cute intro motif, build with pitch risers, drop combines bounce bass and sparkly chords, breakdown features vocal/chiptune.
- **FL build:** Use 3x Osc/Harmor square leads and FLEX plucks; Piano Roll arpeggios with octave hops; Channel Rack game percussion; Mixer bright EQ, short reverb, and sidechain on chord stack.
- **Mix priorities:** Sparkle without piercing highs, vocal cuteness with intelligibility, clean sub, controlled stereo arps.
- **Avoid/hybridize:** Avoid random “kawaii” samples over a generic drop; hybridize with Denpa melody, J-Core speed, or Future Bass chord wobble.

### Future House (Bass)
- **Status/neighbours:** Established style; neighbours Bass House, Future Bounce, Electro House, Deep House. Not the parent of Future Bass despite the similar name.
- **BPM/feel:** Start at 120–130 BPM; house groove where a metallic bass riff is the main hook.
- **Drums:** House kick/clap, offbeat hats, percussive fills; groove supports bass riff phrasing.
- **Bass:** Metallic FM/square bass, short notes, pitch bends, octave hops; sub layer keeps weight.
- **Harmony/melody/vocal:** Minimal chords, vocal chops, pluck answers, short synth stabs; bass riff carries identity.
- **Signature/arrangement:** Groove intro, bass riff drop, breakdown with vocal/chords, second drop changes bass rhythm or timbre.
- **FL build:** Design metallic bass in Sytrus/Harmor; Piano Roll short gates and slide notes; automate FM amount/filter; Mixer parallel distortion and sidechain to kick; render bass variations to audio for chopping.
- **Mix priorities:** Bass riff bite, kick transient, sub mono, vocal chop space, avoid metallic harshness fatigue.
- **Avoid/hybridize:** Avoid confusing it with Future Bass chord drops; hybridize with Bass House wobble, Future Bounce chords, or Tech House groove.

### Chinese Vinahouse
- **Status/neighbours:** Regional/internet label with fluid naming; neighbours Vinahouse, Chinese Bounce, Diudiu Drum, Melbourne Bounce, Douyin remix culture. Use the name as a scene label, not a precise musicological category.
- **BPM/feel:** Start at 130–145 BPM, often near 140 BPM; fast four-on-the-floor club remix energy.
- **Drums:** Hard kick, clap, driving hats, snare builds, impact FX; drums push a familiar vocal into club tempo.
- **Bass:** Strong offbeat or rolling bass, bouncing sub, simple root movement; bass is loud and repetitive.
- **Harmony/melody/vocal:** Known pop vocal or melodic hook, bright synth stabs, supersaw answers; vocal familiarity is central.
- **Signature/arrangement:** Vocal hook early, build with snare/filter, drop with kick/bass/stabs, short loops for social-video impact.
- **FL build:** Time-stretch vocal in Playlist/Edison and align transients; Channel Rack kick/clap/hat patterns; Piano Roll stab/bass roots; Mixer sidechain, vocal compression, and master loudness checks for short-form playback.
- **Mix priorities:** Vocal recognition, kick/bass punch, bright stabs without harshness, mono-compatible low end, phone-speaker translation.
- **Avoid/hybridize:** Avoid uncleared commercial vocals and claiming one fixed “Chinese Vinahouse” formula; hybridize with Melbourne Bounce seesaw, Future Bounce chords, or Bigroom builds.

### Discoplug
- **Status/neighbours:** Provisional internet hybrid; neighbours Pluggnb, Disco, French House, Deep House, Nu-Disco.
- **BPM/feel:** Start at 118–128 BPM; Pluggnb harmony and synth leads moved onto a disco/house four-on-the-floor grid.
- **Drums:** House kick, disco hats, clap, shaker, light congas; groove is smooth rather than trap-halftime.
- **Bass:** Round disco/house bassline, octave movement, soft sub; bass should groove under dreamy chords.
- **Harmony/melody/vocal:** 7th/9th chords, electric piano, bell/sine leads, soft vocal chops; Pluggnb sweetness remains the identity.
- **Signature/arrangement:** Dreamy chord intro, disco groove drop, breakdown with sine lead, final section adds strings or vocal layers.
- **FL build:** Piano Roll extended chords and sine lead; Channel Rack disco drum pattern with swing; Slicex guitar/string chops if used; Mixer chorus, short plate reverb, and gentle sidechain on pads.
- **Mix priorities:** Chord warmth, lead softness with presence, bass bounce, hat brightness control, vocal chop clarity.
- **Avoid/hybridize:** Avoid presenting Discoplug as a long-established genre; hybridize with French House filtering, Nu-Disco bass, or Pluggnb drum fills in transitions.

### UK Garage
- **Status/neighbours:** Established genre; neighbours 2-Step, Speed Garage, Future Garage, Bassline, Grime, House.
- **BPM/feel:** Start at 128–138 BPM; shuffled, skippy groove with swing and bass pressure.
- **Drums:** 2-step or 4x4 kick patterns, snare/clap on 2 and 4, heavily shuffled hats/shakers/rims; kick/snare can stay firmer while hats swing.
- **Bass:** Short round sub, warping bassline, or Reese-like movement; bass notes leave gaps for drums.
- **Harmony/melody/vocal:** R&B chords, Rhodes, chopped pitched vocals, organ stabs; vocal rhythm is percussive.
- **Signature/arrangement:** Groove and vocal chop establish identity, breakdown strips to chords/vocal, drop returns with bass variation.
- **FL build:** Piano Roll shuffle by shifting hats/shakers and shortening gates; slice vocals in Slicex and trigger chops; Channel Rack patterns for rim/shaker layers; Mixer sidechain bass lightly and keep sub mono.
- **Mix priorities:** Shuffle clarity, sub weight, vocal chop presence, hat brightness without harshness, drum transient separation.
- **Avoid/hybridize:** Avoid straight house hats with a garage label; hybridize with Future Garage atmosphere, Bassline aggression, or Tech House groove.

### Future Garage
- **Status/neighbours:** Established style; neighbours UK Garage, Dubstep, Ambient, Burial-style 2-step, Deep House.
- **BPM/feel:** Start at 128–140 BPM; spacious, melancholic garage rhythm with dubstep/ambient depth.
- **Drums:** Sparse 2-step kick/snare, shuffled hats, vinyl crackle, distant percussion; drums feel submerged and emotional.
- **Bass:** Deep sub swells, minimal bass notes, occasional Reese pressure; bass is atmosphere as much as groove.
- **Harmony/melody/vocal:** Minor pads, pitched vocal fragments, piano/Rhodes ghosts, rain/field textures; vocals are often unintelligible by design.
- **Signature/arrangement:** Slow reveal, long atmospheric sections, drop is a deepening rather than explosion, endings dissolve.
- **FL build:** Piano Roll sparse drum/bass patterns with microtiming; Edison/Slicex vocal fragments reversed and pitched; Mixer send reverb/delay with EQ; Playlist automation for filter, noise level, and sub swells.
- **Mix priorities:** Depth and space, sub control, vocal fragment emotion, crackle/noise balance, mono-compatible low end.
- **Avoid/hybridize:** Avoid generic lo-fi house or overbright garage drums; hybridize with Ambient texture, Dubstep sub pressure, or UK Garage vocal chops.

### Soulful House / Garage House
- **Status/neighbours:** Established house family; neighbours Deep House, Warehouse House, Gospel, Disco, UK Garage.
- **BPM/feel:** 120–128 BPM; warm, vocal, communal four-on-the-floor.
- **Drums:** Soft but firm kick, clap/snare, shuffled hats, tambourine, congas, and live-feeling percussion.
- **Bass:** Round electric or synth bass with syncopated passing notes and chord-root movement.
- **Harmony/melody/vocal:** Jazz/gospel seventh and ninth chords, Rhodes, piano, strings, full soulful lead vocal and choir responses.
- **Signature/arrangement:** Song or extended club arrangement with vocal verses, instrumental breaks, and call-and-response peaks.
- **FL build:** Program swung drums and bass in Piano Roll, layer Rhodes/piano/strings as Channels, comp lead and choir vocals, and arrange long Playlist sections.
- **Mix priorities:** Vocal warmth, bass roundness, chord clarity, hat shuffle, and mono-compatible low end.
- **Avoid/hybridize:** Avoid reducing it to a generic deep-house loop with a vocal chop; hybridize with Disco strings or Afro House percussion while keeping song and gospel harmony.

### Latin House
- **Status/neighbours:** Established house subgenre; neighbours Soulful House, Afro House, Tech House, Salsa, Tribal House.
- **BPM/feel:** 122–130 BPM; percussive, sunny, rolling club groove.
- **Drums:** Four-on-the-floor kick with congas, bongos, timbales, shaker, clave-aware accents, and offbeat hats.
- **Bass:** Rolling synth or electric bass locked to percussion, often anticipating chord changes.
- **Harmony/melody/vocal:** Piano montuno-like figures, brass stabs, Spanish or Portuguese vocal hooks, and bright minor/major vamps.
- **Signature/arrangement:** Groove-first DJ arrangement, percussion breaks, brass/vocal call-and-response, and filter lifts.
- **FL build:** Build clave/percussion patterns in Channel Rack, write montuno and bass in Piano Roll, chop cleared brass/vocal phrases in Slicex, and automate mutes in Playlist.
- **Mix priorities:** Percussion separation, bass roll, brass punch, vocal clarity, and controlled high-frequency density.
- **Avoid/hybridize:** Avoid sprinkling generic congas over tech house without clave logic; hybridize with Afro House or Tech House while preserving Latin rhythm and phrasing.

### Tropical House
- **Status/neighbours:** Established pop-house style; neighbours Deep House, Dance-Pop, Organic House, Future Bass.
- **BPM/feel:** 100–120 BPM; relaxed, melodic, sunlit, and song-led.
- **Drums:** Soft four-on-the-floor or light dance kick, shaker, rim/clap, gentle hats, and sparse percussion.
- **Bass:** Warm rounded sub or plucked bass following chord roots with simple syncopation.
- **Harmony/melody/vocal:** Major-key seventh/add9 chords, marimba/steel-drum-like plucks, muted guitar, sax or whistle hooks, and clear pop vocal.
- **Signature/arrangement:** Verse/pre-chorus/chorus with melodic payoff rather than aggressive EDM drop.
- **FL build:** Program pluck melody and bass in Piano Roll, use Channel Rack shaker patterns, layer guitar/keys, and automate gentle filter and reverb lifts.
- **Mix priorities:** Vocal and pluck clarity, warm low end, airy top, and uncluttered midrange.
- **Avoid/hybridize:** Avoid turning every tropical cue into a cliché or hiding weak songwriting under reverb; hybridize with Organic House or Dance-Pop while keeping relaxed groove.

### Lo-Fi House / Outsider House
- **Status/neighbours:** Established underground house style; neighbours Deep House, Chicago House, Breakbeat, Ambient House.
- **BPM/feel:** 110–128 BPM; dusty, intimate, imperfect, and loop-led.
- **Drums:** Crunchy drum-machine kick, worn hats, claps, sampled breaks, tape hiss, and slightly loose timing.
- **Bass:** Warm, blurred synth or sampled bass with simple root movement and saturation.
- **Harmony/melody/vocal:** Detuned pads, Rhodes, chopped soul/disco fragments, hazy vocals, and unresolved jazz chords.
- **Signature/arrangement:** Long loops, gradual filter movement, breakdowns, and DJ-friendly repetition.
- **FL build:** Chop cleared samples in Slicex, add controlled saturation/bit reduction in Mixer, humanize hats/bass in Piano Roll, and automate filters over Playlist blocks.
- **Mix priorities:** Dust without mud, kick weight, sample intelligibility, and mono compatibility.
- **Avoid/hybridize:** Avoid using lo-fi processing to conceal an unfinished groove; hybridize with Deep House harmony or Breakbeat drums while keeping intentional imperfection.

### Peak-Time / Driving Techno
- **Status/neighbours:** Established club-techno family; neighbours Bigroom Techno, Hardtechno, Melodic Techno, Industrial Techno.
- **BPM/feel:** 128–140 BPM; relentless, dark, main-room pressure.
- **Drums:** 909-style kick, rumble layer, offbeat hats, claps, rides, metallic percussion, and rolling fills.
- **Bass:** Driving offbeat or rolling synth bass, sub pressure, and short acid or rave motifs.
- **Harmony/melody/vocal:** Minor-key stabs, sirens, pads, spoken fragments, and tension-building arpeggios.
- **Signature/arrangement:** Long tension sections, breakdown, riser, and drop back into full kick/rumble.
- **FL build:** Layer kick and rumble Channels, sequence bass/stabs in Piano Roll, automate filters/reverb throws, and arrange energy blocks in Playlist.
- **Mix priorities:** Kick/rumble separation, controlled sub, hat drive, and fatigue management.
- **Avoid/hybridize:** Avoid copying Hardtechno distortion or Bigroom House drops without techno repetition; hybridize with Acid or Industrial textures while keeping driving pulse.

### Raw / Deep / Hypnotic Techno
- **Status/neighbours:** Established techno family; neighbours Detroit Techno, Dub Techno, Minimal Techno, EBM.
- **BPM/feel:** 125–140 BPM; stripped, loop-based, and trance-inducing without melodic excess.
- **Drums:** Dry kick, sparse hats, metallic percussion, toms, and evolving ghost hits.
- **Bass:** Deep rolling sub, short mono sequences, and bass as rhythm rather than hook.
- **Harmony/melody/vocal:** Short synth motifs, filtered noise, dub chords, field textures, and minimal vocal fragments.
- **Signature/arrangement:** Very long loops changed by muting, filtering, delay, and small pattern mutations.
- **FL build:** Build several near-identical Channel Rack patterns, automate Mixer filters/delays, use Patcher for evolving sequences, and arrange gradual Playlist changes.
- **Mix priorities:** Sub control, transient clarity, stereo movement, and long-term fatigue.
- **Avoid/hybridize:** Avoid adding festival risers every eight bars; hybridize with Dub Techno space or EBM bass while preserving hypnosis.

### Industrial Techno / EBM
- **Status/neighbours:** Established industrial dance family; neighbours Hardtechno, Electro, Darkwave, Indie Dance, Raw Techno.
- **BPM/feel:** 120–150 BPM; militant, mechanical, and confrontational.
- **Drums:** Distorted kick, metallic snare/clap, machine percussion, noise hits, and rigid hats.
- **Bass:** Sequenced saw/square bass, octave pulses, and aggressive filter envelopes.
- **Harmony/melody/vocal:** Cold synth stabs, shouted or processed vocals, sirens, samples, and minor-key sequences.
- **Signature/arrangement:** Repetitive verses/choruses or club loops with abrupt breaks and mechanical builds.
- **FL build:** Sequence bass and drums tightly in Piano Roll/Channel Rack, use distortion and parallel noise in Mixer, and automate filter cutoff by section.
- **Mix priorities:** Kick/bass aggression without total masking, vocal bite, and controlled harshness.
- **Avoid/hybridize:** Avoid random noise with no dance pulse; hybridize with Electro funk or Darkwave songwriting while keeping machine rhythm.

### Electroclash
- **Status/neighbours:** Historical electronic-pop style; neighbours Electro, Synthpop, Indie Dance, New Wave, Techno.
- **BPM/feel:** 115–135 BPM; cold, fashionable, ironic, and club-pop oriented.
- **Drums:** 808/909-style electro drums, claps, hats, and sparse machine percussion.
- **Bass:** Rubbery synth bass, octave pulses, and simple sequenced figures.
- **Harmony/melody/vocal:** Detached vocals, spoken hooks, analog synth stabs, glam/new-wave references, and minimal chords.
- **Signature/arrangement:** Verse/chorus or DJ loop with fashion-show breakdowns and chant hooks.
- **FL build:** Program electro drums and bass in Channel Rack/Piano Roll, layer analog-style synths, record dry vocal, and arrange pop sections in Playlist.
- **Mix priorities:** Dry vocal presence, bass rubber, synth edge, and spacious but controlled reverb.
- **Avoid/hybridize:** Avoid generic synthpop polish; hybridize with Indie Dance darkness or Electro breaks while keeping cold attitude.

### Hi-NRG
- **Status/neighbours:** Established disco-descendant genre; neighbours Eurodisco, Italo Disco, Eurobeat, Eurodance, Handz Up.
- **BPM/feel:** 120–145 BPM; urgent, glossy, and relentless.
- **Drums:** Four-on-the-floor drum-machine kick, clap/snare, steady hats, and electronic percussion.
- **Bass:** Sequenced octave or sixteenth-note synth bass driving every bar.
- **Harmony/melody/vocal:** Bright synth brass, piano, strings, dramatic pop vocals, and simple emotional chord loops.
- **Signature/arrangement:** Song form with intro, verse, chorus, instrumental break, and extended dance mix.
- **FL build:** Sequence octave bass and synth hooks in Piano Roll, layer drum-machine Channels, comp theatrical vocals, and arrange extended Playlist sections.
- **Mix priorities:** Bass pulse, vocal drama, bright synths, and kick clarity.
- **Avoid/hybridize:** Avoid slowing it into Italo Disco or speeding it into Eurobeat without changing riff/form; hybridize with Eurodance vocals while keeping Hi-NRG drive.

### Eurodisco
- **Status/neighbours:** Established European disco family; neighbours 1970s Disco, French Disco, Italo Disco, Hi-NRG, Synthpop.
- **BPM/feel:** 110–130 BPM; orchestral, melodic, and pop-oriented.
- **Drums:** Four-on-the-floor kick, snare/clap, offbeat hats, percussion, and sometimes early drum machines.
- **Bass:** Electric or synth bass with octave movement and melodic passing notes.
- **Harmony/melody/vocal:** Strings, horns, piano, synth pads, group vocals, and memorable European pop melodies.
- **Signature/arrangement:** Verse/chorus song form plus extended disco breaks and instrumental passages.
- **FL build:** Arrange rhythm section, strings, horns, and synths as separate Channels; write bass/vocal hooks in Piano Roll and extended sections in Playlist.
- **Mix priorities:** Orchestral width, vocal hook, bass movement, and bright but smooth top end.
- **Avoid/hybridize:** Avoid treating ABBA-like pop, French space disco, and Italo machine disco as identical; hybridize with Synthpop while keeping disco pulse.

### Boogie / Post-Disco
- **Status/neighbours:** Established post-disco family; neighbours 1970s Disco, Funk, City Pop, Electro, Early House.
- **BPM/feel:** 105–125 BPM; stripped, funky, electronic, and groove-led.
- **Drums:** Drum-machine or live kick/snare, claps, hats, congas, and syncopated percussion.
- **Bass:** Synth or electric bass with slap, octave jumps, muted notes, and melodic hooks.
- **Harmony/melody/vocal:** Rhodes, clavinet, synth pads, rhythm guitar, horn/string stabs, and soulful vocals.
- **Signature/arrangement:** Groove sections, vocal verses/choruses, instrumental breaks, and extended club edits.
- **FL build:** Program bass/guitar phrasing in Piano Roll, chop cleared funk fragments in Slicex, layer drum-machine and percussion Channels, and arrange mute-based Playlist sections.
- **Mix priorities:** Bass funk, snare/clap snap, keyboard clarity, and vocal warmth.
- **Avoid/hybridize:** Avoid full 1970s orchestral density; hybridize with City Pop harmony or Electro drums while keeping stripped post-disco groove.

### Future Funk
- **Status/neighbours:** Internet sample-culture genre; neighbours Vaporwave, French House, Nu-Disco, City Pop, Disco.
- **BPM/feel:** 115–135 BPM; bright, chopped, nostalgic, and danceable.
- **Drums:** House/disco four-on-the-floor, claps, hats, and chopped break accents.
- **Bass:** Funky sampled or synth bass with octave movement and sidechain bounce.
- **Harmony/melody/vocal:** Pitched disco/city-pop samples, string/guitar chops, vocal fragments, and jazzy chords.
- **Signature/arrangement:** Loop-based intro, groove, breakdown, and return; edits and filter lifts create peaks.
- **FL build:** Chop cleared or original disco-style material in Slicex, repitch slices in Piano Roll, add house drums, and automate filters/sidechain in Mixer.
- **Mix priorities:** Sample groove, bass bounce, vocal chop clarity, and phase-safe width.
- **Avoid/hybridize:** Avoid uncleared famous loops in commercial release and avoid calling every city-pop edit Future Funk; hybridize with French House filtering while keeping sample collage.

### Trance
- **Status/neighbours:** Established club family; branches include Uplifting, Progressive, Tech, Vocal, Hard, Raw, Deep, and Hypnotic Trance; neighbours Melodic Techno, Progressive House, Future Rave, Eurodance.
- **BPM/feel:** 128–145 BPM depending on branch; euphoric, driving, and long-form.
- **Drums:** Four-on-the-floor kick, offbeat open hats, claps, rides, rolling percussion, and long tension builds.
- **Bass:** Offbeat or rolling synth bass locked to kick; sub layer kept simple and mono-compatible.
- **Harmony/melody/vocal:** Minor-key supersaw chords, arpeggios, piano, pads, anthemic lead melody, and optional full vocal topline.
- **Signature/arrangement:** DJ intro, groove, breakdown with melody/vocal, build, climax, second breakdown or variation, outro.
- **FL build:** Program kick/bass/hats in Channel Rack and Piano Roll, layer detuned saws in Harmor/Sytrus or third-party synths, automate filter/reverb throws, and arrange long Playlist sections.
- **Mix priorities:** Kick/bass separation, supersaw width without mono collapse, lead clarity, and controlled reverb.
- **Avoid/hybridize:** Avoid generic festival supersaw with no long-form tension; hybridize with Melodic Techno darkness or Progressive House groove while naming the branch.

### Psytrance / Fullon
- **Status/neighbours:** Established psychedelic dance family; Fullon is the melodic, high-energy branch; neighbours Goa Trance, Progressive Psy, Tech Trance, Hard Dance.
- **BPM/feel:** 138–150 BPM for Fullon, wider range across Psytrance; driving, psychedelic, and relentless.
- **Drums:** Tight kick, offbeat hats, rolling percussion, FX fills, and frequent micro-edits.
- **Bass:** Fast rolling 16th-note bassline with precise envelope and root movement; sub and click layers separated.
- **Harmony/melody/vocal:** Squelchy FM leads, acid-like lines, arpeggios, ethnic or sci-fi samples, and melodic climaxes in Fullon.
- **Signature/arrangement:** Long intro, groove establishment, breaks, lead entrances, climax sections, and DJ outro.
- **FL build:** Program rolling bass in Piano Roll with short notes and velocity accents, layer FM/303-style leads, automate filters and delay throws, and arrange long Playlist energy blocks.
- **Mix priorities:** Bass envelope clarity, kick click, lead intelligibility, and stereo FX without low-end smear.
- **Avoid/hybridize:** Avoid random psychedelic FX over a generic trance loop; the rolling bass, kick shape, and lead grammar define the branch.

### Hitech / Hitech Fullon
- **Status/neighbours:** Psychedelic hard-dance branch; neighbours Fullon, Dark Psy, Hardcore, Speedcore, J-Core.
- **BPM/feel:** 160–200+ BPM depending on scene; extremely fast, dense, and glitchy.
- **Drums:** Relentless kick, rapid hats/percussion, glitch fills, and abrupt edits.
- **Bass:** Very fast rolling or chopped bass with tight envelopes; low end must remain readable at speed.
- **Harmony/melody/vocal:** High-speed FM leads, micro-melodies, psychedelic FX, and Fullon-style melodic climaxes in Hitech Fullon.
- **Signature/arrangement:** Shorter high-intensity sections, breaks for contrast, rapid lead changes, and controlled climax density.
- **FL build:** Program bass/drums in Piano Roll at exact grid values, use Edison/Slicex for micro-edits, layer FM leads, and arrange Playlist sections with frequent contrast.
- **Mix priorities:** Transient clarity at speed, mono sub, controlled distortion, and ear-fatigue management.
- **Avoid/hybridize:** Avoid merely speeding up Fullon; Hitech requires denser editing, faster bass grammar, and different arrangement density.

## 11B. Bass Music, Hard Dance, and Electronic Listening Cards

### UK Bass / Bassline
- **Status/neighbours:** Established UK club family; neighbours UK Garage, Grime, Bass House, Speed Garage.
- **BPM/feel:** Start 130–140 BPM, swung and forward-leaning; the groove should bounce rather than march.
- **Drums:** Tight kick, clipped snare/clap on 2 and 4 or shuffled 2-step variants, busy hats and shuffled percussion; leave pockets for bass answers.
- **Bass:** The lead instrument: warping square/saw bass, short organ-like stabs, pitch bends, call-and-response riffs, often with little sustained sub underneath.
- **Harmony/melody/vocal:** Sparse minor chords, rave stabs, chopped R&B vocals, MC phrases, sirens and short hooks; harmony supports the bass riff.
- **Signature/arrangement:** DJ-friendly intro, bass-led drop, breakdown with vocal or stab motif, second drop with altered bass rhythm; energy comes from bass movement.
- **FL build:** Make separate Channel Rack patterns for drums, bass riff A/B, stabs and vocal chops; draw bass pitch bends in Piano Roll, automate filter cutoff and distortion in the Mixer, then arrange call-and-response blocks in Playlist.
- **Mix priorities:** Keep bass centred and punchy, sidechain it lightly to kick, carve hats around vocal chops, and preserve transient bite over sub weight.
- **Avoid/hybridize:** Avoid generic four-on-the-floor Bass House; hybridize by importing Garage swing or Grime square-wave aggression while keeping the bass riff conversational.

### Grime
- **Status/neighbours:** Established London genre; neighbours UK Garage, Dubstep, Drill, Bassline.
- **BPM/feel:** Start around 140 BPM, tense, angular and sparse; half-time weight with nervous upper percussion.
- **Drums:** Hard kick and snare, clipped claps, metallic hats, sparse fills and sudden stops; silence is part of the rhythm.
- **Bass:** Square-wave sub stabs, reese-like growls, short 808-like hits and descending bass phrases that answer the MC.
- **Harmony/melody/vocal:** Cold minor-key synth lines, eski-style square melodies, strings or brass stabs; MC delivery is central, with space for 8/16-bar verses.
- **Signature/arrangement:** Instrumental intro, verse space, hook or reload moment, beat switches and abrupt drops; tracks often function as MC vehicles.
- **FL build:** Build a minimal Channel Rack kit, sequence square leads in Piano Roll with short notes and pitch drops, leave Playlist gaps for vocals, and use Mixer automation for filter sweeps and impact mutes.
- **Mix priorities:** Dry, upfront drums; controlled sub; vocal intelligibility above atmosphere; harsh synths should cut without masking consonants.
- **Avoid/hybridize:** Avoid filling every bar like EDM; hybridize with Drill slides or Bassline bounce only if the cold space and MC pocket remain.

### Dubstep
- **Status/neighbours:** Established bass genre; neighbours Deep Dubstep, Grime, Riddim, Melodic Dubstep, Drum & Bass.
- **BPM/feel:** Start 140–150 BPM with half-time drums; heavy, spacious and physical rather than fast.
- **Drums:** Deep kick, huge snare on beat 3, sparse hats, halftime groove, impact hits and silence before bass phrases.
- **Bass:** Sub sine plus modulated mid-bass: wobbles, growls, formant movement, pitch dives and rhythmic LFO patterns; bass phrases behave like riffs.
- **Harmony/melody/vocal:** Dark minor pads, sparse piano/strings, vocal fragments, movie-like atmospheres; melody often appears in breakdowns.
- **Signature/arrangement:** Atmospheric intro, build, bass drop with call-and-response phrases, breakdown, second drop with new bass articulation.
- **FL build:** Layer sub and mid-bass as separate Channels, write bass rhythms in Piano Roll, automate filter/LFO rate in Mixer or plugin macros, and use Playlist mute gaps to make drops breathe.
- **Mix priorities:** Mono-compatible sub, kick/snare transient clarity, controlled mid-bass harshness, and sidechain or volume shaping so bass does not erase drums.
- **Avoid/hybridize:** Avoid constant maximal bass with no rests; hybridize by adding melodic chords or DnB breaks while keeping half-time weight.

### Melodic Dubstep / Color Bass
- **Status/neighbours:** Established Dubstep branch; neighbours Future Bass, Melodic Bass, Color Bass, EDM Trap.
- **BPM/feel:** Start 140–160 BPM half-time; emotional and bright, with drops that sing as well as hit.
- **Drums:** Festival kick/snare, layered claps, bright hats, tom fills and impact percussion; drums frame chord movement.
- **Bass:** Chord-following bass with supersaw/color-bass layers, vocoder-like formants, pitch-bent leads and harmonic bass notes that track the progression.
- **Harmony/melody/vocal:** Major/minor emotional progressions, piano, guitar, strings, supersaw chords and full vocal hooks; melody is structural, not decoration.
- **Signature/arrangement:** Song-like intro and verse, pre-drop lift, melodic bass drop, stripped breakdown, final drop with added harmony or key change.
- **FL build:** Write chords first in Piano Roll, clone chord notes to bass Channels, layer color-bass synths in Channel Rack, automate chord width/filter in Mixer, and arrange vocal-led sections in Playlist.
- **Mix priorities:** Keep vocal and chord top line clear, glue bass harmonics to chords, tame supersaw fizz, and preserve sub under harmonic richness.
- **Avoid/hybridize:** Avoid treating it as Dubstep with random pretty chords; hybridize with Future Bass chord stacks only if bass still carries melodic information.

### Riddim
- **Status/neighbours:** Dubstep micro-branch; neighbours Tearout, Brostep, Deep Dubstep.
- **BPM/feel:** Start 140–150 BPM half-time; mechanical, repetitive and hypnotic.
- **Drums:** Minimal kick/snare, sparse hats, metallic percussion and long gaps; drums mark the grid for bass repetition.
- **Bass:** One or two distorted bass sounds repeated in rigid rhythmic cells, with small pitch/filter variations; repetition is the hook.
- **Harmony/melody/vocal:** Very sparse: alarms, vocal tags, dark pads, short samples; harmony is secondary to timbre and pattern.
- **Signature/arrangement:** Short intro, immediate riddim loop, subtle variations, fake-outs, second section with rhythm shifted rather than new melody.
- **FL build:** Create one bass Channel with several Piano Roll rhythm variants, use Playlist repetition deliberately, automate distortion/filter in small steps, and add impact samples only at phrase boundaries.
- **Mix priorities:** Consistent bass loudness, tight sub, controlled distortion fizz, and enough silence that repetition feels powerful rather than flat.
- **Avoid/hybridize:** Avoid overcomplicating with melodic drops; hybridize by changing bass rhythm or adding Grime space while preserving loop discipline.

### EDM Trap
- **Status/neighbours:** Festival bass hybrid; neighbours Hip-hop Trap, Dubstep, Future Bass, Hybrid Trap. Not the same as hip-hop trap: EDM Trap is drop-led, hip-hop trap is rapper/verse-led.
- **BPM/feel:** Start 140–160 BPM written tempo, half-time feel; cinematic builds and explosive drops.
- **Drums:** 808 kick/sub, sharp snare/clap, triplet and roll hats, snare builds, impacts and halftime drop groove.
- **Bass:** Long 808s, distorted sub drops, brass-like bass stabs and synth bass riffs that answer the lead.
- **Harmony/melody/vocal:** Minor-key brass, strings, plucks, chant vocals, rap fragments or sung hooks; melody often becomes a festival riff.
- **Signature/arrangement:** Intro hook, riser/build, drop with lead riff and 808, breakdown, second drop with variation; sections are designed for crowd impact.
- **FL build:** Sequence hat rolls and 808 slides in Piano Roll, layer brass/lead Channels, automate risers and filter openings in Mixer, and arrange build/drop contrast clearly in Playlist.
- **Mix priorities:** 808 pitch clarity, snare crack, lead presence, controlled brass harshness and mono low end.
- **Avoid/hybridize:** Avoid making a beat with only a loop and calling it EDM Trap; hybridize with Dubstep bass or Future Bass chords while keeping drop architecture.

### Drum & Bass
- **Status/neighbours:** Established UK genre; neighbours Jungle, Liquid, Neurofunk, Jump Up, Dancefloor DnB.
- **BPM/feel:** Start 170–176 BPM; fast, rolling and precise, with bass moving in longer phrases beneath busy drums.
- **Drums:** Two-step kick/snare, layered breaks, ghost snares, rides and hats; modern DnB drums are tight, engineered and repetitive.
- **Bass:** Reese bass, rolling sub, neuro growls, jump-up wobbles or liquid sine bass; bass design often carries identity.
- **Harmony/melody/vocal:** Liquid uses jazz chords and soul vocals; neuro uses dark atmospheres; dancefloor uses anthemic synths and vocal hooks.
- **Signature/arrangement:** DJ intro, drop, breakdown, second drop, outro; long rolling sections reward small drum/bass variations.
- **FL build:** Layer break slices and one-shot drums in Channel Rack, write Reese notes long in Piano Roll, automate bass filter movement in Mixer, and arrange 16/32-bar rolling blocks in Playlist.
- **Mix priorities:** Snare snap, kick/sub separation, bass width controlled above sub, hats bright but not fatiguing.
- **Avoid/hybridize:** Avoid confusing it with Jungle by using only chopped Amen and ragga samples; hybridize with Jungle breaks while keeping modern two-step precision.

### Jungle
- **Status/neighbours:** Established ancestor/sibling of Drum & Bass; neighbours Breakbeat Hardcore, Ragga Jungle, Dub, Dancehall.
- **BPM/feel:** Start 160–175 BPM; rough, swung and soundsystem-led, with drums racing over half-speed bass.
- **Drums:** Chopped Amen, Think and Apache breaks, rearranged snare rolls, ghost hits, rides and constantly changing break edits; sampled drums are the lead texture.
- **Bass:** Deep reggae/dub sub, melodic basslines at half speed, occasional Reese pressure; bass grooves rather than growls continuously.
- **Harmony/melody/vocal:** Ragga MC samples, dub sirens, soul fragments, atmospheric pads, piano stabs and reggae chords.
- **Signature/arrangement:** Break-led intro, bass drop, MC/sample hooks, break switches and rewind-friendly impacts; less polished than modern DnB.
- **FL build:** Slice breaks in Slicex or Playlist audio, trigger rearranged hits from Channel Rack/Piano Roll, pitch selected slices, layer sub bass separately, and keep edits visibly human rather than quantizing everything flat.
- **Mix priorities:** Break crunch and snare character, warm sub, sample grit preserved, MC fragments upfront.
- **Avoid/hybridize:** Avoid calling any fast breakbeat Jungle; hybridize with modern DnB bass design only if chopped breaks and dub/ragga roots remain audible.

### Breakbeat / Big Beat
- **Status/neighbours:** Established break-led family; neighbours Jungle, Electro, Trip Hop, Funk, Rock.
- **BPM/feel:** Start 120–140 BPM; funky, chunky and swaggering, with sampled-drum energy.
- **Drums:** Funk breaks, big kick/snare layers, tambourines, fills and loop chops; Big Beat exaggerates size and compression.
- **Bass:** Acid lines, funk bass, distorted synth bass or simple sub riffs locking to break accents.
- **Harmony/melody/vocal:** Guitar riffs, brass stabs, vocal shouts, scratch samples, rave synths and pop hooks.
- **Signature/arrangement:** Loop-based verses, breakdowns with filters, drop returns, sample collage and rock-like peaks.
- **FL build:** Chop breaks in Slicex, layer one-shot kick/snare in Channel Rack, sequence bass around break accents in Piano Roll, and use Playlist mutes/filter automation for arrangement turns.
- **Mix priorities:** Drum loop punch, bass not masking break ghost notes, sample grit balanced with modern low end.
- **Avoid/hybridize:** Avoid straight four-on-the-floor; hybridize with Electro or Hip-hop if break swing remains central.

### Glitch Hop
- **Status/neighbours:** Bass/funk hybrid; neighbours Dubstep, Funk, IDM, Breakbeat, Electro.
- **BPM/feel:** Start 100–115 BPM; funky half-time bounce with robotic edits.
- **Drums:** Punchy kick/snare, glitch fills, stuttered hats, reversed hits and stop-start edits.
- **Bass:** Wobbling funk bass, talkbox-like synths, squelchy leads and sub notes that bounce with drums.
- **Harmony/melody/vocal:** Funk chords, brass stabs, vocoder phrases, chopped vocals and playful synth riffs.
- **Signature/arrangement:** Groove sections interrupted by glitch breaks, bass solos, sample jokes and sudden tempo-feel tricks.
- **FL build:** Write drum/bass groove in Channel Rack, add glitch edits as Playlist audio chops or Gross Beat-style automation, automate bass filter in Mixer, and keep edits rhythmically intentional.
- **Mix priorities:** Funk transient clarity, bass character without mud, glitch effects audible but not destroying groove.
- **Avoid/hybridize:** Avoid random glitching over a weak groove; hybridize with Electro funk or Dubstep bass while preserving bounce.

### Midtempo Bass
- **Status/neighbours:** Bass hybrid; neighbours Electro House, Dubstep, Industrial, Synthwave, EBM.
- **BPM/feel:** Start 90–115 BPM; heavy, marching and cinematic, often four-on-the-floor or halftime stomp.
- **Drums:** Huge kick, metallic snare/clap, industrial percussion, tom patterns and sparse hats.
- **Bass:** Distorted Reese-like bass, electro basslines, growls and sub pulses synchronized to kick.
- **Harmony/melody/vocal:** Dark synth arps, minor pads, robotic vocals, guitar-like riffs and trailer atmospheres.
- **Signature/arrangement:** Slow-build intro, stomping drop, breakdown with atmosphere, heavier second drop; weight comes from tempo space.
- **FL build:** Layer kick and bass Channels with sidechain in Mixer, sequence bass rhythm in Piano Roll, automate distortion/filter, and arrange long tension blocks in Playlist.
- **Mix priorities:** Kick/bass separation, controlled distortion, wide synths above mono low end, impact without mud.
- **Avoid/hybridize:** Avoid speeding it into Electro House; hybridize with Industrial or Synthwave if the stomp remains.

### Jersey Club
- **Status/neighbours:** Established regional club genre; neighbours Baltimore Club, Ballroom, Bounce, UK Garage, Pop edits.
- **BPM/feel:** Start 130–145 BPM; bouncy, repetitive and dance-command driven.
- **Drums:** Signature kick pattern with triplet/bounce feel, bed-squeak samples, claps, chopped percussion and sparse hats.
- **Bass:** Simple sub or 808 support; rhythm and samples matter more than complex bass design.
- **Harmony/melody/vocal:** Chopped pop/R&B vocals, chant phrases, piano loops, dance instructions and repetitive hooks.
- **Signature/arrangement:** Loop-first structure, vocal chop hook, drum pattern variations, breaks for dance moves, short high-energy sections.
- **FL build:** Program the kick pattern precisely in Channel Rack, chop vocals in Slicex/Playlist, repeat hook blocks with small edits, and use Mixer delay throws on vocal fragments.
- **Mix priorities:** Kick pattern clarity, vocal chop intelligibility, squeak/sample transients not piercing, sub simple and tight.
- **Avoid/hybridize:** Avoid generic trap drums; hybridize with K-Pop or R&B samples while keeping Jersey kick grammar.

### Baltimore Club
- **Status/neighbours:** Established regional club genre; neighbours Jersey Club, House, Breakbeat, Ghetto House.
- **BPM/feel:** Start 125–135 BPM; raw, loop-heavy and relentless.
- **Drums:** Broken kick patterns, hard claps/snares, breakbeat fragments, whistle/siren samples and repetitive percussion.
- **Bass:** Short bass stabs or simple sub; drums and chops dominate.
- **Harmony/melody/vocal:** Chopped soul/pop vocals, call-and-response phrases, minimal chords and sample loops.
- **Signature/arrangement:** DJ-tool loops, abrupt chops, repeated hooks, breakdowns built from muting layers rather than harmonic development.
- **FL build:** Build loop patterns in Channel Rack, chop samples in Playlist/Slicex, arrange by layer mutes, and automate filters for DJ transitions.
- **Mix priorities:** Raw drum punch, sample loop clarity, controlled harshness, mono-compatible low end.
- **Avoid/hybridize:** Avoid polishing away the roughness; hybridize into Jersey Club by tightening kick bounce and vocal repetition.

### Ballroom / Vogue
- **Status/neighbours:** Club/dance culture genre; neighbours House, Baltimore/Jersey Club, Deconstructed Club, Techno.
- **BPM/feel:** Start 120–135 BPM; commanding, repetitive and runway-focused.
- **Drums:** Four-on-the-floor or club kick, sharp claps, crash/whistle cues, ha crashes and percussive accents for poses/dips.
- **Bass:** Pulsing house bass, sub stabs or minimal basslines that leave room for chants and crashes.
- **Harmony/melody/vocal:** Chant vocals, category calls, diva samples, dramatic strings/piano stabs and repetitive hooks.
- **Signature/arrangement:** Beat for walking, chant sections, crash-led climaxes, breakdowns for categories; structure serves dance and competition.
- **FL build:** Sequence kick/clap/crash cues in Channel Rack, place chant chops in Playlist, automate reverb throws in Mixer, and arrange pose-hit accents explicitly.
- **Mix priorities:** Crash impact without harshness, chant clarity, kick consistency, dramatic space.
- **Avoid/hybridize:** Avoid treating it as generic House with a vocal sample; hybridize with Deconstructed Club only while respecting Ballroom culture and dance function.

### Footwork / Juke
- **Status/neighbours:** Chicago dance genre; neighbours Jersey Club, Ghetto House, Jungle, Breakbeat.
- **BPM/feel:** Start 155–165 BPM; frantic, syncopated and battle-oriented.
- **Drums:** Rapid kick patterns, triplet subdivisions, claps, tom-like hits, chopped breaks and sudden rhythmic displacements.
- **Bass:** Deep sub pulses, 808 hits or sparse bass notes that leave room for drum complexity.
- **Harmony/melody/vocal:** Chopped soul/jazz samples, repeated vocal phrases, sparse chords and battle chants.
- **Signature/arrangement:** Loop battles, drum variations, sample hooks, abrupt switches; dancers drive the form.
- **FL build:** Program complex kick/clap patterns in Piano Roll, chop samples in Slicex, use Playlist blocks for battle rounds, and keep sub Channels separate for control.
- **Mix priorities:** Drum pattern intelligibility at speed, sub weight without blur, sample chops clear.
- **Avoid/hybridize:** Avoid straight DnB drums; hybridize with Jungle breaks or Jersey bounce if footwork syncopation stays central.

### Deconstructed Club
- **Status/neighbours:** Experimental club label; neighbours Ballroom, Industrial, IDM, Hyperpop, Grime.
- **BPM/feel:** Variable, often 100–150 BPM with unstable feel; anti-groove, tense and sculptural.
- **Drums:** Broken club kicks, metallic hits, silence, sudden impacts, distorted percussion and non-repeating patterns.
- **Bass:** Sub drones, distorted bass shards, low synth pulses and negative space rather than continuous basslines.
- **Harmony/melody/vocal:** Fragmented vocals, alarms, strings, noise, samples and dissonant synth gestures.
- **Signature/arrangement:** Collage structure, false drops, abrupt cuts, tension without conventional release; club signifiers are dismantled.
- **FL build:** Arrange audio fragments directly in Playlist, resample Channels into audio, automate distortion/reverb in Mixer, and use silence/mutes as compositional events.
- **Mix priorities:** Impact and space over loudness, controlled harsh frequencies, sub events intentional and mono-safe.
- **Avoid/hybridize:** Avoid random noise with no club references; hybridize with Ballroom or Grime fragments while preserving rupture.

### Hardstyle
- **Status/neighbours:** Established hard dance genre; neighbours Rawstyle, Euphoric Hardstyle, Hardcore, Handz Up.
- **BPM/feel:** Start 145–155 BPM; powerful, anthemic and kick-led.
- **Drums:** Distorted pitched kick with long tail, claps/snares in builds, screeches and impact FX; kick is both drum and bass.
- **Bass:** Reverse bass or kick tail carries low end; separate sub must support rather than fight the kick pitch.
- **Harmony/melody/vocal:** Euphoric supersaw leads, minor/major anthem melodies, emotional vocals, choir/piano breakdowns.
- **Signature/arrangement:** Intro kick, mid-intro, melodic break, climax with lead+kick, anti-drop or raw section, outro.
- **FL build:** Design kick layers in Channel Rack/audio, tune kick tail notes in Piano Roll, layer lead supersaws, sidechain pads in Mixer, and arrange climax blocks in Playlist.
- **Mix priorities:** Kick pitch/tail clarity, lead brightness without masking kick, sub controlled, screeches placed behind main hook.
- **Avoid/hybridize:** Avoid using a normal EDM kick plus separate bassline; hybridize with Rawstyle screeches or Hardcore speed while keeping pitched-kick identity.

### Happy Hardcore
- **Status/neighbours:** Established rave/hardcore branch; neighbours UK Hardcore, J-Core, Handz Up, Eurodance.
- **BPM/feel:** Start 160–180 BPM; euphoric, bouncy and relentlessly cheerful.
- **Drums:** Hard four-on-the-floor kick, claps, rave hats, snare rolls and breakbeat fills.
- **Bass:** Offbeat bouncing bass, simple sub/saw bass and octave patterns that lift the kick.
- **Harmony/melody/vocal:** Bright piano chords, major-key hooks, pitched-up vocals, supersaw leads and sentimental melodies.
- **Signature/arrangement:** Rave intro, piano/vocal break, euphoric drop, second break, final lift; joy is structural.
- **FL build:** Sequence offbeat bass in Piano Roll, layer piano and supersaw Channels, chop/pitch vocals in Playlist, automate filter lifts in Mixer.
- **Mix priorities:** Kick punch, vocal brightness controlled, piano/lead separation, bass bounce not muddy.
- **Avoid/hybridize:** Avoid dark Gabber distortion as the main mood; hybridize with J-Core samples or Eurodance vocals while keeping euphoria.

### Gabber
- **Status/neighbours:** Established Rotterdam hardcore; neighbours Hardcore, Terrorcore, Speedcore, Industrial Hardcore.
- **BPM/feel:** Start 160–200 BPM; brutal, distorted and confrontational.
- **Drums:** Extremely distorted kick as main instrument, sparse hats/claps, industrial percussion and abrupt fills.
- **Bass:** Kick distortion creates bass; additional sub is minimal and must not soften the kick.
- **Harmony/melody/vocal:** Dark synth stabs, hoovers, shouts, movie samples, sirens and minimal melody.
- **Signature/arrangement:** Kick assault, breakdown with sample/atmosphere, return heavier; repetition and distortion are the drama.
- **FL build:** Create kick from layered sine/distortion Channels or audio, sequence kick pitches sparingly, automate distortion/filter in Mixer, and arrange stark Playlist blocks.
- **Mix priorities:** Kick distortion controlled for translation, harsh mids tamed, sub not bloated, samples cut through.
- **Avoid/hybridize:** Avoid euphoric Hardstyle leads; hybridize with Industrial noise or Breakcore edits while keeping kick dominance.

### Frenchcore
- **Status/neighbours:** Hardcore branch; neighbours Hardstyle, Gabber, Tekno, Hardtek.
- **BPM/feel:** Start 190–210 BPM; fast, bouncy and distorted but often playful.
- **Drums:** Distorted kick with strong punch, offbeat energy, claps/hats and rave fills.
- **Bass:** Kick tail and bouncing bass movement; low end is aggressive but rhythmic.
- **Harmony/melody/vocal:** Melodic leads, vocal chops, rave stabs, humorous samples and anthemic hooks can appear.
- **Signature/arrangement:** Fast intro, melodic break, kick-driven climax, variation drops; speed plus bounce distinguishes it from Gabber darkness.
- **FL build:** Tune kick layers, sequence bass/lead patterns in Piano Roll, automate pitch/filter movement, and arrange short high-energy Playlist sections.
- **Mix priorities:** Kick definition at speed, lead clarity, distortion not masking hats, controlled sub.
- **Avoid/hybridize:** Avoid merely speeding up Hardstyle; hybridize with J-Core melody or Gabber brutality while keeping bounce.

### Makina
- **Status/neighbours:** Spanish hard dance branch; neighbours Happy Hardcore, UK Hardcore, Eurodance, Hardstyle.
- **BPM/feel:** Start 150–170 BPM; fast, melodic and bouncy.
- **Drums:** Hard kick, claps, rave hats, snare rolls and energetic fills.
- **Bass:** Offbeat or rolling bass, simple synth bass supporting melodic leads.
- **Harmony/melody/vocal:** Bright synth melodies, piano, female vocals, emotional minor/major hooks and rave chords.
- **Signature/arrangement:** Melodic intro, vocal break, energetic drop, second melody variation; songfulness at hardcore speed.
- **FL build:** Write lead/vocal hooks in Piano Roll, layer supersaw/piano Channels, sequence offbeat bass, automate risers in Mixer and arrange verse/drop blocks in Playlist.
- **Mix priorities:** Lead/vocal presence, kick punch, bass bounce, bright top end controlled.
- **Avoid/hybridize:** Avoid Gabber-level darkness; hybridize with Eurodance vocals or J-Core speed while keeping melodic bounce.

### UK Hardcore / Freeform
- **Status/neighbours:** UK hard dance family; neighbours Happy Hardcore, J-Core, Hardstyle, Freeform Hardcore.
- **BPM/feel:** Start 165–180 BPM; euphoric but harder and more rave-technical than Happy Hardcore.
- **Drums:** Pounding kick, breakbeat layers, rave hats, snare rolls and complex fills.
- **Bass:** Offbeat bass, rolling basslines, acid lines in Freeform, sub support under kick.
- **Harmony/melody/vocal:** Supersaw anthems, piano, female vocals, acid synths and darker Freeform atmospheres.
- **Signature/arrangement:** DJ intro, breakdown, euphoric climax, Freeform sections with acid/techno tension, final lift.
- **FL build:** Layer kick/break Channels, sequence acid bass in Piano Roll with cutoff automation, stack lead/vocal Channels, and arrange long DJ-friendly Playlist sections.
- **Mix priorities:** Kick/bass separation, lead anthem width, acid resonance controlled, vocal clarity.
- **Avoid/hybridize:** Avoid generic Hardstyle tempo/feel; hybridize with J-Core samples or Freeform acid while keeping UK rave lift.

### J-Core
- **Status/neighbours:** Japanese hardcore/doujin culture; neighbours Happy Hardcore, UK Hardcore, Denpa, Eurobeat, Rhythm Game Music.
- **BPM/feel:** Start 170–200 BPM; hyperactive, cute/chaotic and sample-dense.
- **Drums:** Hard kick, breakbeat chops, rave hats, snare rolls, game/anime sample hits and abrupt fills.
- **Bass:** Offbeat bass, distorted kick support, simple sub/saw patterns under dense samples.
- **Harmony/melody/vocal:** Anime/game samples, denpa vocals, bright synth leads, piano, chiptune arps and meme hooks; rights/clearance matter for samples.
- **Signature/arrangement:** Collage intro, sample hook, euphoric drop, breakdown with jokes/references, final overload; doujin/event context is part of identity.
- **FL build:** Chop samples in Slicex/Playlist, sequence kick/bass/lead Channels, automate pitch/filter throws in Mixer, and arrange rapid section changes without losing grid clarity.
- **Mix priorities:** Sample intelligibility, kick punch, lead brightness, controlled chaos and mono low end.
- **Avoid/hybridize:** Avoid treating it as merely fast Happy Hardcore; hybridize with Denpa or Eurobeat while keeping Japanese doujin/sample culture.

### Hard Bass / Donk
- **Status/neighbours:** Russian/European pumping house family; neighbours Donk, Hard House, Bounce, Eurodance.
- **BPM/feel:** Start 140–160 BPM; pumping, repetitive and deliberately blunt.
- **Drums:** Hard four-on-the-floor kick, claps, hats and simple percussion; groove is a pump, not swing.
- **Bass:** Metallic donk bass on offbeats, short pitched FM/sine hits, repetitive bass riff as hook.
- **Harmony/melody/vocal:** Simple synth leads, Russian pop/rap samples, chant vocals, rave stabs and minimal chords.
- **Signature/arrangement:** Immediate pump, vocal/sample hook, breakdown, donk return; repetition and meme energy drive form.
- **FL build:** Synthesize donk as short FM/sine Channel, sequence offbeat pattern in Piano Roll, sidechain pads lightly in Mixer, and arrange loop blocks with vocal chops in Playlist.
- **Mix priorities:** Donk pitch clarity, kick pump, vocal sample upfront, avoid bass mud between offbeats.
- **Avoid/hybridize:** Avoid complex bass design; hybridize with Bounce or Eurodance hooks while keeping donk grammar.

### Handz Up
- **Status/neighbours:** German commercial hard dance; neighbours Eurodance, Dancecore, Happy Hardcore, Hardstyle. Its lineage includes Euro-Trance/Hard Trance, but its commercial vocal/chorus form separates it from club Trance.
- **BPM/feel:** Start 140–150 BPM; uplifting, pop-song driven and hands-in-the-air.
- **Drums:** Hard four-on-the-floor kick, claps, open hats, snare builds and simple rave percussion.
- **Bass:** Offbeat saw bass, octave bass or pumping bass supporting vocal/lead hooks.
- **Harmony/melody/vocal:** Catchy female/male pop vocals, supersaw leads, piano chords, singalong choruses and simple emotional progressions.
- **Signature/arrangement:** Verse, chorus, synth hook, breakdown, final chorus; song form matters more than DJ minimalism.
- **FL build:** Write vocal/lead hook first, sequence offbeat bass in Piano Roll, layer supersaw/piano Channels, automate builds in Mixer, and arrange pop sections in Playlist.
- **Mix priorities:** Vocal and lead hook upfront, kick/bass pump controlled, bright supersaws not harsh.
- **Avoid/hybridize:** Avoid presenting it as generic Trance; hybridize with Eurodance pop structure or Happy Hardcore bounce while keeping the Hands Up chorus form.

### Eurodance
- **Status/neighbours:** Established European pop-dance; neighbours Handz Up, Eurobeat, House, Hi-NRG, Dance-Pop.
- **BPM/feel:** Start 120–145 BPM; bright, direct and chorus-led.
- **Drums:** Four-on-the-floor kick, claps/snares, open hats, simple percussion and dance builds.
- **Bass:** Offbeat bass, octave bass or simple synth basslines locking to kick.
- **Harmony/melody/vocal:** Female sung chorus, male rap verse in classic form, piano/synth chords, catchy minor/major hooks.
- **Signature/arrangement:** Intro riff, verse/rap, pre-chorus, big chorus, synth break, repeat; pop accessibility is core.
- **FL build:** Sequence piano/synth riff in Piano Roll, layer vocal Channels, program offbeat bass, automate filter/riser in Mixer, arrange verse/chorus blocks in Playlist.
- **Mix priorities:** Vocal hook clarity, kick/bass pump, synth riff presence, controlled brightness.
- **Avoid/hybridize:** Avoid modern festival drop maximalism; hybridize with Handz Up speed or Nu-Disco groove while keeping pop chorus.

### Eurobeat
- **Status/neighbours:** Japanese/European dance genre; neighbours Italo Disco, Hi-NRG, J-Core, Anison, Rhythm Game Music. Reference aliases include Dave Rodgers and Max Coveri; alias singers can change by period.
- **BPM/feel:** Start 145–165 BPM; frantic, driving and melodic.
- **Drums:** Fast four-on-the-floor kick, sharp snare/clap, busy hats, tom fills and synth-brass accents.
- **Bass:** Octave/offbeat synth bass, driving eighth-note patterns and simple root movement.
- **Harmony/melody/vocal:** Dramatic synth riffs, brass stabs, piano, high-energy vocals, minor-key hooks and call-and-response phrases.
- **Signature/arrangement:** Riff intro, verse, bridge, explosive chorus, synth break, repeat; riff and chorus compete as hooks.
- **FL build:** Write riff and bass in Piano Roll with tight quantization, layer brass/synth Channels, sequence fills in Channel Rack, automate filter lifts in Mixer and arrange song sections in Playlist.
- **Mix priorities:** Riff/vocal clarity, kick drive, bass octave definition, bright synths controlled.
- **Avoid/hybridize:** Avoid slow Italo Disco pacing; hybridize with J-Core speed or Anison songwriting while keeping driving riff.

### Synthwave
- **Status/neighbours:** Retro electronic genre; neighbours Outrun, Darksynth, Dreamwave, Italo Disco, Synthpop.
- **BPM/feel:** Start 85–120 BPM; nostalgic, cinematic and grid-straight, with Darksynth faster/heavier.
- **Drums:** Gated reverb snare, LinnDrum-style kick/claps, electronic toms, steady hats; drums evoke 1980s production.
- **Bass:** Pulsing eighth-note analog bass, octave bass, arpeggiated basslines and warm sub support.
- **Harmony/melody/vocal:** Chorus pads, analog arps, bright leads, sax/guitar gestures, minor-key nostalgia and occasional vocoder/pop vocals.
- **Signature/arrangement:** Cinematic intro, groove section, lead theme, breakdown, final theme; mood and imagery matter.
- **FL build:** Sequence bass pulse/arp in Piano Roll, layer pad/lead Channels with chorus/reverb in Mixer, automate filter movement, and arrange theme blocks in Playlist.
- **Mix priorities:** Warm low mids, gated snare size, pad width, lead nostalgia without harsh digital fizz.
- **Avoid/hybridize:** Avoid modern EDM drops; hybridize with Darksynth distortion or Dreamwave softness while keeping retro grammar.

### Electro / Electrofunk
- **Status/neighbours:** Established funk/machine genre; neighbours Detroit Electro, Miami Bass, Breakbeat, Hip-hop, Techno. Electro is not Electro House: Electro is breakbeat/funk and drum-machine based; Electro House is four-on-the-floor club house.
- **BPM/feel:** Start 120–140 BPM; robotic funk, syncopated and spacious.
- **Drums:** TR-808-style kick, snare, cowbell, hats and handclaps in broken funk patterns; space between hits is essential.
- **Bass:** Deep 808 bass, synth funk bass, short sub notes and robotic bass riffs.
- **Harmony/melody/vocal:** Vocoder/robot vocals, sparse synth stabs, Kraftwerk-like melodies, funk chords and sci-fi effects.
- **Signature/arrangement:** Loop groove, vocoder hook, breakdowns with drum-machine solos, bass variations; funk minimalism drives form.
- **FL build:** Program 808 kit in Channel Rack with syncopated Piano Roll placement, sequence vocoder/synth Channels, automate delay/filter in Mixer, and arrange loop variations in Playlist.
- **Mix priorities:** 808 weight, drum-machine transient clarity, vocoder intelligibility, sparse mix with intentional space.
- **Avoid/hybridize:** Avoid four-on-the-floor Electro House saws; hybridize with Breakbeat or Miami Bass while keeping machine funk.

### IDM / Glitch
- **Status/neighbours:** Experimental electronic family; neighbours Ambient, Breakcore, Glitch Hop, Electronica, Autechre/Aphex-style listening music.
- **BPM/feel:** Variable 80–180 BPM; intricate, unstable and listening-focused rather than DJ-functional.
- **Drums:** Micro-edited hits, irregular patterns, granular fragments, silence, reversed percussion and algorithmic-feeling rhythms.
- **Bass:** Sub pulses, FM bass, resonant synth tones or bass as texture rather than continuous groove.
- **Harmony/melody/vocal:** Detuned pads, music-box melodies, granular vocals, dissonant fragments and evolving timbres.
- **Signature/arrangement:** Through-composed evolution, sudden transformations, motif mutation and sound-design narrative.
- **FL build:** Generate patterns in Channel Rack/Piano Roll, resample to Playlist audio, chop/granularize fragments, automate effects in Mixer, and arrange by timbral events rather than drops.
- **Mix priorities:** Detail clarity, dynamic range, controlled harshness, stereo movement intentional and mono-safe low events.
- **Avoid/hybridize:** Avoid random glitch over generic chords; hybridize with Ambient melody or Breakcore drums while keeping compositional intent.

### Ambient / Downtempo
- **Status/neighbours:** Listening/chill family; neighbours Chillout, Trip Hop, Dub Techno, New Age, Electronica.
- **BPM/feel:** Ambient often beatless or 60–100 BPM; Downtempo start 70–110 BPM, slow, spacious and immersive.
- **Drums:** Soft kick, brushed/looped breaks, shakers, dub delays or no drums; percussion is texture.
- **Bass:** Warm sub, dub bass, soft synth bass or low piano notes; bass supports atmosphere.
- **Harmony/melody/vocal:** Pads, piano, guitar, field recordings, slow chord changes, breathy vocals and melodic fragments.
- **Signature/arrangement:** Slow evolution, long fades, motif return, dynamic swells; form is environmental.
- **FL build:** Layer pad/piano Channels, use long Playlist audio clips and automation, send reverb/delay buses in Mixer, and arrange gradual layer entrances rather than drops.
- **Mix priorities:** Depth, low-noise clarity, gentle transients, controlled reverb mud, translation at low volume.
- **Avoid/hybridize:** Avoid club loudness and dense drums; hybridize with Trip Hop groove or Dub Techno chords while preserving space.

### Trip Hop
- **Status/neighbours:** Bristol/downtempo genre; neighbours Hip-hop, Dub, Ambient, Breakbeat, Neo-Soul.
- **BPM/feel:** Start 70–100 BPM; smoky, heavy and cinematic.
- **Drums:** Dusty breakbeats, deep kick, snare with space, vinyl texture, slow fills and dub echoes.
- **Bass:** Deep dub sub, simple basslines, 808-like weight or live-feel bass.
- **Harmony/melody/vocal:** Minor piano/strings, Rhodes, guitar, soul/jazz samples, intimate female vocals or rap.
- **Signature/arrangement:** Loop groove, vocal verse, atmospheric breakdown, heavier return; mood and texture dominate.
- **FL build:** Chop dusty breaks in Slicex, layer sub/piano Channels, sequence sparse chords in Piano Roll, automate dub delay/reverb in Mixer and arrange slow Playlist sections.
- **Mix priorities:** Drum dust and weight, vocal intimacy, sub warmth, reverb depth without washing rhythm.
- **Avoid/hybridize:** Avoid Lo-Fi HipHop cheerfulness or EDM builds; hybridize with Neo-Soul chords or Dub effects while keeping darkness.

### Wave / Hardwave / Witch House
- **Status/neighbours:** Internet bass/aesthetic family; neighbours Trap, Ambient, Witch House, Hardwave, Phonk, Cloud Rap.
- **BPM/feel:** Start 120–150 BPM half-time or slower; ethereal, dark and submerged, Hardwave harder and more drop-led.
- **Drums:** Trap hats, sparse kick/snare, reverb-heavy claps, slowed percussion and atmospheric impacts.
- **Bass:** Deep 808/sub, distorted Hardwave bass, dark synth bass and long low notes.
- **Harmony/melody/vocal:** Detuned pads, chopped ethereal vocals, minor arps, occult/dream imagery, slowed samples.
- **Signature/arrangement:** Atmospheric intro, submerged drop, breakdown, heavier Hardwave section; aesthetic and space are central.
- **FL build:** Layer pad/vocal chop Channels, sequence 808 slides in Piano Roll, automate reverb/filter in Mixer, and arrange slow tension blocks in Playlist.
- **Mix priorities:** Sub depth, vocal ghostliness, controlled reverb, Hardwave bass impact without losing atmosphere.
- **Avoid/hybridize:** Avoid generic trap beat with reverb; hybridize with Ambient or Phonk while keeping submerged darkness.

### Bubblegum Bass / PC Music
- **Status/neighbours:** Hyperpop precursor/microgenre; neighbours PC Music, Hyperpop, Electro Pop, Trance-pop references, Club Pop.
- **BPM/feel:** Start 130–160 BPM; glossy, artificial, cute and hyper-compressed.
- **Drums:** Club kick, sharp claps, plastic percussion, rapid fills and exaggerated pop drums.
- **Bass:** Rubber synth bass, sub pulses, bright bass stabs and chord-following low synths.
- **Harmony/melody/vocal:** Pitch-shifted cute vocals, supersaw chords, metallic synths, advertising-jingle melodies and uncanny pop hooks.
- **Signature/arrangement:** Hook overload, abrupt sections, fake drops, glossy choruses and sound-design jokes; artificiality is the point.
- **FL build:** Layer bright synth/vocal Channels, write hyperactive melodies in Piano Roll, automate pitch/filter/formant effects in Mixer, and arrange abrupt Playlist cuts.
- **Mix priorities:** Vocal hook clarity, plastic brightness controlled, sub tight, compression intentional rather than accidental.
- **Avoid/hybridize:** Avoid generic Hyperpop trap drums only; hybridize with Electro Pop or Kawaii Future Bass while keeping PC Music gloss and uncanniness.

### Speed Garage
- **Status/neighbours:** Established UK garage subgenre; neighbours UK Garage, Bassline, Jungle, House.
- **BPM/feel:** 130–140 BPM; bouncy, swung, bass-led club music.
- **Drums:** Shuffled garage drums, punchy kick/snare, hats, and chopped percussion.
- **Bass:** Warped, reese-like or organ bass with pitch bends and call-and-response riffs.
- **Harmony/melody/vocal:** R&B chords, chopped vocals, organ/piano stabs, and rave fragments.
- **Signature/arrangement:** DJ intro, bass drop, breakdown, second drop, and outro.
- **FL build:** Program shuffled drums and bass bends in Piano Roll, chop vocals in Slicex, and arrange DJ blocks in Playlist.
- **Mix priorities:** Sub weight, bass movement, drum shuffle, and vocal chop clarity.
- **Avoid/hybridize:** Avoid straight house drums with a wobble bass; hybridize with Bassline or Jungle breaks while keeping garage swing.

### UK Funky
- **Status/neighbours:** Established UK club genre; neighbours UK Garage, Afro House, Gqom, Dancehall, Bass Music.
- **BPM/feel:** 125–135 BPM; syncopated, percussive, and communal.
- **Drums:** Broken kick patterns, snares/claps, congas, shakers, and tribal percussion.
- **Bass:** Deep sub or short synth bass answering percussion gaps.
- **Harmony/melody/vocal:** Chants, soulful vocals, synth stabs, and minimal chords.
- **Signature/arrangement:** Percussion-led builds, vocal hooks, breakdowns, and DJ-friendly loops.
- **FL build:** Build interlocking percussion in Channel Rack, place sub hits in Piano Roll, chop chants, and automate mutes in Playlist.
- **Mix priorities:** Percussion separation, sub impact, chant presence, and groove space.
- **Avoid/hybridize:** Avoid four-on-the-floor Afro House with extra congas; hybridize with Gqom minimalism while keeping UK funky syncopation.

### 140 / Deep Dubstep
- **Status/neighbours:** Established bass-music family; neighbours Dubstep, Grime, UK Bass, Dub, Future Garage.
- **BPM/feel:** 138–145 BPM; spacious, meditative, and sub-heavy.
- **Drums:** Half-time kick/snare, sparse hats, dub percussion, and long silences.
- **Bass:** Deep sine/sub bass, occasional mid-bass growls, and weight carried by space.
- **Harmony/melody/vocal:** Dub chords, pads, samples, sparse vocals, and echoing melodic fragments.
- **Signature/arrangement:** Slow builds, drops defined by sub entry, breakdowns, and long DJ mixes.
- **FL build:** Program sparse drums/sub in Piano Roll, use delay/reverb sends in Mixer, resample bass textures, and arrange long Playlist sections.
- **Mix priorities:** Sub purity, silence, echo tails, and mono low end.
- **Avoid/hybridize:** Avoid festival dubstep density; hybridize with Grime rhythm or Dub mixing while preserving space.

### Neurofunk
- **Status/neighbours:** Established drum-and-bass subgenre; neighbours Drum & Bass, Techstep, Halftime, IDM.
- **BPM/feel:** 170–178 BPM; dark, technical, and bass-design-led.
- **Drums:** Tight two-step kick/snare, crisp hats, ghost percussion, and precise fills.
- **Bass:** Complex resampled reese basses, morphing growls, call-and-response bass phrases, and clean sub.
- **Harmony/melody/vocal:** Sci-fi pads, sparse stabs, cinematic textures, and minimal vocals.
- **Signature/arrangement:** Intro, first drop, breakdown, second drop with bass variation, and DJ outro.
- **FL build:** Design bass in Patcher/synths, resample and chop in Edison/Slicex, sequence call-and-response in Piano Roll, and layer precise drums.
- **Mix priorities:** Sub/mid-bass separation, snare impact, bass intelligibility, and controlled harshness.
- **Avoid/hybridize:** Avoid random growls with no groove; hybridize with Halftime space while keeping neuro bass phrasing.

### Liquid Drum & Bass
- **Status/neighbours:** Established drum-and-bass subgenre; neighbours Drum & Bass, Jungle, Soul, Jazz, Future Garage.
- **BPM/feel:** 168–178 BPM; soulful, rolling, and musical.
- **Drums:** Rolling two-step drums, shuffled hats, ghost snares, and warm percussion.
- **Bass:** Warm rounded sub and melodic mid-bass following chords.
- **Harmony/melody/vocal:** Jazz/soul chords, piano, strings, guitar, pads, and full vocals.
- **Signature/arrangement:** Song or DJ arrangement with intro, vocal sections, breakdown, and rolling drops.
- **FL build:** Program rolling drums/bass in Piano Roll, layer piano/strings/vocals, and arrange long Playlist sections.
- **Mix priorities:** Vocal/chord warmth, rolling hats, bass roundness, and low-end clarity.
- **Avoid/hybridize:** Avoid generic pop chords over DnB drums; hybridize with Jungle breaks or Neo-Soul harmony while keeping liquid flow.

### Jump-Up Drum & Bass
- **Status/neighbours:** Established drum-and-bass subgenre; neighbours Drum & Bass, Jungle, Bassline, Riddim.
- **BPM/feel:** 170–180 BPM; playful, bouncy, and crowd-led.
- **Drums:** Simple punchy kick/snare, hats, and rave fills.
- **Bass:** Bouncy, wobbling, pitch-moving bass riffs that act as the hook.
- **Harmony/melody/vocal:** Minimal stabs, vocal shouts, rave samples, and simple minor-key motifs.
- **Signature/arrangement:** Short intro, immediate drop, bass-riff variations, breakdown, and second drop.
- **FL build:** Sequence bass riff pitch/filter movement in Piano Roll, layer punchy drums, chop shouts, and arrange compact Playlist drops.
- **Mix priorities:** Bass hook impact, snare punch, sub control, and crowd-readable repetition.
- **Avoid/hybridize:** Avoid neurofunk complexity or liquid chord density; hybridize with Jungle breaks while keeping jump-up riff simplicity.

### Halftime Drum & Bass
- **Status/neighbours:** Established drum-and-bass branch; neighbours Drum & Bass, EDM Trap, Glitch Hop, Neurofunk.
- **BPM/feel:** 168–178 BPM felt at half-time; heavy, spacious, and head-nodding.
- **Drums:** Snare mainly on beat 3, sparse kicks, hats, and detailed percussion.
- **Bass:** Huge sub and designed mid-bass phrases with long gaps.
- **Harmony/melody/vocal:** Dark pads, sparse melodies, vocal fragments, and cinematic impacts.
- **Signature/arrangement:** Slow builds, heavy drops, breakdowns, and bass call-and-response.
- **FL build:** Program half-time drums and bass phrases in Piano Roll, resample bass, and use Mixer space/sidechain carefully.
- **Mix priorities:** Sub weight, silence, snare size, and bass phrase clarity.
- **Avoid/hybridize:** Avoid ordinary trap at DnB tempo; hybridize with Neurofunk bass design while keeping halftime drum logic.

### Breakbeat Hardcore / Rave
- **Status/neighbours:** Historical rave genre; neighbours Jungle, Happy Hardcore, Breakbeat, Acid House, UK Hardcore.
- **BPM/feel:** 140–170 BPM; euphoric, chopped, and sample-led.
- **Drums:** Chopped Amen-style or funk breaks, four-on-the-floor layers, rave kicks, and fills.
- **Bass:** Sub bass, hoover bass, or simple rave basslines.
- **Harmony/melody/vocal:** Piano stabs, hoover synths, diva vocal chops, strings, and rave sirens.
- **Signature/arrangement:** Intro, breakbeat sections, piano/vocal breakdown, drop, and DJ outro.
- **FL build:** Chop cleared breaks in Slicex, sequence stabs/bass in Piano Roll, layer rave synths, and arrange sample-led Playlist sections.
- **Mix priorities:** Break clarity, sub weight, piano/vocal euphoria, and sample phase control.
- **Avoid/hybridize:** Avoid modern festival drops and uncleared iconic samples; hybridize with Jungle while keeping early-rave collage.

### Rawstyle
- **Status/neighbours:** Established hard-dance subgenre; neighbours Hardstyle, Hardcore, Hardtechno, Uptempo.
- **BPM/feel:** 150–170 BPM; dark, aggressive, and kick-led.
- **Drums:** Pitched distorted hardstyle kicks, kick rolls, screech percussion, and sparse hats.
- **Bass:** Kick tail carries bass; reverse bass may be reduced or replaced by raw kick variations.
- **Harmony/melody/vocal:** Screeches, cinematic pads, dark vocals, alarms, and minimal melodies.
- **Signature/arrangement:** Cinematic intro, anti-drop or raw drop, breakdown, second drop, and outro.
- **FL build:** Design pitched kicks in synths/Edison, sequence kick patterns in Piano Roll, layer screeches, and arrange drops in Playlist.
- **Mix priorities:** Kick pitch/impact, screech control, sub weight, and fatigue.
- **Avoid/hybridize:** Avoid euphoric supersaw choruses as the main identity; hybridize with Hardcore speed while keeping rawstyle kick grammar.

### Euphoric Hardstyle
- **Status/neighbours:** Established hard-dance subgenre; neighbours Hardstyle, Happy Hardcore, Eurodance, Handz Up.
- **BPM/feel:** 145–160 BPM; anthemic, melodic, and festival-led.
- **Drums:** Hardstyle kick with reverse bass, claps, hats, and build rolls.
- **Bass:** Pitched kick tail plus reverse bass on offbeats.
- **Harmony/melody/vocal:** Supersaw leads, piano, strings, emotional vocals, and major/minor anthem melodies.
- **Signature/arrangement:** Intro, melodic breakdown, build, euphoric drop, second breakdown/drop, outro.
- **FL build:** Sequence kick/reverse bass and lead in Piano Roll, layer supersaws/vocals, and arrange anthem sections in Playlist.
- **Mix priorities:** Kick/bass pitch, lead width, vocal clarity, and controlled brightness.
- **Avoid/hybridize:** Avoid raw screech dominance; hybridize with Happy Hardcore piano while keeping hardstyle kick/reverse bass.

### Uptempo Hardcore
- **Status/neighbours:** Established hardcore subgenre; neighbours Gabber, Terrorcore, Frenchcore, Rawstyle.
- **BPM/feel:** 190–240 BPM; extreme, minimal, and kick-obsessed.
- **Drums:** Relentless distorted kicks, screech percussion, short fills, and sparse hats.
- **Bass:** Kick distortion carries bass; occasional pitched kick variations.
- **Harmony/melody/vocal:** Screeches, shouted samples, alarms, and minimal dark motifs.
- **Signature/arrangement:** Short builds, long kick sections, abrupt breaks, and high-energy repetition.
- **FL build:** Design multiple kick layers, sequence patterns in Piano Roll, automate distortion/filter, and arrange compact Playlist sections.
- **Mix priorities:** Kick impact at speed, sub control, screech fatigue, and mono compatibility.
- **Avoid/hybridize:** Avoid adding dense melodies that blur the kick; hybridize with Terrorcore samples while keeping uptempo drive.

### Terrorcore / Speedcore
- **Status/neighbours:** Extreme hardcore family; neighbours Uptempo, Gabber, Breakcore, Industrial Hardcore.
- **BPM/feel:** 200–600+ BPM depending on branch; chaotic, confrontational, and intentionally excessive.
- **Drums:** Machine-gun distorted kicks, noise percussion, abrupt edits, and extreme fills.
- **Bass:** Kick/noise mass carries bass; pitch and distortion become texture.
- **Harmony/melody/vocal:** Horror samples, screams, alarms, distorted synths, and fragmented vocals.
- **Signature/arrangement:** Short tracks, sudden tempo/section shocks, breakdowns, and maximal drops.
- **FL build:** Sequence kick edits in Piano Roll/Playlist, resample distortion in Edison, and use Mixer limiting carefully to preserve impact without total clipping.
- **Mix priorities:** Perceived impact, controlled clipping, sample intelligibility, and listener fatigue.
- **Avoid/hybridize:** Avoid treating loudness alone as composition; hybridize with Breakcore editing while keeping terror/speedcore extremity and rights awareness.

### Techcore
- **Status/neighbours:** Hard-dance / hardcore branch; neighbours Hardtechno, Rawstyle, Industrial Hardcore, Schranz, Gabber.
- **BPM/feel:** 150–180 BPM; mechanical, aggressive, and kick-led.
- **Drums:** Hard distorted kick, industrial percussion, screeches, metallic hits, and abrupt fills.
- **Bass:** Distorted kick tail or synth bass fused with kick; sub kept controlled under impact.
- **Harmony/melody/vocal:** Dark synth stabs, alarm leads, industrial samples, and minimal harmony.
- **Signature/arrangement:** Intro pressure, kick-led drops, breakdowns, screech sections, and final impact section.
- **FL build:** Layer kick synthesis and distortion in Mixer/Patcher, program percussion and screeches in Piano Roll, automate filter and distortion, and arrange Playlist impact blocks.
- **Mix priorities:** Kick impact without clipping, screech control, mono low end, and industrial texture clarity.
- **Avoid/hybridize:** Avoid generic hardtechno with a new label; Techcore needs hardcore kick pressure and industrial/screech grammar.

## 11C. Hip-Hop, Internet Music, Future, and Pop Cards

### Atlanta Trap / Mainstream Trap
- **Status/neighbours:** Established hip-hop genre; parent form for Rage, Pluggnb, Emotional Trap, Latin Trap, and much SoundCloud Trap.
- **BPM/feel:** Start around 130–160 BPM in double-time notation, felt in half-time; spacious, heavy, and bounce-driven rather than frantic.
- **Drums:** Sparse kick, hard snare or clap on beat 3 of the half-time bar, triplet and 32nd-note hi-hat rolls, occasional open hats and percussion accents.
- **Bass:** Tuned 808s carry both sub weight and melodic rhythm; short kicks support the 808 instead of competing with it.
- **Harmony/melody/vocal:** Minor-key piano, bells, strings, guitar, or synth loops leave room for rap; hooks are chantable and rhythmically simple.
- **Signature/arrangement:** Two-, four-, or eight-bar loop, intro tag or sparse opening, verse/hook contrast through drum drops, mutes, and risers.
- **FL build:** Program hats in the Piano Roll with Alt-drag rolls and velocity slopes; set 808 Channel Settings to monophonic/cut itself; arrange loop variations as Playlist patterns and automate Fruity Balance or mixer mutes for drops.
- **Mix priorities:** Kick/808 phase and level, snare cut, hat brightness without harshness, and a centered vocal with controlled low-mid buildup.
- **Avoid/hybridize:** Avoid filling every gap or using untuned 808s; hybridize by changing harmony and drum density before changing the core half-time grid.

### Boombap
- **Status/neighbours:** Established New York hip-hop form; neighbours include Jazz Rap, Lo-Fi HipHop, and sample-based underground rap.
- **BPM/feel:** Start around 82–98 BPM; swung, dusty, and head-nodding, with modern variants sometimes drier and more minimal.
- **Drums:** Hard kick and snare, snare mainly on beats 2 and 4, eighth-note hats, ghost hits, breaks, scratches, and chopped drum loops.
- **Bass:** Filtered sample low end, upright or electric bass, or a simple sine/sub following the sample root.
- **Harmony/melody/vocal:** Jazz, soul, and funk chops form the harmony; rap sits in front with clear consonants and little melodic processing.
- **Signature/arrangement:** Loop-led verses, sample intro, DJ cuts or vocal stabs in hooks, and small chop variations instead of EDM-style drops.
- **FL build:** Chop samples in Edison or Slicex, assign slices across the Piano Roll, apply swing through pattern groove or manual offsets, and use Fruity Slicer/Time Stretch only when the artifact is desired.
- **Mix priorities:** Preserve sample grit while keeping kick/snare impact; control vinyl noise, sibilance, and low-frequency mud from layered loops.
- **Avoid/hybridize:** Avoid quantizing away the swing or polishing it into generic pop; hybridize through modern sub, cleaner drums, or orchestral chops while keeping sample-led structure.

### Jazz Rap
- **Status/neighbours:** Established hip-hop branch; overlaps Boombap and Lo-Fi HipHop but places greater weight on jazz harmony and live-feeling instrumentation.
- **BPM/feel:** Start around 78–100 BPM; relaxed swing, conversational phrasing, and room for instrumental fills.
- **Drums:** Brushed or dry acoustic kits, ride cymbal, rimshots, soft ghost notes, and swung hats; breaks may be replayed rather than directly sampled.
- **Bass:** Walking or syncopated upright/electric bass, often answering the kick and chord roots.
- **Harmony/melody/vocal:** Extended chords, Rhodes, piano, vibraphone, horns, flute, and guitar; rap may be rhythmic, poetic, or partly sung.
- **Signature/arrangement:** Intro vamp, verse/hook alternation, horn answers, short solos, and bridges that reharmonize the main loop.
- **FL build:** Voice chords in the Piano Roll with humanized velocity/timing, use FLEX or DirectWave for keys/bass, route drums to a bus for parallel saturation, and record or draw bass as a separate melodic line.
- **Mix priorities:** Natural room, separation between bass and kick, warm mids, and vocal intelligibility over busy chord extensions.
- **Avoid/hybridize:** Avoid random “jazzy” chords without voice leading; hybridize with boom-bap drums, neo-soul harmony, or lo-fi texture while retaining swing.

### Lo-Fi HipHop
- **Status/neighbours:** Established internet/background-listening form; neighbours include Jazz Rap, Boombap, Chillhop, and Vaporwave.
- **BPM/feel:** Start around 65–90 BPM; sleepy swing, soft transients, and a loop that can repeat without demanding attention.
- **Drums:** Dusty kick, soft snare or rim, swung hats, vinyl crackle, and occasional rain, room, or tape-noise beds.
- **Bass:** Round, simple sub or electric bass following roots; low end is warm rather than club-heavy.
- **Harmony/melody/vocal:** Seventh/ninth chords, felt piano, Rhodes, guitar, sax, or sampled soul fragments; vocals are usually chopped, distant, or absent.
- **Signature/arrangement:** Short loop, gentle intro/outro, filter movement, and subtle variations every four or eight bars.
- **FL build:** Use Edison/Slicex for chops, Fruity Parametric EQ 2 for low-pass shaping, Gross Beat or tape-style modulation sparingly, and Playlist automation for filter, volume, and noise level.
- **Mix priorities:** Soft highs, controlled crackle, mono-compatible bass, and enough midrange melody to survive small speakers.
- **Avoid/hybridize:** Avoid burying the loop under noise or making every element equally muffled; hybridize with jazz harmony, ambient pads, or boom-bap drums.

### Cloud Rap
- **Status/neighbours:** Internet-era hip-hop branch; neighbours include Pluggnb, Emotional Trap, Ambient, and early SoundCloud Trap.
- **BPM/feel:** Start around 120–150 BPM in double-time notation or 60–75 BPM felt; floating, hazy, and slow-moving.
- **Drums:** Minimal trap drums, soft kicks, distant snares, sparse hats, and long spaces between hits.
- **Bass:** Deep, smooth 808s or synth sub with slow pitch movement; bass often feels like a pad as much as percussion.
- **Harmony/melody/vocal:** Washed pads, detuned synths, reversed samples, and heavily reverberated melodic rap or singing.
- **Signature/arrangement:** Dreamlike loop, long intro, few hard transitions, and hooks that emerge through vocal layering rather than drum impact.
- **FL build:** Layer Sytrus/Harmor pads in the Channel Rack, automate filter and reverb sends in the Mixer, use Edison reverse/reverb tails, and keep drum patterns intentionally sparse in the Playlist.
- **Mix priorities:** Vocal presence inside the haze, controlled reverb low end, stereo width without phase collapse, and smooth 808 sustain.
- **Avoid/hybridize:** Avoid turning “cloudy” into indistinct; hybridize with Pluggnb chords, ambient textures, or emo guitar while preserving space.

### Rage
- **Status/neighbours:** Established internet/mainstream trap branch; neighbours include Distorted Trap, Atlanta Trap, Hyperpop, and Opium-style artist-type beats.
- **BPM/feel:** Start around 140–170 BPM in double-time notation; urgent, abrasive, and synth-led.
- **Drums:** Hard trap drums, rapid hats, aggressive snares, and kicks that punch through dense synth layers.
- **Bass:** Distorted, sliding 808s with strong upper harmonics; bass lines often move melodically and collide with the lead synth.
- **Harmony/melody/vocal:** Bright supersaws, square leads, arpeggios, and repetitive minor-key riffs; vocals are shouted, Auto-Tuned, or chant-like.
- **Signature/arrangement:** Immediate synth riff, short intro, explosive hook, frequent mutes, and loop repetition with added distortion or octave layers.
- **FL build:** Build leads in Serum/Vital/Harmor or Sytrus, stack detuned saws, draw 808 slides in the Piano Roll, use Fruity Fast Dist/Waveshaper on parallel buses, and automate Playlist mutes for impact.
- **Mix priorities:** Manage clipping intentionally, separate lead and 808 harmonics, keep snare audible, and avoid uncontrolled harshness around 3–6 kHz.
- **Avoid/hybridize:** Avoid making every layer maximally distorted; hybridize with EDM drops, hyperpop vocals, or metal guitars while keeping the riff central.

### Distorted Trap
- **Status/neighbours:** Artist-type/provisional label rather than a fully separate genre; neighbours include Rage, SoundCloud Trap, Digicore, and hyperpop.
- **BPM/feel:** Start around 140–175 BPM in double-time notation; overloaded, unstable, and close to clipping by design.
- **Drums:** Crushed kicks, snares, and hats with saturation, bit reduction, or parallel distortion; transients may intentionally smear.
- **Bass:** 808s are driven until harmonics dominate, sometimes with pitch bends, reverses, and abrupt cutoffs.
- **Harmony/melody/vocal:** Detuned synths, warped samples, and vocals processed with distortion, formant shifts, and heavy Auto-Tune.
- **Signature/arrangement:** Short loops, sudden silence, blown-out hooks, and transitions created by distortion amount rather than harmonic development.
- **FL build:** Route synths, drums, and 808s to separate distortion buses, use Fruity Waveshaper/Fast Dist/Distructor in parallel, automate drive in the Playlist, and print alternate distorted stems for editing.
- **Mix priorities:** Preserve one clean anchor, usually snare or vocal; monitor true peaks, low-end phase, and listener fatigue.
- **Avoid/hybridize:** Avoid accidental clipping on the master and identical distortion on every sound; hybridize by contrasting one clean melodic element against the overload.

### Emotional Trap
- **Status/neighbours:** Established melodic trap/emo-rap branch; neighbours include Cloud Rap, SoundCloud Trap, Pop Punk, and Alternative R&B.
- **BPM/feel:** Start around 130–160 BPM in double-time notation; half-time, confessional, and hook-focused.
- **Drums:** Trap hats and snares softened by acoustic guitar or piano; drums often drop out for intimate verses.
- **Bass:** Emotional 808 slides follow chord roots and vocal melody, with sustain supporting the harmony.
- **Harmony/melody/vocal:** Minor-key guitar, piano, strings, and sing-rap vocals with Auto-Tune, doubles, harmonies, and ad-libs.
- **Signature/arrangement:** Sparse verse, melodic pre-hook, large repeated hook, bridge with stripped instrumentation, and final hook with added layers.
- **FL build:** Record or program guitar/piano in the Playlist, tune vocals with NewTone/Pitcher where appropriate, draw expressive 808 slides, and automate reverb/delay throws on vocal phrases.
- **Mix priorities:** Intimate vocal, controlled guitar brightness, 808 clarity, and emotional dynamics rather than maximum loudness.
- **Avoid/hybridize:** Avoid generic sad chords without a memorable vocal contour; hybridize with pop-punk guitars, R&B harmony, or cloud-rap ambience.

### SoundCloud Trap
- **Status/neighbours:** Platform scene and production culture, not one fixed rhythm; neighbours include Emotional Trap, Rage, Pluggnb, Digicore, and Cloud Rap.
- **BPM/feel:** Start around 120–170 BPM depending on substyle; short, direct, and internet-native rather than radio-polished.
- **Drums:** Trap drums may be clean, distorted, minimal, or deliberately rough; hi-hat patterns and 808 movement identify the substyle.
- **Bass:** 808s range from smooth melodic lines to blown-out distortion; bass often carries the hook.
- **Harmony/melody/vocal:** Bedroom-produced loops, Auto-Tune, melodic rap, emo/punk influence, and memorable vocal phrases over complex arrangement.
- **Signature/arrangement:** Fast intro, hook early, short total length, abrupt ending, and identity carried by voice, tag, artwork, and online context.
- **FL build:** Use Channel Rack loops and Playlist pattern blocks for rapid iteration, keep a simple mixer template, print vocal effects early, and export short alternate intros/hooks for social clips.
- **Mix priorities:** Immediate hook impact, vocal character, controlled clipping, and translation to phone speakers.
- **Avoid/hybridize:** Avoid treating roughness as a substitute for songwriting; hybridize by naming the actual substyle—emo, rage, plugg, cloud, or digicore—before choosing sounds.

### Pluggnb
- **Status/neighbours:** Internet trap/R&B hybrid; neighbours include Plugg, Cloud Rap, Contemporary R&B, and Discoplug.
- **BPM/feel:** Start around 130–160 BPM in double-time notation; light, bouncy, and spacious.
- **Drums:** Soft trap kicks, crisp but gentle snares/claps, sparse hats, and occasional open-hat or percussion sparkle.
- **Bass:** Round, melodic 808s with smooth slides; low end supports the chords without dominating them.
- **Harmony/melody/vocal:** Gospel/R&B seventh and ninth chords, electric piano, bells, sine leads, and melodic Auto-Tuned vocals.
- **Signature/arrangement:** Pretty loop, minimal verse, sung hook, chord extensions as identity, and drops created by muting drums rather than adding noise.
- **FL build:** Voice extended chords in the Piano Roll, use FLEX/DirectWave electric pianos, add sine-lead counter-melodies, set 808s to cut themselves, and automate gentle sidechain or volume dips.
- **Mix priorities:** Chord clarity, soft high end, vocal sweetness, and 808 notes that do not blur chord changes.
- **Avoid/hybridize:** Avoid overcrowding the loop with trap aggression; hybridize into Discoplug by moving the harmony to four-on-the-floor drums or into R&B by reducing 808 dominance.

### Sigilkore / HexD / Krushclub
- **Status/neighbours:** Cluster of internet microgenres; neighbours include Hyperpop, Digicore, Jersey Club, Cloud Rap, and Scenecore.
- **BPM/feel:** Start around 140–180 BPM for Sigilkore/HexD and 130–150 BPM for Krushclub; frantic, compressed, and sample-heavy.
- **Drums:** Trap or club drums with crushed hats, rapid rolls, distorted kicks, and abrupt stops; Krushclub leans more toward Jersey Club bounce.
- **Bass:** Overdriven 808s, bit-crushed subs, and bass notes that double as noise textures.
- **Harmony/melody/vocal:** Pitched samples, dark synths, chopped vocals, bitcrushed melodies, and heavily processed rap/singing.
- **Signature/arrangement:** Short loops, sudden sample switches, extreme compression, and hooks built from texture and repetition.
- **FL build:** Chop samples in Edison/Slicex, use Fruity Squeeze or bitcrush-style processing, resample distorted stems into the Playlist, and automate Gross Beat-style stutters carefully.
- **Mix priorities:** Intentional distortion with one readable vocal or snare anchor; control aliasing harshness and low-end buildup.
- **Avoid/hybridize:** Avoid using the three names interchangeably; hybridize by choosing whether trap, club bounce, or sample collage is the governing grid.

### Scenecore
- **Status/neighbours:** Internet microgenre/aesthetic overlay; neighbours include Digicore, Hyperpop, Cloud Rap, Crunkcore, and Electro Power Pop.
- **BPM/feel:** Start around 140–180 BPM; hyperactive, nostalgic, and deliberately overstimulating.
- **Drums:** Trap hats, heavy kicks, crushed snares, and sudden stops borrowed from internet rap and rave edits.
- **Bass:** Distorted 808s or rave bass stabs that collide with sampled hooks.
- **Harmony/melody/vocal:** Scene-era samples, pitched vocals, bright synths, shouts, and pop hooks processed until they feel unstable.
- **Signature/arrangement:** Short, meme-aware structure; sample recognition, visual identity, and abrupt drops matter as much as chord progression.
- **FL build:** Build sample collages in the Playlist, pitch/time-stretch clips in Edison, layer trap drums in the Channel Rack, and automate bitcrush, distortion, and filter sweeps.
- **Mix priorities:** Keep the recognizable sample hook intelligible, manage clipping, and preserve contrast between cute, nostalgic, and aggressive layers.
- **Avoid/hybridize:** Avoid treating it as generic hyperpop; hybridize through crunkcore shouts, digicore vocals, or rave stabs while retaining 2000s internet references.

### Hyperpop
- **Status/neighbours:** Umbrella movement rather than one rhythm; neighbours include Digicore, Bubblegum Bass, PC Music, Glitchcore, and Electronic Rock.
- **BPM/feel:** Start around 130–180 BPM; exaggerated pop energy, abrupt changes, and maximal hooks.
- **Drums:** Trap, dance, pop-punk, or electronic drums may govern a section; patterns can switch without warning.
- **Bass:** 808s, synth bass, distorted sub, or pop bass depending on section; bass often changes character with the arrangement.
- **Harmony/melody/vocal:** Bright pop melodies, pitched/formant-shifted vocals, supersaws, guitars, and synthetic textures pushed beyond normal pop polish.
- **Signature/arrangement:** Verse/hook logic with exaggerated drops, genre switches, sound effects, and hooks that arrive early.
- **FL build:** Use Playlist sections as contrasting blocks, automate Pitcher/NewTone and formant effects, stack Harmor/Sytrus synths, and print transition effects as audio clips.
- **Mix priorities:** Vocal intelligibility amid density, controlled brightness, section-to-section loudness balance, and intentional clipping only where chosen.
- **Avoid/hybridize:** Avoid random maximalism without a pop hook; hybridize by deciding which parent genre controls each section.

### Digicore
- **Status/neighbours:** Internet microgenre; neighbours include Hyperpop, Pluggnb, Rage, Scenecore, and SoundCloud Trap.
- **BPM/feel:** Start around 140–180 BPM in double-time notation; digital, bouncy, and vocal-forward.
- **Drums:** Trap drums with sharp hats, punchy snares, and frequent rolls; drums support rather than overwhelm the vocal.
- **Bass:** Clean-to-distorted melodic 808s, often sliding under bright synth chords.
- **Harmony/melody/vocal:** High-pitched or formant-shifted Auto-Tune vocals, bright plucks, supersaws, and simple emotional chord loops.
- **Signature/arrangement:** Short songs, immediate hook, repetitive vocal phrases, and drops based on synth/vocal layering.
- **FL build:** Program bright plucks in the Channel Rack, draw 808 slides in the Piano Roll, process vocals with Pitcher/NewTone and delay throws, and arrange hooks as repeated Playlist blocks with small variations.
- **Mix priorities:** Vocal brightness without sibilance, 808 separation, and synth width that leaves the center for the singer.
- **Avoid/hybridize:** Avoid copying hyperpop maximalism when the song needs trap space; hybridize with pluggnb harmony or rage synths while keeping the vocal identity.

### Hyperflip / Dariacore
- **Status/neighbours:** Internet sample-collage microgenre; neighbours include Breakcore, Jungle, Hyperpop, Glitchcore, and Footwork.
- **BPM/feel:** Start around 160–200 BPM; frantic, chopped, and constantly restarting.
- **Drums:** Breakbeats, Amen-style chops, trap fills, and abrupt silence; drum edits are melodic events.
- **Bass:** Sub hits, Reese-like movement, distorted 808s, or bass stabs synchronized to sample cuts.
- **Harmony/melody/vocal:** Pitched pop/anime/game samples, vocal fragments, supersaws, and rapid key or tempo illusions.
- **Signature/arrangement:** Collage structure, false drops, sample switches every few bars, and hooks made from recognizable fragments.
- **FL build:** Slice breaks and samples in Edison/Slicex, arrange micro-clips directly in the Playlist, use Gross Beat/Time Stretch artifacts deliberately, and keep a clean sub channel under the collage.
- **Mix priorities:** Transient clarity, controlled sample harshness, mono sub, and enough silence for edits to register.
- **Avoid/hybridize:** Avoid unlicensed sample dependence for commercial release; hybridize with jungle breaks or hyperpop vocals while preserving rapid recontextualization.

### Glitchcore
- **Status/neighbours:** Internet microgenre; neighbours include Hyperpop, Digicore, Hyperflip, IDM/Glitch, and Breakcore.
- **BPM/feel:** Start around 140–190 BPM; stuttering, interrupted, and digitally unstable.
- **Drums:** Trap or electronic drums chopped into repeats, mutes, reverses, and buffer-style stutters.
- **Bass:** Sharp 808s or synth sub that starts, stops, and restarts with the glitch edits.
- **Harmony/melody/vocal:** Pitched vocals, bright synths, and melodic fragments repeated at micro-lengths until they become rhythm.
- **Signature/arrangement:** Hooks built from hard cuts, silence, stutter rolls, and sudden clean sections that make the glitches feel larger.
- **FL build:** Print vocal/drum stems, slice them in the Playlist, automate Gross Beat and Fruity Balance, use Edison for reverse/stutter edits, and keep unglitched anchor tracks on separate mixer channels.
- **Mix priorities:** Preserve impact after each cut, control click artifacts, and avoid constant full-scale density.
- **Avoid/hybridize:** Avoid glitching every element at once; hybridize with digicore songwriting or IDM rhythm while keeping one stable pulse.

### AI Slop EDM
- **Status/neighbours:** Provisional internet meta-genre / production-method parody; neighbours Bigroom House, Progressive House, Future Bass, EDM Trap, generic festival EDM, and prompt-generated pop-EDM. It means human-programmed music that deliberately reproduces recognizable Suno/Udio-style generative-AI traits; it is not yet a settled historical genre.
- **BPM/feel:** Start at 124–132 BPM for house/festival forms or 140–160 BPM for future-bass/trap forms; instantly legible, over-polished, and algorithmically average rather than scene-specific.
- **Drums:** Perfectly quantized four-on-the-floor or half-time EDM drums, stock claps, predictable snare rolls, risers, impacts, and drops; add slightly smeared transients or phasey cymbals only as controlled parody.
- **Bass:** Sidechained sub plus supersaw chord stack, octave bass, or generic 808; harmony often concentrates on I–V–vi–IV or vi–IV–I–V with little harmonic surprise.
- **Harmony/melody/vocal:** Earworm topline, chant-like title hook, vocal chops, generic neon/heartbeat/falling/running imagery, occasional slurred syllable or unnatural emphasis if performed as satire, and melodies that resolve exactly where expected.
- **Signature/arrangement:** Short intro, verse, pre-chorus/build, chorus/drop, repeated verse-chorus, bridge or breakdown, final chorus, and either an abrupt ending or a fade-out over repetition; section seams may feel stitched rather than composed.
- **FL build:** Program everything deliberately in Channel Rack, Piano Roll, and Playlist; use stock-like supersaws, piano, plucks, risers, and vocal chops, automate obvious filter/sidechain moves, and add restrained artifacts with chorus, phasing, transient softening, spectral smearing, or slight timing/intonation irregularities. Keep an unprocessed version so the joke remains a choice, not a mix accident.
- **Mix priorities:** Glossy loudness, wide but phasey highs, compressed vocal, huge sidechain pump, and uniform section energy; preserve enough clarity that listeners recognize the parody instead of hearing an unintentionally weak mix.
- **Avoid/hybridize:** Do not pass the result off as an actual Suno/Udio output, copy a generated track, evade AI-content disclosure, or mock a specific artist. Hybridize with Hyperpop exaggeration, Bigroom drops, or Japanese Techno Pop precision, but keep the generic-AI tells intentional and musically timed.

### Original Phonk / Memphis Rap
- **Status/neighbours:** Established regional hip-hop lineage; neighbours include Drift Phonk, Chopped and Screwed, G-Funk, and horrorcore-adjacent Memphis rap.
- **BPM/feel:** Start around 120–150 BPM in double-time notation or slower half-time feels; dark, lo-fi, and hypnotic.
- **Drums:** Dry trap/hip-hop drums, cowbell patterns, sparse hats, and sampled breaks with cassette-like grit.
- **Bass:** Deep 808s and simple sub lines, often less distorted than Drift Phonk.
- **Harmony/melody/vocal:** Minor-key piano, strings, soul/funk samples, pitched Memphis vocal fragments, and chant-like hooks.
- **Signature/arrangement:** Loop hypnosis, vocal sample as hook, minimal transitions, and atmosphere over technical complexity.
- **FL build:** Chop samples in Edison, program cowbell in the Piano Roll, add tape saturation on buses, and arrange long loop repetitions with small mute variations.
- **Mix priorities:** Dark but readable mids, controlled cassette hiss, cowbell level, and sub that does not erase the sample.
- **Avoid/hybridize:** Avoid confusing it with modern drift edits; hybridize by speeding and distorting it toward Drift Phonk or slowing it toward Chopped and Screwed.

### Drift Phonk
- **Status/neighbours:** Internet phonk branch; neighbours include Original Phonk, Brazilian Phonk, Japanese Funk, and gym/drift edit culture.
- **BPM/feel:** Start around 130–170 BPM; aggressive, repetitive, and designed for immediate impact.
- **Drums:** Hard kicks, snares, rapid hats, and cowbell rhythms that function as both percussion and lead.
- **Bass:** Heavily distorted 808s with strong harmonics and simple root movement.
- **Harmony/melody/vocal:** Dark Memphis samples, pitched vocal chops, minor-key loops, and minimal melodic development.
- **Signature/arrangement:** Instant loop, short intro, repeated drop, and intensity changes through distortion, mutes, and cowbell variation.
- **FL build:** Layer cowbell patterns in the Channel Rack, drive 808s through parallel distortion, sidechain sample loops to kick, and arrange short Playlist loops for edit-friendly repetition.
- **Mix priorities:** Cowbell cut without pain, distorted bass translation, kick impact, and controlled clipping.
- **Avoid/hybridize:** Avoid making the sample unrecognizable or the cowbell painfully constant; hybridize with Brazilian funk rhythm or Japanese pop melody.

### Brazilian Phonk
- **Status/neighbours:** Internet hybrid label; neighbours include Drift Phonk, Baile Funk, Brazilian Funk, and Japanese Funk.
- **BPM/feel:** Start around 130–160 BPM; percussive, compressed, and dance-edit driven.
- **Drums:** Tamborzão-influenced funk patterns, hard kicks, snares, and chopped percussion rather than straight trap drums.
- **Bass:** Blown-out 808s or funk bass hits synchronized to the percussion grid.
- **Harmony/melody/vocal:** Portuguese vocal chops, baile funk samples, cowbells, and short melodic fragments.
- **Signature/arrangement:** Loop/drop repetition, vocal chop hooks, abrupt mutes, and extreme loudness as part of the aesthetic.
- **FL build:** Program tamborzão-style patterns in the Piano Roll, chop vocals in Edison, route drums/bass to a crushed bus, and arrange drops as short Playlist blocks.
- **Mix priorities:** Preserve funk groove under distortion, control vocal chop harshness, and keep sub from masking kick rhythm.
- **Avoid/hybridize:** Avoid calling every Brazilian funk track phonk; hybridize by deciding whether Memphis sample, baile rhythm, or distortion is the main identity.

### Japanese Funk
- **Status/neighbours:** Ambiguous label with two senses: current internet-phonk usage and historical Japanese funk/city-pop-adjacent usage; neighbours differ by sense.
- **BPM/feel:** Internet sense: start around 130–160 BPM, short and explosive. Historical sense: start around 90–120 BPM, groovy and band-led.
- **Drums:** Internet sense uses Brazilian phonk/baile-influenced kicks, snares, and percussion. Historical sense uses live-feeling funk drums, ghost notes, and tight hats.
- **Bass:** Internet sense uses distorted 808/funk bass hits. Historical sense uses slap, fingerstyle, or synth bass with syncopated melodic movement.
- **Harmony/melody/vocal:** Internet sense pairs Japanese pop melody/vocal chops with phonk distortion. Historical sense uses city-pop/funk chords, horns, guitar, and full Japanese vocals.
- **Signature/arrangement:** Internet sense is loop/drop/edit-first. Historical sense is song/band arrangement with verses, hooks, breaks, and instrumental answers.
- **FL build:** For internet sense, chop vocals in Edison and crush drums/808s on parallel buses. For historical sense, program bass/guitar/horns in the Piano Roll with humanized timing and route them through a warm band bus.
- **Mix priorities:** Internet sense needs controlled clipping and vocal chop clarity. Historical sense needs groove, bass/guitar separation, and natural dynamics.
- **Avoid/hybridize:** Always state which sense is meant; hybridize consciously, for example city-pop harmony over baile rhythm, rather than assuming the label explains itself.

### G-Funk
- **Status/neighbours:** Established West Coast hip-hop branch; neighbours include Funk, Boombap, Crunk, and modern West Coast rap.
- **BPM/feel:** Start around 85–105 BPM; smooth, laid-back, and cruising.
- **Drums:** Funk breaks or programmed drums with deep kick, crisp snare, open hats, and relaxed swing.
- **Bass:** Deep synth or electric bass following funk roots, often simple and sustained.
- **Harmony/melody/vocal:** P-Funk samples, Rhodes, strings, talkbox-like leads, high sine/portamento synth lines, and relaxed rap.
- **Signature/arrangement:** Long groove, melodic synth answers, sung hooks, and verses that ride the pocket rather than chase drops.
- **FL build:** Draw portamento lead lines in the Piano Roll, use Sytrus/Harmor sine leads, chop funk samples in Edison, and humanize drum velocity while keeping the pocket steady.
- **Mix priorities:** Warm low end, lead synth glide clarity, vocal smoothness, and sample/midrange separation.
- **Avoid/hybridize:** Avoid turning it into generic trap with a sine lead; hybridize with modern 808s or R&B harmony while preserving funk groove.

### Crunk / Bounce
- **Status/neighbours:** Established Southern hip-hop branches; neighbours include Atlanta Trap, Miami Bass, Jersey Club, and party rap.
- **BPM/feel:** Start around 90–110 BPM for Crunk and 95–115 BPM for Bounce; chant-driven and club-functional.
- **Drums:** Hard kicks, claps, snares, call-and-response percussion, and repetitive dance patterns; Bounce uses distinctive New Orleans rhythms.
- **Bass:** Heavy 808s or synth bass hits that reinforce chants and dance cues.
- **Harmony/melody/vocal:** Minimal synths, brass/stabs, shouted hooks, repeated phrases, and crowd-response vocals.
- **Signature/arrangement:** Hook as command, verse/chant alternation, breakdowns for dance moves, and repetition over harmonic development.
- **FL build:** Program chant patterns as Playlist blocks, layer claps/snares in the Channel Rack, automate mutes for call-and-response, and use mixer buses for shout doubles.
- **Mix priorities:** Chant intelligibility, kick/clap impact, controlled crowd layers, and bass that supports dancing.
- **Avoid/hybridize:** Avoid overcomplicating the harmony; hybridize with Jersey Club, trap hats, or EDM drops while keeping call-and-response central.

### Chopped and Screwed
- **Status/neighbours:** Established Houston hip-hop production/edit culture; neighbours include Original Phonk, Cloud Rap, Vaporwave, and Slowed + Reverb.
- **BPM/feel:** Start by slowing a source track to roughly 70–85% speed; heavy, syrupy, and disorienting.
- **Drums:** Slowed kicks/snares with chopped repeats, skipped beats, and stuttered phrases.
- **Bass:** Pitch-dropped 808s/sub with long sustain and smeared transients.
- **Harmony/melody/vocal:** Vocals drop in pitch and stretch; chopped phrases repeat as hooks rather than continuous verses.
- **Signature/arrangement:** Existing song re-edited through tempo/pitch reduction, repeats, scratches, and abrupt phrase returns.
- **FL build:** Load audio in the Playlist, use stretch/repitch modes intentionally, slice phrases in Edison, duplicate chops rhythmically, and automate pitch or Gross Beat repeats.
- **Mix priorities:** Preserve vocal recognition, control sub buildup, and avoid mud from slowed reverbs.
- **Avoid/hybridize:** Avoid treating any slowed song as automatically chopped and screwed; hybridize with phonk samples or ambient textures while keeping chop logic audible.

### Latin Trap
- **Status/neighbours:** Established Latin hip-hop branch; neighbours include Atlanta Trap, Reggaeton/Dembow, Dancehall, and Latin Pop.
- **BPM/feel:** Start around 120–160 BPM in double-time notation; trap half-time with Latin melodic and rhythmic inflections.
- **Drums:** Trap hats/snares with occasional dembow, dancehall, or Latin percussion accents.
- **Bass:** Melodic 808s following Spanish-language vocal phrasing and minor-key harmony.
- **Harmony/melody/vocal:** Guitar, piano, strings, reggaeton-style melodies, and Spanish rap/singing with Auto-Tune.
- **Signature/arrangement:** Trap verses, melodic hooks, reggaeton-adjacent bridges, and drops that may switch between half-time and dembow feel.
- **FL build:** Program trap drums in the Channel Rack, add Latin percussion as separate Playlist patterns, draw 808 slides under vocal phrases, and automate section changes between trap and dembow grids.
- **Mix priorities:** Spanish vocal clarity, 808 tuning, percussion brightness, and hook width.
- **Avoid/hybridize:** Avoid reducing it to trap with Spanish lyrics only; hybridize through dembow rhythm, salsa/bachata harmony, or Latin pop songwriting.

### UK Drill
- **Status/neighbours:** Established UK hip-hop branch; neighbours include Chicago Drill, Brooklyn Drill, Grime, Trap, and UK Garage.
- **BPM/feel:** Start around 138–145 BPM; half-time, sliding, and tense.
- **Drums:** 3+3+2 hi-hat feel, snare displaced in the second bar, sparse kicks, and sharp percussion.
- **Bass:** Sliding 808s with portamento, pitch bends, and rhythmic answers to the vocal.
- **Harmony/melody/vocal:** Dark piano, strings, choir, bells, harmonic-minor color, and direct UK rap delivery.
- **Signature/arrangement:** Cold intro, verse pressure, hook repetition, drum/bass drops, and minimal melodic relief.
- **FL build:** Draw hats in the Piano Roll with triplet groupings, set 808s to monophonic with slide notes, offset second-bar snares manually, and arrange dark loops as Playlist patterns.
- **Mix priorities:** 808 slide clarity, snare crack, vocal presence, and low-end control when slides overlap.
- **Avoid/hybridize:** Avoid generic trap hats and static 808s; hybridize with grime synths, garage swing, or orchestral samples while keeping drill rhythm.

### Future Bass
- **Status/neighbours:** Established EDM branch; neighbours include Melodic Dubstep, Kawaii Future Bass, EDM Trap, and Pop-EDM.
- **BPM/feel:** Start around 140–175 BPM; half-time drums with bright, emotional chord movement.
- **Drums:** Trap-influenced kick/snare, crisp hats, claps, and fills that set up chord drops.
- **Bass:** Sub follows chord roots while detuned supersaw chords create the perceived bass/midrange mass.
- **Harmony/melody/vocal:** Major or bright minor progressions, vocal chops, piano, plucks, and singable toplines.
- **Signature/arrangement:** Verse/build/drop structure where chords pulse through volume, filter, or sidechain movement.
- **FL build:** Stack supersaws in Sytrus/Harmor/Serum/Vital, automate Fruity Balance or filter cutoff for chord pumping, chop vocals in Edison, and arrange drops as Playlist chord blocks.
- **Mix priorities:** Chord width without phase loss, sub separation, vocal chop clarity, and controlled supersaw harshness.
- **Avoid/hybridize:** Avoid static supersaw walls; hybridize with kawaii sound design, folk instruments, or trap drums while keeping chord motion central.

### Kawaii Future Bass
- **Status/neighbours:** Internet/Japanese-influenced Future Bass branch; neighbours include Future Bass, Denpa, Japanese Techno Pop, and Vocaloid-adjacent pop.
- **BPM/feel:** Start around 140–175 BPM; bright, bouncy, and exaggeratedly cute.
- **Drums:** Future Bass/trap drums with extra percussion, toy-like hits, and playful fills.
- **Bass:** Clean sub under sparkling chords; bass supports cuteness rather than aggression.
- **Harmony/melody/vocal:** Chiptune arpeggios, music-box/bell tones, anime/game-like samples, pitched vocals, and major-key hooks.
- **Signature/arrangement:** Cute intro, vocal chop hook, chord drop, breakdown with toy instruments, and final drop with added arpeggios.
- **FL build:** Layer square-wave arps and bells in the Channel Rack, automate chord pumping, slice vocal chops in Edison, and use Playlist automation for pitch/formant playfulness.
- **Mix priorities:** Sparkle without painful highs, chord/sub separation, and vocal chop intelligibility.
- **Avoid/hybridize:** Avoid treating “kawaii” as random high pitch; hybridize with denpa energy, city-pop harmony, or chiptune while keeping melodic charm.

### Folk House
- **Status/neighbours:** Arrangement overlay on Progressive/Melodic House; neighbours include Melodic House, Progressive House, Country Pop, and Acoustic Pop.
- **BPM/feel:** Start around 118–128 BPM; warm, open, and song-led.
- **Drums:** Four-on-the-floor kick, soft claps, shakers, and house percussion under acoustic instruments.
- **Bass:** Warm house bass following roots, often sidechained gently to the kick.
- **Harmony/melody/vocal:** Acoustic guitar, piano, folk/country vocal, strings, and a melody first presented acoustically then translated to synth lead.
- **Signature/arrangement:** Acoustic verse, gradual house build, emotional drop, breakdown returning to guitar/vocal, and final lift.
- **FL build:** Record or program guitar/piano in the Playlist, build house drums in the Channel Rack, sidechain bass/pads in the Mixer, and automate filter/reverb between acoustic and electronic sections.
- **Mix priorities:** Vocal/guitar intimacy, kick warmth, bass control, and smooth transition from acoustic to synth sections.
- **Avoid/hybridize:** Avoid pasting a folk vocal over an unrelated house loop; hybridize by making the drop melody grow from the acoustic theme.

### Christian EDM / CEDM
- **Status/neighbours:** Thematic overlay, not a single rhythm genre; neighbours include Progressive House, Future Bass, EDM Trap, Gospel/Worship, and Christian Pop.
- **BPM/feel:** Use the host genre’s range, commonly 118–150 BPM; uplifting, communal, and hook-led.
- **Drums:** Host-genre drums—four-on-the-floor, future-bass half-time, trap, or dubstep—chosen to serve congregational or festival energy.
- **Bass:** Host-genre bass with clear root movement under hymn or worship harmony.
- **Harmony/melody/vocal:** Hymn melodies, Christian themes, praise/worship toplines, choir, piano, and congregational chant hooks.
- **Signature/arrangement:** Reverent intro, build, celebratory drop, worship breakdown, and final chorus/drop that returns to the lyrical theme.
- **FL build:** Start from the host genre template, arrange hymn/worship chords in the Piano Roll, layer choir/piano in the Channel Rack, and automate drops so lyrics remain intelligible.
- **Mix priorities:** Lyric clarity, choir width, emotional lift, and low-end power without obscuring the message.
- **Avoid/hybridize:** Avoid labeling any EDM track Christian only because it sounds uplifting; hybridize by naming both layers, such as Christian Progressive House or Christian Future Bass.

### Gospel / Worship / CCM
- **Status/neighbours:** Established Christian music family; neighbours include Christian EDM, Contemporary R&B, Soul, Pop Rock, and Hymnody.
- **BPM/feel:** Start around 65–130 BPM depending on ballad, praise, gospel, or CCM pop form; dynamics follow lyrical and congregational function.
- **Drums:** Live-feeling kit, gospel chops, brushes, claps, tambourine, or pop-rock drums; worship often uses steady builds.
- **Bass:** Electric bass with gospel runs, worship root support, or CCM pop movement.
- **Harmony/melody/vocal:** Piano, organ, guitar, choir, call-and-response, extended gospel chords, and lead vocals designed for participation or testimony.
- **Signature/arrangement:** Verse/pre-chorus/chorus/bridge, repeated worship bridge, key lift, choir entrance, and dynamic swell rather than EDM drop.
- **FL build:** Program piano/organ/bass in the Piano Roll with humanized timing, record or layer choir parts in the Playlist, use mixer buses for choir/vocal reverb, and automate dynamics by section.
- **Mix priorities:** Lead vocal and lyric clarity, choir blend, piano/organ separation, and natural dynamic range.
- **Avoid/hybridize:** Avoid confusing it with Christian EDM; hybridize only when electronic drop structure is intentionally added to gospel/worship songwriting.

### K-Pop
- **Status/neighbours:** Established Korean popular-music system; neighbours include EDM K-Pop, J-Pop, Contemporary R&B, Hip-Hop, and Dance Pop.
- **BPM/feel:** Start around 90–150 BPM depending on concept; precise, choreography-aware, and section-driven.
- **Drums:** Pop, trap, house, R&B, or hip-hop drums chosen per section; rhythmic switches support dance and vocal parts.
- **Bass:** Synth bass, 808s, funk bass, or house bass following concept and choreography accents.
- **Harmony/melody/vocal:** Group vocals, rap verses, pre-chorus lift, killing part, chant hook, harmonies, ad-libs, and frequent melodic contrast.
- **Signature/arrangement:** Intro, verse, pre-chorus, chorus, post-chorus/dance break, rap bridge, final chorus variation, and member-part distribution.
- **FL build:** Arrange sections as color-coded Playlist blocks, program drums/bass per concept, comp vocals on separate mixer tracks, and automate effects for transitions and killing parts.
- **Mix priorities:** Vocal group balance, rap/singing contrast, hook impact, and clean transitions between genre sections.
- **Avoid/hybridize:** Avoid treating K-Pop as only EDM drops; hybridize by assigning each section a clear function—vocal, rap, dance, chant, or emotional lift.

### EDM K-Pop
- **Status/neighbours:** Hybrid production approach inside K-Pop; neighbours include Bigroom House, Future Bass, Moombahton, EDM Trap, and Dance Pop.
- **BPM/feel:** Start around 120–150 BPM; festival energy compressed into pop-song sections.
- **Drums:** Four-on-the-floor, moombahton/dembow, trap, or future-bass drums depending on drop type.
- **Bass:** Bigroom bass, future-bass sub, 808s, or electro bass stabs synchronized to choreography.
- **Harmony/melody/vocal:** K-Pop toplines, group chants, rap breaks, title-phrase hooks, and short melodic drops.
- **Signature/arrangement:** Pre-chorus as build, short drop as chorus or post-chorus, dance break, and frequent section changes.
- **FL build:** Build drop patterns in the Channel Rack, arrange vocal/rap/dance sections in the Playlist, automate risers and impacts, and sidechain synths/bass to kick.
- **Mix priorities:** Drop impact without burying group vocals, chant clarity, and loudness balance between pop and EDM sections.
- **Avoid/hybridize:** Avoid making the drop longer than the song’s vocal identity can support; hybridize by naming the EDM host genre for each drop.

### J-Pop
- **Status/neighbours:** Established Japanese popular-music umbrella; neighbours include Japanese Techno Pop, City Pop, Anison, Vocaloid-adjacent pop, Rock, and R&B.
- **BPM/feel:** Start around 80–180 BPM depending on ballad, idol, rock, or dance form; melody and lyrical phrasing lead.
- **Drums:** Pop, rock, dance, hip-hop, or electronic drums; fills and section accents follow Japanese song structure.
- **Bass:** Electric bass, synth bass, or 808s supporting rich chord movement and melodic bass lines.
- **Harmony/melody/vocal:** Dense syllable melodies, royal-road and other expressive progressions, key changes, strings, piano, guitar, synths, and clear Japanese vocals.
- **Signature/arrangement:** A-melody, B-melody, chorus, interlude, bridge/C-melody, final chorus lift, and careful intro/outro identity.
- **FL build:** Map A/B/chorus sections in the Playlist, voice chords and bass in the Piano Roll, layer piano/strings/guitar/synths in the Channel Rack, and automate vocal effects by section.
- **Mix priorities:** Japanese lyric intelligibility, melody prominence, chord richness without mud, and dynamic lift into the final chorus.
- **Avoid/hybridize:** Avoid reducing J-Pop to one chord progression; hybridize by specifying idol, rock, R&B, city-pop, anison, or electronic branch.

### Japanese Techno Pop
- **Status/neighbours:** Established Japanese electronic-pop lineage; neighbours include J-Pop, Synthpop, Electro House, Eurobeat, Anison, and Denpa.
- **BPM/feel:** Start around 120–160 BPM; mechanical, bright, and melody-dense, with branch differences in groove and density.
- **Drums:** Nakata branch favors electro/house/club grids and maximal pop impact. fripSide branch favors fast digital J-pop/anison drive with Eurobeat and historical trance-pop lineage.
- **Bass:** Nakata branch uses electro bass, sidechained synth bass, and dense low-mid movement. fripSide branch uses driving synth bass under arpeggios and guitar accents.
- **Harmony/melody/vocal:** Nakata branch combines processed female/group vocals, chiptune/electro colors, jazz-tinged chords, and maximal hooks. fripSide branch combines clear anison vocals, rapid synth arpeggios, piano figures, and heroic melodies.
- **Signature/arrangement:** Nakata branch builds pop sections through sound-design escalation. fripSide branch builds anime-opening momentum through intro riff, verse drive, pre-chorus lift, and large chorus.
- **FL build:** For Nakata style, stack electro synths, automate sidechain/filter movement, and arrange dense Playlist sections. For fripSide style, program arpeggios and piano in the Piano Roll, layer guitar/synth leads, and keep vocal sections clearly separated in the Mixer.
- **Mix priorities:** Nakata branch needs density control and vocal cut. fripSide branch needs arpeggio clarity, vocal brightness, and bass drive without masking the chorus.
- **Avoid/hybridize:** Do not merge Nakata and fripSide into one sound; note fripSide’s trance-pop lineage as part of its digital J-pop/anison grammar.

### Chicago Drill
- **Status/neighbours:** Established hip-hop subgenre; neighbours Atlanta Trap, UK Drill, New York Drill, Footwork.
- **BPM/feel:** 120–150 BPM programmed half-time or 60–75 BPM feel; dark, confrontational, and cinematic.
- **Drums:** Trap kick/snare, busy hats, crashes, snare rolls, and sparse percussion.
- **Bass:** Deep 808s with long decay and simple root movement.
- **Harmony/melody/vocal:** Synth brass, bells, piano, strings, and ominous minor-key loops.
- **Signature/arrangement:** Intro, verses, hook, verse, hook; beat changes are sparse and vocal-led.
- **FL build:** Program 808/hats in Piano Roll, layer brass/bells, leave vocal space, and arrange song sections in Playlist.
- **Mix priorities:** 808 weight, vocal dominance, hat detail, and dark loop clarity.
- **Avoid/hybridize:** Avoid UK drill sliding-808/snare grammar as default; hybridize with Footwork percussion while keeping Chicago trap-drill weight.

### New York / Brooklyn Drill
- **Status/neighbours:** Established hip-hop subgenre; neighbours UK Drill, Chicago Drill, Jersey Club, Sample Drill.
- **BPM/feel:** 138–150 BPM; bouncy, sample-led, and confrontational.
- **Drums:** UK-drill-influenced snare placement, shuffled hats, kicks, and club percussion.
- **Bass:** Sliding 808s, deep sub, and rhythmic bass answers.
- **Harmony/melody/vocal:** Chopped soul, pop, or classical samples, piano, strings, and memorable vocal fragments.
- **Signature/arrangement:** Sample intro, verse, hook, verse, hook, with drops around sample chops.
- **FL build:** Chop cleared samples in Slicex, program sliding 808s and hats in Piano Roll, and arrange vocal sections in Playlist.
- **Mix priorities:** Sample hook, 808 slide clarity, snare bounce, and vocal presence.
- **Avoid/hybridize:** Avoid uncleared iconic samples and generic UK drill copying; hybridize with Jersey Club bounce while keeping NY sample-drill identity.

### Detroit Trap
- **Status/neighbours:** Regional hip-hop style; neighbours Atlanta Trap, Chicago Drill, Flint/Michigan rap, Plugg.
- **BPM/feel:** 130–160 BPM; raw, minimal, off-kilter, and vocal-forward.
- **Drums:** Hard kick/snare, sparse hats, claps, and unconventional fills.
- **Bass:** Punchy 808s, short bass hits, and gaps that let flow lead.
- **Harmony/melody/vocal:** Dark piano, bells, strings, or almost no melody; ad-libs become texture.
- **Signature/arrangement:** Loop-based verses/hooks with minimal beat switches.
- **FL build:** Program sparse drums/808s in Piano Roll, keep melody minimal, comp punchy vocals/ad-libs, and arrange loop sections in Playlist.
- **Mix priorities:** Vocal punch, 808 impact, raw midrange, and controlled distortion.
- **Avoid/hybridize:** Avoid polished Atlanta trap density; hybridize with Plugg softness while keeping Detroit rawness and flow space.

### Plugg
- **Status/neighbours:** Internet trap subgenre; neighbours Pluggnb, Cloud Rap, Detroit Trap, Jerk.
- **BPM/feel:** 120–150 BPM; dreamy, minimal, and bell-led.
- **Drums:** Soft trap kick/snare, light hats, rimshots, and sparse percussion.
- **Bass:** Round 808s or synth bass with gentle movement.
- **Harmony/melody/vocal:** Bell/pluck melodies, pads, electric piano, and hazy minor/major loops.
- **Signature/arrangement:** Loop verses/hooks with subtle drops and vocal-led changes.
- **FL build:** Program bells/808s in Piano Roll, layer pads, use soft Mixer compression/reverb, and arrange loop sections.
- **Mix priorities:** Bell clarity, soft 808, vocal intimacy, and uncluttered space.
- **Avoid/hybridize:** Avoid Pluggnb R&B chord/vocal density if aiming at original Plugg; hybridize with Cloud Rap atmosphere while keeping minimal trap bounce.

### Jerk
- **Status/neighbours:** Internet rap microgenre; neighbours Plugg, Digicore, Cloud Rap, Milwaukee Lowend, Hyperpop.
- **BPM/feel:** 140–180 BPM; fast, melodic, off-kilter, and internet-native.
- **Drums:** Fast trap/club drums, claps, hats, and abrupt fills.
- **Bass:** Bouncy 808s or synth bass with melodic movement.
- **Harmony/melody/vocal:** Bright synths, plucks, chopped samples, and playful vocal delivery.
- **Signature/arrangement:** Short songs, rapid hooks, beat switches, and meme-like repetition.
- **FL build:** Program fast drums/bass in Piano Roll, chop samples, layer bright synths, and arrange compact Playlist sections.
- **Mix priorities:** Vocal energy, bass bounce, synth clarity, and controlled chaos.
- **Avoid/hybridize:** Avoid generic hyperpop maximalism; hybridize with Plugg softness while keeping jerk speed and off-kilter flow.

### Dance-Pop
- **Status/neighbours:** Established pop family; neighbours Electropop, Tropical House, Eurodance, K-Pop, J-Pop.
- **BPM/feel:** 100–130 BPM; hook-led, polished, and choreography-friendly.
- **Drums:** Pop kick/snare/clap, hats, percussion, and dance groove.
- **Bass:** Synth or electric bass following chord roots with rhythmic hooks.
- **Harmony/melody/vocal:** Bright chords, plucks, piano, guitar, synth leads, and stacked pop vocals.
- **Signature/arrangement:** Intro hook, verse, pre-chorus, chorus, post-chorus, bridge, final chorus.
- **FL build:** Write topline/chords/bass in Piano Roll, layer drums and synths, comp stacked vocals, and arrange pop sections in Playlist.
- **Mix priorities:** Vocal hook, chorus lift, bass groove, and radio translation.
- **Avoid/hybridize:** Avoid EDM drop structure replacing chorus; hybridize with Tropical House or Eurodance while keeping song form.

### Synthpop / Electropop
- **Status/neighbours:** Established electronic-pop family; neighbours New Wave, Italo Disco, Dance-Pop, Hyperpop, Japanese Techno Pop.
- **BPM/feel:** 100–140 BPM; melodic, synthetic, and song-led.
- **Drums:** Drum-machine kick/snare, hats, claps, and electronic percussion.
- **Bass:** Sequenced synth bass, octave pulses, or melodic basslines.
- **Harmony/melody/vocal:** Analog/digital pads, arpeggios, synth leads, piano, and clear pop vocals.
- **Signature/arrangement:** Verse/pre-chorus/chorus with synth hooks and bridge.
- **FL build:** Sequence bass/arps in Piano Roll, layer pads/leads, comp vocals, and arrange pop sections in Playlist.
- **Mix priorities:** Vocal clarity, synth hook, bass pulse, and stereo width.
- **Avoid/hybridize:** Avoid generic EDM supersaw drops; hybridize with Italo Disco or New Wave guitar while keeping synth-pop songwriting.

### Indie Pop / Bedroom Pop
- **Status/neighbours:** Established pop family; neighbours Dream Pop, Lo-Fi HipHop, J-Pop, Synthpop, Alternative R&B.
- **BPM/feel:** 70–130 BPM; intimate, melodic, and DIY.
- **Drums:** Soft live or programmed drums, shaker, rimshots, and loose percussion.
- **Bass:** Warm electric/synth bass with simple melodic movement.
- **Harmony/melody/vocal:** Jangly guitar, Rhodes, synths, samples, and close, imperfect vocals.
- **Signature/arrangement:** Verse/chorus song form with intimate dynamics and melodic hooks.
- **FL build:** Record or program guitar/keys, humanize drums, comp close vocals, and arrange song sections in Playlist.
- **Mix priorities:** Vocal intimacy, guitar/keys warmth, bass support, and controlled lo-fi texture.
- **Avoid/hybridize:** Avoid sterile pop polish or fake lo-fi noise; hybridize with Dream Pop reverb while keeping song clarity.

## 11D. Regional, Japanese, Rock, Cinematic, and R&B Cards

### Afrobeats
- **Status/neighbours:** Established West African popular-music umbrella, centred especially in Nigeria and Ghana; neighbours include Afrobeat (singular, Fela Kuti's tradition), highlife, hiplife, dancehall, amapiano, and contemporary R&B. Do not use it as a synonym for all African dance music.
- **BPM/feel:** Start around 95-115 BPM with a relaxed, rolling, body-led groove; some records sit lower or push toward dance tempos.
- **Drums:** Interlocking kick, rim/clave-like accents, shakers, congas, and syncopated percussion; the groove should breathe rather than march in a rigid four-on-the-floor line.
- **Bass:** Round, melodic, and rhythmically conversational; leave gaps for percussion and vocal phrases instead of filling every subdivision.
- **Harmony/melody/vocal:** Bright guitar or keyboard figures, call-and-response hooks, Pidgin English and local-language phrasing where appropriate, and melodies designed for communal repetition.
- **Signature/arrangement:** Percussion layers enter gradually, hooks return early and often, and breakdowns usually thin the groove rather than creating an EDM-style riser/drop divide.
- **FL build:** Build separate Channel Rack patterns for kick/snare, shaker, congas, and melodic percussion; use Piano Roll velocity and small timing offsets for hand-played parts, then arrange percussion entrances as Playlist automation/clips. Route percussion to a Mixer bus with gentle saturation and short room ambience.
- **Mix priorities:** Vocal intelligibility, percussion separation, warm low-mids, and a bass that supports without masking the kick.
- **Avoid/hybridize:** Avoid generic “tribal” sample-pack decoration. Hybridize through rhythm and phrasing first; amapiano log drums or dancehall drums change the identity and should be named as a fusion.

### Amapiano
- **Status/neighbours:** Established South African dance genre; neighbours include deep house, kwaito, jazz, lounge, gqom, and Afro house.
- **BPM/feel:** Start around 110-115 BPM; spacious, rolling, and patient rather than peak-time urgent.
- **Drums:** Soft but insistent kick, crisp hats, shakers, rim clicks, and syncopated percussion; space between hits is part of the groove.
- **Bass:** The log drum is a pitched, percussive bass voice with a hollow knock and melodic movement; it should answer the kick, not merely duplicate it.
- **Harmony/melody/vocal:** Jazzy extended chords, Rhodes/piano figures, airy pads, whistles, and repetitive vocal chants or soulful phrases.
- **Signature/arrangement:** Long, DJ-friendly development, gradual percussion and chord-layer changes, and log-drum variations as the main event.
- **FL build:** Program the log drum in Piano Roll with pitch bends or carefully tuned sampler notes; keep kick and log drum on separate Mixer tracks for sidechain/level control. Use Playlist clips to add shakers and chords in stages, and automate filter/reverb sends for transitions.
- **Mix priorities:** Log-drum pitch clarity, kick/log-drum separation, silky hats, and a wide but controlled stereo field.
- **Avoid/hybridize:** Avoid turning it into generic deep house with a random bass patch. Afro house hybrids need stronger house drive; gqom hybrids need darker, more broken percussion.

### Gqom
- **Status/neighbours:** Established Durban, South African club genre; neighbours include kwaito, techno, broken beat, amapiano, and Afro house.
- **BPM/feel:** Start around 120-130 BPM; tense, dark, and physically insistent.
- **Drums:** Broken kick placement, heavy toms/congas, metallic percussion, and abrupt gaps; repetition creates pressure rather than melodic release.
- **Bass:** Deep, sparse sub pulses and low percussive hits that reinforce the broken rhythm.
- **Harmony/melody/vocal:** Minimal synth stabs, sirens, chants, and short vocal commands; harmony is usually subordinate to rhythm and atmosphere.
- **Signature/arrangement:** Loops mutate through percussion subtraction, filter movement, and sudden drops into near-silence before the groove slams back.
- **FL build:** Make several Channel Rack percussion patterns with deliberately missing kick steps; use Playlist pattern swaps instead of continuous fills. Put toms and metallic hits on separate Mixer buses, automate distortion/filter sends, and use Gross Beat-style gating sparingly for cuts.
- **Mix priorities:** Kick weight, tom transients, sub control, and harshness management in metallic percussion.
- **Avoid/hybridize:** Avoid smoothing it into ordinary tech house. Amapiano hybrids should retain gqom's broken pressure or be labelled amapiano-led.

### Arabic Mahraganat
- **Status/neighbours:** Egyptian electro-shaabi/mahraganat street-pop tradition; neighbours include shaabi, Arabic pop, dabke, trap, and regional wedding/street-party music. Treat it as a living local form, not an “Arabic EDM” preset.
- **BPM/feel:** Tempo varies widely; start by choosing the rhythmic cycle and vocal delivery first, often in a fast dance range, and let maqsum-derived accent patterns define the feel.
- **Drums:** Tabla/doholla-style dum-tek patterns, sagat-like metallic accents, electronic kicks/claps, and dense hand-percussion layers.
- **Bass:** Short electronic bass stabs or synth lines that lock to percussion accents; avoid long Western house basslines that erase the cycle.
- **Harmony/melody/vocal:** Maqam-inflected melodic turns, mizmar/accordion/synth leads, heavy Auto-Tune as an expressive street-pop device, chants, and call-and-response.
- **Signature/arrangement:** Vocal boasts, crowd chants, keyboard solos, percussion breaks, and abrupt loop returns built for celebration and dancing.
- **FL build:** Program percussion as separate dum, tek, sagat, kick, and clap channels; use Piano Roll pitch slides/ornaments for lead lines rather than forcing every note to a Western scale grid. Arrange chant and keyboard sections as Playlist blocks and automate delay throws on vocal phrases.
- **Mix priorities:** Vocal presence, tabla transient clarity, bright lead synths, and controlled low end so hand percussion remains audible.
- **Avoid/hybridize:** Avoid random “oriental scale” melodies over trap drums. Learn the rhythmic cycle and vocal rhetoric; trap or EDM hybrids should preserve those markers.

### Dangdut
- **Status/neighbours:** Established Indonesian popular dance music with Malay, Indian film, Arabic, rock, and Western pop influences; neighbours include dangdut koplo, Malay pop, and Indonesian pop. It is not merely an EDM subgenre.
- **BPM/feel:** Start around 90-130 BPM depending on song style; the groove should sway and invite dance rather than rush.
- **Drums:** Kendang-led interlocking patterns, ketipung accents, tambourine, and drum kit; fills converse with the vocal.
- **Bass:** Melodic, supportive bass guitar or synth that follows chord roots while leaving room for kendang patterns.
- **Harmony/melody/vocal:** Suling, guitar, keyboard, strings, and expressive melismatic singing; emotional directness and ornament are central.
- **Signature/arrangement:** Verse/chorus song form, instrumental interludes, vocal improvisation, and dance breaks shaped by kendang cues.
- **FL build:** Program kendang as multiple one-shot channels with velocity variation, not one static loop; record or draw suling/guitar lines in Piano Roll with slides and grace notes. Use Playlist markers for vocal, interlude, and dance-break sections, and keep a Mixer bus for hand percussion.
- **Mix priorities:** Vocal emotion, kendang articulation, warm keyboards/guitars, and bass that does not flatten the sway.
- **Avoid/hybridize:** Avoid reducing dangdut to a four-on-the-floor remix grid. Koplo, funkot, or EDM versions should be named as transformations of a song tradition.

### Funkot
- **Status/neighbours:** Indonesian club/remix form drawing on house, dangdut, Eurodance, techno, and local remix culture; neighbours include jedag jedag, Indo bounce, koplo, and happy hardcore.
- **BPM/feel:** Start around 160-220 BPM; frantic, bright, and deliberately overstimulating.
- **Drums:** Fast four-on-the-floor or driving kick, cowbell/woodblock patterns, chopped breaks, and relentless hats.
- **Bass:** Short, punchy bass notes or offbeat synth bass that keeps the high tempo moving without turning to mud.
- **Harmony/melody/vocal:** High synth leads, familiar pop/dangdut vocal samples, chants, and instantly recognisable hooks; remix recognition is part of the pleasure.
- **Signature/arrangement:** Rapid loop turnover, sirens, vocal chops, break insertions, and drops that arrive before the listener can settle.
- **FL build:** Slice breaks and vocal hooks in Edison/Slicex, trigger them from Channel Rack patterns, and keep kick/bass notes short in Piano Roll. Use Playlist automation for pitch risers, filter sweeps, and sudden mute cuts; check mono compatibility on the Mixer master.
- **Mix priorities:** Transient clarity at high density, cowbell control, vocal-hook intelligibility, and low-end brevity.
- **Avoid/hybridize:** Avoid making it merely sped-up house. Dangdut/koplo hybrids need local rhythmic/vocal markers; jedag jedag hybrids need edit-driven drops.

### Jedag Jedag
- **Status/neighbours:** Indonesian internet/edit-driven label, also written jedag-jedug; neighbours include Indonesian breakbeat, Indo bounce, funkot, dangdut koplo, and phonk edits. It is as much a video-edit format as a stable genre.
- **BPM/feel:** Start around 140-180 BPM, but design around impact points for zooms, flashes, and cuts rather than a fixed tempo law.
- **Drums:** Huge kicks, clipped snares/claps, breakbeat fragments, and silence immediately before impacts.
- **Bass:** Distorted, exaggerated low-end hits and short bass drops that feel like visual punches.
- **Harmony/melody/vocal:** Recognisable vocal fragments, dangdut/pop hooks, sirens, and meme sounds; melody often serves the edit.
- **Signature/arrangement:** Build, cut, impact, repeat; the arrangement is a sequence of audiovisual shocks rather than a conventional song arc.
- **FL build:** Place impact markers in the Playlist, align kick/bass clips to cut points, and use automation clips for pitch dives and volume cuts. Keep a separate Mixer impact bus with clipping/saturation, and export a version with headroom if the video editor will add processing.
- **Mix priorities:** Impact translation on phone speakers, controlled clipping, and enough silence for hits to feel large.
- **Avoid/hybridize:** Avoid presenting it as a centuries-old traditional genre or a precise BPM formula. Funkot hybrids are faster and more continuous; phonk hybrids need cowbell/808 language.

### Moombahton
- **Status/neighbours:** Established hybrid of Dutch/electro house production with reggaeton/dancehall dembow rhythm; neighbours include moombahcore, reggaeton, dancehall, and electro house.
- **BPM/feel:** Start around 108-115 BPM; heavy, swaggering, and dancefloor-focused.
- **Drums:** Dembow snare pattern, house-sized kick, Latin/Caribbean percussion, and sharp claps.
- **Bass:** Thick synth bass or sub stabs placed around dembow accents, with space for the snare pattern to speak.
- **Harmony/melody/vocal:** Portamento lead synths, horn-like stabs, vocal chops, and call-and-response phrases.
- **Signature/arrangement:** EDM build/drop framing slowed into a dembow groove; breakdowns often spotlight percussion and vocal hooks.
- **FL build:** Program dembow drums in Channel Rack before adding house synths; draw lead portamento in Piano Roll with overlapping notes/slide notes where the instrument supports them. Use Playlist risers and Mixer sidechain from kick to bass/pads.
- **Mix priorities:** Snare pattern clarity, kick/bass weight, lead-synth aggression without harshness.
- **Avoid/hybridize:** Avoid simply slowing a bigroom track. Reggaeton hybrids need song/vocal structure; moombahcore adds dubstep-like bass violence.

### Reggaeton / Dembow
- **Status/neighbours:** Established Puerto Rican/Latin urban genre built on dembow rhythm with Jamaican dancehall roots; neighbours include Latin trap, dancehall, moombahton, and Latin pop. Dembow also names the rhythm and a Dominican scene, so specify context.
- **BPM/feel:** Start around 85-100 BPM; confident, repetitive, and built for perreo/dancefloor movement.
- **Drums:** The dembow kick/snare pattern is the identity; add rimshots, hats, and percussion without obscuring its bounce.
- **Bass:** Deep, simple sub or synth bass following vocal rhythm and chord roots.
- **Harmony/melody/vocal:** Minor-key keyboard/guitar loops, romantic or boastful Spanish-language vocal delivery, ad-libs, and hooks designed for repetition.
- **Signature/arrangement:** Intro hook, verses, pre-chorus lift, chorus, and dembow breaks; the beat rarely disappears for long.
- **FL build:** Create a locked dembow Channel Rack pattern, then vary hats/percussion in cloned patterns. Record vocals to Playlist tracks with comping lanes, route ad-libs to delay/reverb sends, and automate bass level under dense vocal phrases.
- **Mix priorities:** Vocal upfront, dembow snare snap, sub consistency, and percussion that does not fight Spanish consonants.
- **Avoid/hybridize:** Avoid treating dembow as a generic Latin loop. Moombahton is faster/EDM-framed; Latin trap shifts toward trap drums and rap cadence.

### Dancehall
- **Status/neighbours:** Established Jamaican popular music and soundsystem culture; neighbours include reggae, dub, reggaeton, Afrobeats, and UK bass. The riddim system—multiple artists voicing the same backing—is culturally central.
- **BPM/feel:** Start around 90-115 BPM for many modern riddims, with wide variation by era; groove should invite wining and selector rewinds.
- **Drums:** Digital kick/snare/clap patterns, rimshots, and syncopated percussion; space is left for the deejay's rhythm.
- **Bass:** Heavy synth bass or sub lines that answer vocal phrases and define the riddim.
- **Harmony/melody/vocal:** Patois deejay chat, singjay melodies, chant hooks, and sparse keyboard/guitar stabs.
- **Signature/arrangement:** Riddim intro, vocal entrance, hook repetition, and drops/breaks for crowd reaction.
- **FL build:** Build the riddim as reusable Playlist blocks, keep vocal tracks separate for alternate voicings, and use Mixer sends for dub delays on selected words. Program bass in Piano Roll with short/long note contrast rather than constant sustain.
- **Mix priorities:** Vocal rhythm intelligibility, bass weight, snare/clap snap, and delay throws that do not blur the chat.
- **Avoid/hybridize:** Avoid fake patois or generic “island” presets. Afrobeats/reggaeton hybrids should credit the riddim logic and keep vocal cadence authentic to the chosen scene.

### Baile Funk / Montagem
- **Status/neighbours:** Brazilian funk from Rio favela party culture; montagem is a remix/edit practice that recombines funk tracks, samples, and effects. Neighbours include Brazilian phonk, tamborzão, funk mandelão, and global club edits.
- **BPM/feel:** Start around 130-150 BPM for many modern forms, with older/classic feels lower; the groove is urgent, repetitive, and bodily.
- **Drums:** Tamborzão-derived kick/snare patterns, sharp claps, atabaque-like percussion references, and looped drum cells.
- **Bass:** Heavy, clipped bass hits or synth lines that punch through phone and party systems.
- **Harmony/melody/vocal:** Portuguese chants, MC phrases, sampled hooks, sirens, and minimal melodic loops; repetition and local slang matter.
- **Signature/arrangement:** Loop pressure, chant drops, sample flips, and montagem-style abrupt recombination.
- **FL build:** Slice drum cells and vocal samples in Slicex, arrange montagem cuts directly as Playlist audio clips, and use Mixer clipping/saturation on a drum bus. Keep alternate clean and clipped masters if distribution requires headroom.
- **Mix priorities:** Kick/clap impact, vocal chant clarity, controlled distortion, and mono punch.
- **Avoid/hybridize:** Avoid calling every Brazilian sample “phonk.” Brazilian phonk is a later internet fusion; baile funk has its own party, MC, and neighbourhood culture.

### Guaracha
- **Status/neighbours:** Latin club form with Cuban guaracha roots and modern electronic guaracha/guaracha house scenes; neighbours include tribal house, Latin house, reggaeton, and EDM. Specify whether the reference is traditional Cuban song or modern club guaracha.
- **BPM/feel:** Modern club versions often start around 125-135 BPM; bright, percussive, and relentless.
- **Drums:** Four-on-the-floor kick with congas, bongos, cowbell, guiro-like patterns, and syncopated claps.
- **Bass:** Rolling or offbeat synth bass that leaves room for hand percussion.
- **Harmony/melody/vocal:** Trumpet/synth stabs, piano montuno-like figures, Spanish chants, and call-and-response hooks.
- **Signature/arrangement:** Percussion build, chant drop, breakdown with piano/brass, then a harder return.
- **FL build:** Layer Channel Rack percussion patterns at different cycle lengths, draw montuno-like piano figures in Piano Roll, and arrange chant/brass stabs as Playlist call-and-response clips. Sidechain pads lightly to kick on the Mixer.
- **Mix priorities:** Hand-percussion separation, brass stab brightness, kick/bass drive.
- **Avoid/hybridize:** Avoid generic “Latin house” labelling when the reference is Cuban tradition. Tribal hybrids emphasise drum loops; reggaeton hybrids need dembow.

### Kuduro
- **Status/neighbours:** Angolan electronic dance music from Luanda, shaped by local percussion, house/techno, soca/zouk influences, and street dance culture; neighbours include Afro house, batida, and global club.
- **BPM/feel:** Start around 130-145 BPM; fast, angular, and joyfully aggressive.
- **Drums:** Syncopated kicks, sharp snares/claps, conga-like patterns, and abrupt rhythmic turns.
- **Bass:** Short synth bass stabs and sub pulses locked to percussion accents.
- **Harmony/melody/vocal:** Portuguese/Kimbundu chants, call-and-response, bright synth riffs, and dance-command vocals.
- **Signature/arrangement:** Percussion breaks, chant sections, and sudden pattern switches built for dancers.
- **FL build:** Program drums as interlocking Channel Rack cells, then clone patterns with one percussion layer removed for breaks. Use Playlist automation for filter throws and Mixer buses to keep dry percussion upfront.
- **Mix priorities:** Percussion transient separation, chant intelligibility, and bass that punches without smearing fast patterns.
- **Avoid/hybridize:** Avoid treating kuduro as generic Afro house. Batida is a related Lisbon/Afro-Portuguese development; name the scene being referenced.

### Budots
- **Status/neighbours:** Filipino electronic dance style associated with Davao and local party/remix culture; neighbours include budots remixes, Pinoy pop edits, happy hardcore, and Southeast Asian club forms.
- **BPM/feel:** Start around 140-160 BPM; playful, bouncy, and deliberately kitschy.
- **Drums:** Driving kick, bright claps/snares, cowbell-like percussion, and simple looped drum cells.
- **Bass:** Bouncy synth bass or short offbeat notes that keep the humour light rather than heavy.
- **Harmony/melody/vocal:** Familiar pop hooks, novelty samples, sirens, whistles, and cheerful synth leads.
- **Signature/arrangement:** Instant hook, loop repetition, comic sample drops, and remix-style section changes.
- **FL build:** Chop hooks in Edison, trigger them from Channel Rack/Slicex, and arrange sample jokes as Playlist clips with precise mute cuts. Use a bright Mixer chain with controlled high-frequency saturation.
- **Mix priorities:** Hook recognition, kick bounce, and preventing novelty samples from becoming harsh.
- **Avoid/hybridize:** Avoid mocking the local party culture as “bad taste.” Funkot hybrids are faster/denser; Pinoy pop hybrids keep song structure.

### Mandopop / Guofeng
- **Status/neighbours:** Mandarin-language popular music across Taiwan, mainland China, and diaspora scenes; guofeng (“national style”) blends Chinese traditional imagery/instrumentation with pop. Neighbours include Cantopop, C-pop, Chinese R&B, and idol pop.
- **BPM/feel:** Ballads often start around 65-90 BPM and uptempo pop around 95-130 BPM; lyrical phrasing and tonal language clarity matter more than a fixed groove.
- **Drums:** Pop/R&B/rock kits, electronic drums, or restrained ballad percussion; guofeng may add Chinese percussion colours without turning every bar into a film cue.
- **Bass:** Warm, melodic pop bass; avoid EDM sub dominance under intimate vocals.
- **Harmony/melody/vocal:** Pentatonic inflections, erhu/pipa/guzheng/dizi colours where musically justified, R&B harmony, and Mandarin diction shaped by melody.
- **Signature/arrangement:** Verse/pre-chorus/chorus songcraft, key lifts, instrumental interludes, and guofeng imagery in lyrics, timbre, and staging.
- **FL build:** Sketch piano/guitar in Piano Roll, record vocal comp lanes in Playlist, and layer traditional-instrument samples as melodic answers rather than constant pads. Use Mixer vocal chains with gentle compression and tempo-synced delay.
- **Mix priorities:** Mandarin vocal intelligibility, string/plucked-instrument separation, and emotional dynamic range.
- **Avoid/hybridize:** Avoid random “Chinese scale + trap beat” shortcuts. Guofeng needs lyrical, melodic, and timbral integration; Cantopop has different language and scene history.

### Punjabi Pop / Bhangra EDM
- **Status/neighbours:** Punjabi popular music and diaspora party culture; bhangra is a Punjabi folk/dance tradition, while modern Punjabi pop blends hip-hop, R&B, and EDM. Neighbours include Bollywood, UK Asian underground, and desi hip-hop.
- **BPM/feel:** Start around 90-110 BPM for pop/hip-hop feels and 120-140 BPM for dance remixes; the dhol pattern should drive the body.
- **Drums:** Dhol accents, tumbi-like rhythmic figures, claps, and electronic kick/snare; keep folk percussion audible rather than burying it under EDM drums.
- **Bass:** Deep pop/hip-hop sub or dance bass that follows dhol accents.
- **Harmony/melody/vocal:** Punjabi vocal phrasing, tumbi/algoza colours, romantic or celebratory hooks, and call-and-response shouts.
- **Signature/arrangement:** Dhol intro, hook-first chorus, dance break, and remix drops built around recognisable folk rhythm.
- **FL build:** Program dhol as separate low/high stroke channels with velocity variation; layer electronic kick only where it reinforces the dhol. Arrange vocal hooks and tumbi riffs as Playlist blocks and sidechain pads to the main drum bus.
- **Mix priorities:** Dhol transient power, vocal presence, tumbi brightness, and sub control.
- **Avoid/hybridize:** Avoid using bhangra as a generic “Indian” label. Bollywood hybrids are film-song-led; Punjabi pop has its own language, diaspora, and party culture.

### Bollywood / Filmi EDM
- **Status/neighbours:** Hindi film-song tradition and its electronic remixes; neighbours include Indian pop, Punjabi pop, desi hip-hop, and wedding/DJ remix culture. Filmi music is song-and-scene driven, not a single rhythm.
- **BPM/feel:** Original songs vary widely; EDM remixes often start around 120-135 BPM while preserving the vocal hook's phrasing.
- **Drums:** Dholak/tabla colours, orchestral percussion, electronic kick/clap, and dance breaks that respect the original song's accents.
- **Bass:** Dance sub or synth bass under choruses; verses may need lighter pop bass.
- **Harmony/melody/vocal:** Raga-inflected melodies, strings, flute, sitar colours, playback-singer phrasing, and large emotional choruses.
- **Signature/arrangement:** Song form first, then remix intro, hook drop, instrumental dance break, and return to the beloved chorus.
- **FL build:** Tempo-map or slice the vocal hook carefully in Playlist, build drums around its accents, and use Piano Roll string/flute answers between phrases. Keep original-song sections and EDM drops on separate Mixer buses for level/space contrast.
- **Mix priorities:** Playback vocal emotion, string width, dholak/tabla clarity, and drop impact without crushing the song.
- **Avoid/hybridize:** Avoid treating all Indian music as Bollywood. Rights clearance is essential for film-song samples/remixes; Punjabi and South Indian film traditions are distinct.

### Reggae / Dub
- **Status/neighbours:** Jamaican reggae song tradition and dub's studio-as-instrument remix practice; neighbours include dancehall, ska, rocksteady, dub techno, and trip hop.
- **BPM/feel:** Start around 65-90 BPM for many reggae feels, sometimes counted double; relaxed, spacious, and bass-led.
- **Drums:** One-drop, rockers, or steppers patterns; rim clicks, hi-hat ticks, and percussion leave air around the bass.
- **Bass:** Melodic, round, and central; basslines often carry the song's identity.
- **Harmony/melody/vocal:** Offbeat guitar/keyboard skanks, organ bubbles, horns, conscious or romantic vocals, and harmonies.
- **Signature/arrangement:** Reggae keeps song form; dub strips vocals/drums in and out, throws echo/reverb, and makes mixing desk moves part of composition.
- **FL build:** Program skank chords as short Piano Roll stabs on offbeats, record bass with note-length variation, and automate Mixer send levels for dub echo throws. Use Playlist mutes/automation to perform dub dropouts.
- **Mix priorities:** Bass warmth and pitch, skank clarity, vocal presence, and echo tails that do not muddy the groove.
- **Avoid/hybridize:** Avoid generic “island” presets or fake patois. Dub techno borrows echo/chord wash but has a different club lineage.

### Vocaloid
- **Status/neighbours:** Medium/culture built around singing-synthesis software, characters, producers, illustrators, video makers, and internet song circulation; neighbours include UTAU, SynthV, CeVIO, denpa, kaiwai kyoku, J-pop, and doujin music. It is not one rhythm form and a producer using it is not automatically reducible to one genre label.
- **BPM/feel:** Any tempo; fast, syllable-dense songs are common, but ballads, rock, EDM, jazz, and experimental forms all exist.
- **Drums:** Determined by the chosen song style: rock kits, EDM kicks, breakbeats, or minimal electronic percussion.
- **Bass:** Follows the underlying genre while leaving frequency and rhythmic space for dense synthetic vocals.
- **Harmony/melody/vocal:** Tuning/phoneme editing, breaths, pitch curves, vibrato, growls, harmonies, and character voice choice are composition. Melodies may use wide leaps and rapid syllables impossible or exhausting for many human singers.
- **Signature/arrangement:** Producer-led songwriting, character/illustration/video identity, internet release, remixes/covers, and live hologram/character performance culture.
- **FL build:** Compose the backing in Channel Rack/Playlist, export a guide mix, tune vocals in the singing-synth editor, then import stems for Mixer processing. Use Piano Roll to test melody range/syllable density before tuning, and automate formant/EQ only where the voice remains intelligible.
- **Mix priorities:** Lyric intelligibility, synthetic-vocal harshness control, harmony stacking, and backing density around the voice.
- **Avoid/hybridize:** Avoid treating the character as a mere preset or ignoring voicebank licence terms. Human-vocal J-pop influenced by Vocaloid writing should be named as such, not automatically called Vocaloid.

### Denpa
- **Status/neighbours:** Japanese otaku/internet song culture associated with Akihabara, moe, absurdity, and compulsive catchiness; neighbours include akishibu-kei, Vocaloid, J-core, kawaii future bass, anison, and idol song.
- **BPM/feel:** Start around 140-180 BPM for high-energy denpa; manic, cute, and intentionally overwhelming.
- **Drums:** Four-on-the-floor, hardcore kicks, breakbeats, or hyperactive pop drums with frequent fills.
- **Bass:** Bouncy synth bass, hardcore bass, or simple pop bass supporting rapid chord movement.
- **Harmony/melody/vocal:** High-pitched chants, call-and-response, nonsense hooks, rapid-fire lyrics, bright synths, and exaggerated cuteness.
- **Signature/arrangement:** Hook saturation, sudden genre jokes, chant breaks, and choruses designed to lodge in the brain.
- **FL build:** Build chant layers as Playlist vocal clips, program call-and-response in Channel Rack patterns, and use Piano Roll arpeggios/chord stabs for constant motion. Automate pitch/formant effects carefully so lyrics remain decipherable.
- **Mix priorities:** Chant intelligibility, high-frequency control, kick/bass punch, and avoiding fatigue from constant brightness.
- **Avoid/hybridize:** Avoid reducing denpa to “cute anime song.” J-core hybrids are harder/faster; akishibu-kei is more pop/idol-facing.

### Kaiwai Kyoku
- **Status/neighbours:** Japanese internet microgenre/medium-culture (“界隈曲”) formed around imitation of a withdrawn originator's style and later related creators; neighbours include Vocaloid/UTAU song, denpa, Japanese techno-pop, and internet mystery aesthetics. It is not a single rhythm form.
- **BPM/feel:** Often mid-tempo to uptempo electronic song feels; floating unease matters more than a fixed BPM.
- **Drums:** Frequently four-on-the-floor or light electronic drums, sometimes restrained enough to feel like a loop in an empty digital space.
- **Bass:** Simple synth bass or soft low pulse supporting harmonic drift.
- **Harmony/melody/vocal:** Synthetic voices, especially UTAU-like timbres, twin vocals/choruses, cryptic or contextless lyrics, hidden/backward lyric ideas, ciphers, garbled text, and pixel-art MVs.
- **Signature/arrangement:** Cute/uncanny coexistence, unexplained worldbuilding, repeated motifs, and songs that invite decoding while withholding full explanation.
- **FL build:** Compose a sparse electronic backing in Playlist, layer synthetic-vocal stems as twin/chorus parts, and design MV-sync hits as automation/clip cuts. Use Mixer reverb/delay to create distance without washing out consonants.
- **Mix priorities:** Synthetic-vocal character, floating pads, clear motif repetition, and controlled low end.
- **Avoid/hybridize:** Respect the originator's withdrawal and the conditions under which a few works remain viewable; do not present imitation as endorsed, and be cautious with monetization, streaming release, rhythm-game submission, advertising use, or naming that trades on the originator. Analyse the style without encouraging unauthorised exploitation.

### Cutecore
- **Status/neighbours:** Split label: an older/fluid music usage for hardcore aggression fused with kawaii sounds, and a modern internet aesthetic centred on pastel kawaii imagery, sometimes adjacent to cutegore/horror. Neighbours include kawaii metal, lolicore, breakcore, denpa, J-core, and hyperpop.
- **BPM/feel:** Music versions often start around 150-200 BPM; aesthetic-only references may use Eurodance, bubblegum dance, denpa, Vocaloid, or breakcore at many tempos.
- **Drums:** Hardcore kicks, breakbeats, gabber-like distortion, or hyperactive pop drums depending on the referenced scene.
- **Bass:** Distorted kick-bass, Reese-like pressure, or bright synth bass under cute hooks.
- **Harmony/melody/vocal:** J-pop/anime-like melodies, high-pitched samples, toy sounds, and sugary hooks colliding with violent rhythm.
- **Signature/arrangement:** Cute/hard juxtaposition is the point; abrupt drops, sample jokes, and visual identity carry as much weight as harmony.
- **FL build:** Build cute melodic loops in Piano Roll, chop vocal/toy samples in Slicex, and contrast them with distorted Channel Rack kick patterns. Use Playlist hard cuts and Mixer saturation buses to keep cute and brutal layers separable.
- **Mix priorities:** Hook clarity, distortion control, and preventing high-pitched samples from becoming painful.
- **Avoid/hybridize:** Do not confuse it with kawaii metal's band/idol format or lolicore's breakcore/sample-collage lineage. If the brief is visual aesthetic only, ask which music scene should accompany it.

### Vaporwave
- **Status/neighbours:** Internet microgenre/sample culture from the early 2010s; branches include classic vaporwave, mallsoft, future funk, vaportrap, hardvapour, slushwave, and barber beats. Neighbours include city pop, French house, lo-fi hip-hop, ambient, and plunderphonics.
- **BPM/feel:** Classic forms often feel around 60-105 BPM because source material is slowed; future funk is faster and danceable. Percentage slowdown and pitch relationship matter more than a fixed BPM.
- **Drums:** Slowed funk/R&B drums, sparse electronic beats, or no drums; future funk uses four-on-the-floor and disco/funk drums.
- **Bass:** Warm sampled bass, sub reinforcement, or filtered disco basslines in future funk.
- **Harmony/melody/vocal:** Smooth jazz, lounge, corporate music, R&B, city pop, and muzak fragments looped until familiarity becomes uncanny.
- **Signature/arrangement:** Short loops, stutters, abrupt cuts, huge reverb, tape wobble, and mall/consumer-culture imagery; mallsoft emphasises empty retail space, future funk emphasises dancefloor release.
- **FL build:** Slice source loops in Edison, test Repitch versus time-stretch in Playlist audio clips, and automate filter/reverb sends for stutter transitions. Use Fruity Convolver/reverb and chorus on Mixer sends, and keep a clean sub layer separate from sampled bass.
- **Mix priorities:** Loop-point smoothness, low-mid warmth, reverb depth, and avoiding muddy sampled bass.
- **Avoid/hybridize:** Sample rights still apply; “transformed” does not automatically mean cleared. Future funk should not be labelled classic vaporwave when the intent is uptempo disco-house.

### City Pop
- **Status/neighbours:** Japanese pop style of the late 1970s-1980s drawing on funk, disco, soft rock, AOR, jazz fusion, and boogie; neighbours include kayokyoku, Japanese funk traditions, vaporwave/future funk sampling, and modern J-pop revival.
- **BPM/feel:** Start around 95-125 BPM; polished, breezy, and urban rather than club-aggressive.
- **Drums:** Tight live-feeling kit, disco hats, funk ghost notes, and precise fills.
- **Bass:** Melodic, syncopated electric bass with octave movement and chord-tone passing notes.
- **Harmony/melody/vocal:** Extended chords, Rhodes, strings, horns, chorus guitars, and sophisticated but singable Japanese pop melodies.
- **Signature/arrangement:** Verse/pre-chorus/chorus craft, instrumental breaks, key changes, and glossy studio arrangement.
- **FL build:** Program drums with velocity/ghost-note detail in Piano Roll, write bass as a melodic line rather than root notes, and layer Rhodes/strings/horns as Playlist sections. Use Mixer chorus/plate sends for period gloss without blurring transients.
- **Mix priorities:** Bassline clarity, vocal polish, string/horn width, and warm but clean high frequencies.
- **Avoid/hybridize:** Avoid confusing historical city pop with internet “Japanese funk” phonk edits. Future funk samples the surface; city pop itself is full songcraft and studio musicianship.

### Electronic Rock
- **Status/neighbours:** Hybrid of rock songwriting/instrumentation with synths, sequenced bass, electronic drums, and vocal processing; neighbours include synth-rock, industrial rock, J-pop rock, Vocaloid rock, hyperpop guitar music, and programmed rock.
- **BPM/feel:** Start around 90-160 BPM depending on substyle; dynamics between verse restraint and chorus impact are crucial.
- **Drums:** Live kit, drum machine, or layered hybrid; fills, crashes, and section dynamics must feel performed even when programmed.
- **Bass:** Electric bass, synth bass, or both; decide which owns sub and which owns attack.
- **Harmony/melody/vocal:** Guitar riffs, synth arpeggios, power chords, pop/rock choruses, and processed or shouted vocals.
- **Signature/arrangement:** Intro riff, verse, pre-chorus build, chorus, breakdown/bridge, final chorus; electronic drops can replace or intensify guitar climaxes.
- **FL build:** Program guitar/bass with velocity, strum timing, palm-mute articulations, and double-tracked Playlist clips; use amp-sim Mixer chains separately for left/right guitars. Humanise drums in Piano Roll and automate synth filters into choruses.
- **Mix priorities:** Guitar/synth separation, vocal intelligibility, kick/bass weight, and chorus width without phasey double-tracking.
- **Avoid/hybridize:** Avoid pasting a synth loop over generic rock chords. Metalcore/djent hybrids need riff precision; synth-pop hybrids need song-first restraint.

### Chiptune / Bitpop
- **Status/neighbours:** Music made with or imitating vintage computer/game sound chips; bitpop blends chip sounds with pop/rock song forms. Neighbours include game music, demoscene, J-core, denpa, and synth-pop.
- **BPM/feel:** Any tempo; start around 120-160 BPM for energetic game-like pieces or slower for exploratory moods.
- **Drums:** Noise-channel hats/snares, short kicks, and arpeggiated percussion constrained by channel count.
- **Bass:** Triangle/square basslines, rapid arpeggios implying chords, and octave jumps.
- **Harmony/melody/vocal:** Square/pulse leads, duty-cycle changes, vibrato, pitch slides, and melodies that survive with few simultaneous notes.
- **Signature/arrangement:** Channel economy is composition: lead, harmony/arpeggio, bass, and noise drums trade roles; loops and stage-like sections are common.
- **FL build:** Limit Channel Rack to a few chip-style instruments, draw arpeggios explicitly in Piano Roll, and automate duty/pitch effects where plugins allow. Arrange loops in Playlist with variation clips rather than adding unlimited layers.
- **Mix priorities:** Lead clarity, aliasing/harshness control, and bass audibility on small speakers.
- **Avoid/hybridize:** Avoid sprinkling one 8-bit arpeggio over a full EDM mix and calling it chiptune. Bitpop hybrids should keep chip timbres structurally important.

### Cinematic / Hybrid Score
- **Status/neighbours:** Production category spanning orchestral film score, hybrid orchestra, trailer music, game score, anime score, neo-classical, and piano ambient; neighbours include classical, EDM, rock, and library music.
- **BPM/feel:** Tempo follows picture/action; trailer cues often use slow pulses with huge hits, game cues need loopable energy, anime cues may follow song-like emotional arcs.
- **Drums:** Orchestral percussion, taiko-like hits, hybrid electronic drums, risers, impacts, and silence before reveals.
- **Bass:** Low strings, synth sub, braams, and pulses; distinguish musical bass from sound-design impact.
- **Harmony/melody/vocal:** Leitmotifs, string ostinatos, piano figures, choir, solo instruments, and harmonic tension/release tied to narrative.
- **Signature/arrangement:** Intro motif, build, climax, button ending for trailers; adaptive layers/loops for games; emotional theme statements for anime/film scenes.
- **FL build:** Use Playlist markers for hit points, tempo automation for picture sync, and layered string/brass/choir channels with expression automation. Route orchestra, hybrid synths, impacts, and choir to separate Mixer buses; export stems when the brief requires adaptive or editorial flexibility.
- **Mix priorities:** Motif clarity, dynamic range, low-end impact control, dialogue space, and translation from cinema speakers to headphones.
- **Avoid/hybridize:** Avoid generic “epic” loops with no motif or picture function. Trailer, game, anime, and film scoring have different timing, loop, and ending requirements.

### Contemporary R&B / Alternative R&B
- **Status/neighbours:** Modern R&B songwriting/production and its alternative/indie branch; neighbours include neo-soul, trap soul, pop, hip-hop, and electronic R&B.
- **BPM/feel:** Start around 70-105 BPM, often with half-time or swung feels; intimacy and groove matter more than density.
- **Drums:** Soft kicks, rimshots/snaps, swung hats, trap-influenced rolls, and sparse percussion.
- **Bass:** Round sub, melodic bass guitar, or 808-like tones that support vocal phrasing.
- **Harmony/melody/vocal:** Extended chords, falsetto, runs, stacked harmonies, breathy doubles, and conversational lyrical delivery.
- **Signature/arrangement:** Verse/pre-chorus/chorus with harmony lifts, vocal ad-lib tails, and breakdowns that spotlight voice.
- **FL build:** Program swung drums in Piano Roll with velocity variation, comp vocals in Playlist, and create harmony stacks on separate Mixer tracks. Automate delay/reverb sends by phrase rather than leaving one static wash.
- **Mix priorities:** Vocal intimacy, consonant clarity, warm low-mids, and sub that does not overpower the singer.
- **Avoid/hybridize:** Avoid calling every slow trap beat R&B. Neo-soul hybrids need live-feeling harmony/groove; pop hybrids need a stronger hook architecture.

### Neo-Soul / Funk
- **Status/neighbours:** Soul/funk traditions renewed through jazz harmony, hip-hop groove, and live-band feel; neighbours include contemporary R&B, jazz fusion, gospel, and lo-fi hip-hop.
- **BPM/feel:** Start around 75-115 BPM; pocket, swing, and microtiming are central.
- **Drums:** Dry, humanised kick/snare, ghost notes, open hats, and percussion that leaves space for bass and keys.
- **Bass:** Melodic, syncopated electric bass with slides, mutes, and call-and-response figures.
- **Harmony/melody/vocal:** Rhodes, clavinet, guitar chops, horns, extended chords, gospel-inflected harmonies, and expressive lead vocals.
- **Signature/arrangement:** Groove vamps, verse/chorus song form, instrumental breaks, and dynamic lifts through band interaction.
- **FL build:** Draw drums/bass in Piano Roll with deliberate timing offsets and ghost-note velocities; layer Rhodes/guitar as interlocking Playlist clips. Use Mixer saturation and short room ambience to glue the band without flattening dynamics.
- **Mix priorities:** Pocket clarity, bass/keys separation, vocal warmth, and transient life.
- **Avoid/hybridize:** Avoid quantising everything to a trap grid. Funk hybrids need rhythmic interlock, not only wah guitar or horn samples.

### Nightcore / Sped Up
- **Status/neighbours:** Edit culture based on speeding up and pitch-raising songs, plus the later sped-up remix economy; neighbours include happy hardcore, Eurodance, hyperpop, anime edits, and TikTok remix culture.
- **BPM/feel:** Often results in roughly 140-180 BPM feels, but the transformation percentage and vocal pitch shift define the effect.
- **Drums:** Original drums become brighter and more frantic; added hardcore kicks may push it toward a remix rather than a simple edit.
- **Bass:** Pitch-raised bass can lose sub weight; reinforce carefully if making an original production.
- **Harmony/melody/vocal:** Chipmunk-like vocals, accelerated hooks, and compressed emotional pacing.
- **Signature/arrangement:** Immediate hook, shortened intro, looped chorus, and visual anime/edit pairing.
- **FL build:** Use Playlist audio clips with stretch/repitch modes compared side by side, automate tempo/pitch transitions, and keep an unprocessed reference track muted for A/B checks. Master on the Mixer with attention to harsh high frequencies.
- **Mix priorities:** Vocal intelligibility, sibilance control, and retaining enough low end after pitch-up.
- **Avoid/hybridize:** Rights still apply to sped-up versions of others' songs. Happy hardcore hybrids need original hardcore drum/bass design, not only acceleration.

### Breakcore
- **Status/neighbours:** Extreme breakbeat/sample-collage genre from jungle, hardcore, IDM, and internet/netlabel culture; neighbours include jungle, hyperflip/dariacore, lolicore, speedcore, and glitch.
- **BPM/feel:** Start around 160-220 BPM or use abrupt tempo changes; chaos is structured by edits, silence, and impact.
- **Drums:** Amen and other breaks chopped into micro-edits, rolls, reversals, pitch shifts, and impossible fills.
- **Bass:** Sub drops, distorted bass stabs, and sudden low-end voids between break fragments.
- **Harmony/melody/vocal:** Sampled melodies, anime/game fragments, rave stabs, noise, and abrupt tonal collisions.
- **Signature/arrangement:** Collage sections, fake drops, tempo lurches, and density waves rather than conventional verse/drop form.
- **FL build:** Slice breaks in Slicex/Edison, trigger fragments from Piano Roll with pitch/velocity variation, and arrange large structural cuts as Playlist clips. Use Mixer buses for breaks, samples, and sub so distortion can be automated without destroying every transient.
- **Mix priorities:** Transient survival, sub control, harshness management, and intentional silence.
- **Avoid/hybridize:** Avoid random chopping with no rhythmic motive. Jungle hybrids keep groove continuity; hyperflip hybrids are more pop/sample-hook driven.

This closing part turns genre knowledge into finished audio. Treat every number as a starting point for listening, not as a rule. Change one variable at a time, level-match comparisons, and keep an unprocessed safety copy of important recordings and mixes.

### Anison
- **Status/neighbours:** Japanese media-song family; neighbours J-Pop, Idol Song, Japanese Techno Pop, Electronic Rock, Denpa.
- **BPM/feel:** 120–190 BPM depending on branch; dramatic, hook-dense, and tie-in aware.
- **Drums:** Rock, EDM, orchestral, or pop drums with strong fills and chorus impact.
- **Bass:** Electric/synth bass driving chord roots and rhythmic accents.
- **Harmony/melody/vocal:** Piano, strings, guitars, synths, brass, characterful vocals, and memorable chorus melody.
- **Signature/arrangement:** TV-size hook early, A/B melody, sabi chorus, bridge/key change, final chorus; full version expands verses.
- **FL build:** Write melody/chords/bass in Piano Roll, layer band/orchestra/synths, comp vocals, and arrange TV/full versions in Playlist.
- **Mix priorities:** Chorus memorability, vocal clarity, arrangement density, and edit points.
- **Avoid/hybridize:** Avoid treating anison as one rhythm; choose rock, EDM, orchestral, or pop branch and respect tie-in/rights context.

### Idol Song
- **Status/neighbours:** Japanese pop-performance family; neighbours J-Pop, Anison, Dance-Pop, Akishibu-kei, Denpa.
- **BPM/feel:** 110–180 BPM; bright, choreographic, and call-and-response led.
- **Drums:** Dance-pop, rock, EDM, or funk drums with chant breaks and fills.
- **Bass:** Synth/electric bass with rhythmic hooks and chorus drive.
- **Harmony/melody/vocal:** Bright synths, piano, guitars, brass, group vocals, chants, and unison hooks.
- **Signature/arrangement:** Intro chant, A/B melody, sabi, dance break, bridge, final chorus; parts distributed among members.
- **FL build:** Program backing in Piano Roll/Channel Rack, comp group vocals by part, add chants, and arrange choreography breaks in Playlist.
- **Mix priorities:** Group vocal clarity, chant impact, chorus lift, and dance-break energy.
- **Avoid/hybridize:** Avoid solo pop arrangement with no group/call-response logic; hybridize with EDM or rock while keeping idol performance structure.

### Shibuya-kei / Akishibu-kei
- **Status/neighbours:** Japanese pop microgenre family; neighbours City Pop, Bossa Nova, Lounge, Anison, Idol Song, Sample Collage.
- **BPM/feel:** 90–140 BPM; cosmopolitan, retro-futurist, and collage-led.
- **Drums:** Live or sampled drums, bossa/lounge percussion, hip-hop breaks, or house pulse.
- **Bass:** Melodic electric/synth bass with jazz-pop movement.
- **Harmony/melody/vocal:** Bossa/jazz harmony, strings, flute, piano, French-pop references, samples, and airy vocals.
- **Signature/arrangement:** Pop song form with collage interludes, quotations, and stylish arrangement changes.
- **FL build:** Chop cleared samples in Slicex, write jazz-pop chords/bass in Piano Roll, layer strings/flute/vocals, and arrange collage sections in Playlist.
- **Mix priorities:** Sample collage clarity, vocal airiness, bass movement, and orchestral detail.
- **Avoid/hybridize:** Avoid random retro samples with no pop song; Akishibu-kei specifically brings Shibuya-kei sensibility into anime/otaku contexts.

### Kwaito
- **Status/neighbours:** South African regional genre; neighbours House, Amapiano, Afro House, Hip-Hop, Bacardi.
- **BPM/feel:** 95–115 BPM; slowed house groove, township chant, and communal bounce.
- **Drums:** House kick slowed down, claps, percussion, looped samples, and spacious hits.
- **Bass:** Rubbery repetitive bassline as spine.
- **Harmony/melody/vocal:** Looped house/soul fragments, synth stabs, chanted call-and-response vocals in local languages.
- **Signature/arrangement:** Loop-based verses/hooks, breakdowns, and chant peaks.
- **FL build:** Slow and chop cleared house-style loops, program bass/percussion, record chants, and arrange loop sections in Playlist.
- **Mix priorities:** Chant presence, bass weight, loop warmth, and space between hits.
- **Avoid/hybridize:** Avoid Amapiano log-drum grammar as default; hybridize with Afro House while keeping kwaito tempo and township vocal logic.

### Singeli
- **Status/neighbours:** Tanzanian regional genre; neighbours Kuduro, Gqom, Shangaan Electro, Footwork, Bongo Flava.
- **BPM/feel:** 180–240+ BPM; hyper-fast, percussive, and MC-led.
- **Drums:** Dense programmed percussion, rapid kicks/snares, hats, and ngoma-influenced patterns.
- **Bass:** Simple synth bass pulses under percussion.
- **Harmony/melody/vocal:** Buzzing synth leads, minimal harmony, rapid Swahili/Zaramo MC vocals and call-and-response.
- **Signature/arrangement:** Loop-based intensity with MC sections, breaks, and relentless dance energy.
- **FL build:** Program dense percussion in Channel Rack/Piano Roll, layer simple synth bass/lead, comp rapid vocals, and arrange loop sections.
- **Mix priorities:** Percussion intelligibility at speed, vocal rhythm, bass pulse, and controlled distortion.
- **Avoid/hybridize:** Avoid generic speedcore; hybridize with Footwork chops while keeping singeli percussion and MC logic.

### Cumbia / Digital Cumbia
- **Status/neighbours:** Latin regional family; neighbours Reggaeton, Moombahton, Guaracha, Latin House, Folk.
- **BPM/feel:** 80–115 BPM; swaying, accordion-led, and communal.
- **Drums:** Guacharaca/güiro pattern, hand drums, maracas, kick in digital branches, and steady two-beat sway.
- **Bass:** Electric/synth bass with simple root/fifth movement.
- **Harmony/melody/vocal:** Accordion or synth lead, guitar, flute, keyboards, and singable vocals.
- **Signature/arrangement:** Verse/chorus, accordion breaks, call-and-response, and dance sections.
- **FL build:** Program güiro/percussion and bass, write accordion/synth melody in Piano Roll, layer vocals, and arrange song/dance sections.
- **Mix priorities:** Accordion hook, güiro sway, bass warmth, and vocal clarity.
- **Avoid/hybridize:** Avoid reggaeton dembow as default; digital cumbia adds electronic drums/synths while keeping cumbia sway and melody.

### Salsa / Bachata / Merengue
- **Status/neighbours:** Latin dance family with distinct rhythm systems; neighbours Latin House, Cumbia, Reggaeton, Jazz, Bolero.
- **BPM/feel:** Salsa roughly 160–210 BPM in double-time counting, bachata 120–140, merengue 130–180; rhythm pattern defines branch.
- **Drums:** Salsa: clave, congas, timbales, bongos. Bachata: bongó martillo and güira. Merengue: tambora and güira in fast two-feel.
- **Bass:** Salsa tumbao bass anticipating harmony; bachata/merengue simpler root movement.
- **Harmony/melody/vocal:** Salsa piano montuno and brass; bachata requinto guitar; merengue accordion/sax and coro vocals.
- **Signature/arrangement:** Intro, verse, coro/pregón or chorus, mambo/instrumental break, final coro.
- **FL build:** Program clave/percussion first in Channel Rack, write montuno/bass/guitar in Piano Roll, layer brass/vocals, and arrange dance sections in Playlist.
- **Mix priorities:** Percussion pattern clarity, bass anticipation, brass/guitar hook, and coro vocals.
- **Avoid/hybridize:** Avoid mixing the three rhythm systems casually; state branch first, then hybridize with Latin House only after the core pattern is correct.

### Jazz Fusion / Acid Jazz
- **Status/neighbours:** Jazz-funk family; neighbours Neo-Soul, Funk, City Pop, Hip-Hop, Downtempo. **Acid Jazz is unrelated to drug culture** and is not Acid House, Acid Techno, or a TB-303 genre; the name refers to the jazz/funk/soul/hip-hop club style, so do not add drug imagery, psychedelic framing, or acid-line production merely because of the word “Acid”.
- **BPM/feel:** 80–140 BPM; groove-led, harmonically rich, and improvisational.
- **Drums:** Live-feeling drums, breakbeats, congas, shaker, and swung hats.
- **Bass:** Electric bass with syncopation, slides, and melodic fills.
- **Harmony/melody/vocal:** Extended chords, Rhodes, guitar, horns, flute, synth leads, and soulful vocals or samples.
- **Signature/arrangement:** Head, solos, groove sections, breakdowns, and reprise.
- **FL build:** Program swung drums/bass, write extended chords in Piano Roll, layer horns/Rhodes/guitar, and arrange solo/groove sections in Playlist.
- **Mix priorities:** Groove pocket, bass/horn clarity, chord warmth, and solo space.
- **Avoid/hybridize:** Avoid jazz chord pads over a stiff loop with no pocket; hybridize with Hip-Hop breaks while keeping fusion harmony and interplay. Do not treat Acid Jazz as drug-related or as part of the Acid Techno avoidance family.

### Touhou Style
- **Status/neighbours:** Japanese doujin game-music style / artist-type family; neighbours Anison, Japanese Techno Pop, Cinematic / Hybrid Score, Chiptune, Electronic Rock, Doujin Music. Reference points include ZUN's Touhou Project compositions, あきやまうに (Akiyama Uni) as a Touhou-arrange/doujin reference, and Toby Fox as a later indie-game composer influenced by Touhou; do not copy their melodies or imply endorsement.
- **BPM/feel:** Start around 140–180 BPM for boss/stage themes, slower for title, dialogue, and atmospheric themes; frantic, melodic, character-led, and loopable.
- **Drums:** Programmed rock/techno drums with driving kick/snare, busy hats, tom fills, crash accents, and occasional breakbeat or electronic percussion. Keep the beat urgent but leave space for dense melody.
- **Bass:** Electric or synth bass with root/fifth drive, octave pulses, walking fragments, and melodic answers; bass should propel harmony rather than dominate like EDM sub.
- **Harmony/melody/vocal:** Strong character melody first: trumpet-like lead (“ZUNpet” colour), piano runs/arpeggios, strings, woodwinds, synth leads, Japanese/modal colour, minor-key tension, chromatic passing tones, pedal tones, staircase arpeggios, and counter-melodies. Vocals are optional in arrange/doujin branches.
- **Signature/arrangement:** Intro motif, A section, B section, climax/chorus-like theme, variation, and seamless loop point for game use. Use repetition with ornamentation, key/tempo-feel shifts, piano spam, brass answers, and dense but readable counterpoint.
- **FL build:** Write lead, piano arpeggios, bass, and drums in Piano Roll/Channel Rack; layer trumpet/synth lead, piano, strings, and woodwinds; use velocity variation and small timing offsets for MIDI-instrument life; arrange loop sections and loop point in Playlist; check loop seam by exporting or looping the exact region.
- **Mix priorities:** Lead melody intelligibility, piano-run clarity, brass bite without harshness, bass drive, drum urgency, and loop continuity. Avoid over-polished cinematic wash that buries the character theme.
- **Avoid/hybridize:** Avoid copying existing Touhou melodies, character themes, or Toby Fox/Akiyama Uni works; create original motifs with similar grammar. For Touhou Arrange, check current Touhou/doujin guidelines and rights context before release or monetization. Hybridize with J-Core, Eurobeat, Electronic Rock, or Anison only while keeping melody-first boss-theme structure.

### Skrill Techno / Skrill House
- **Status/neighbours:** Provisional label / artist-type style for recent Skrillex-influenced speedy bass house and techno-leaning club tracks; neighbours Bass House, Speed Garage, UK Bass, Electro House, Peak-Time Techno, Hardgroove, Brostep. Treat “Skrill” as a style reference, not an established genre name or permission to copy Skrillex.
- **BPM/feel:** Start around 132–145 BPM for speedy bass-house energy, or 128–138 BPM for techno-leaning versions; fast, percussive, restless, and drop-focused.
- **Drums:** Four-on-the-floor or broken club kick, sharp claps, fast hats, shuffled percussion, rumble layer under kick, fills, stops, and micro-edits. Drums and sub-bass drive the track more than long melodic builds.
- **Bass:** Heavy percussive sub, wobble/growl bass stabs, FM bass, distorted mid-bass, and call-and-response bass phrases. Keep sub mono and sidechain or volume-shape it against kick.
- **Harmony/melody/vocal:** Minimal chords, dark stabs, vocal chops, short lead motifs, siren/rave fragments, and sound-design hooks. Melody is usually a riff or texture, not a full pop topline.
- **Signature/arrangement:** Short intro, quick build, bass drop, edit-heavy variation, breakdown with vocal/texture, second drop with new bass rhythm. Use silence, reverses, pitch drops, and sudden genre switches as arrangement events.
- **FL build:** Program kick/rumble/sub first; design bass in Serum/Harmor/Sytrus or resample in Edison; chop bass phrases in Playlist; automate filter, distortion, pitch, and sidechain; layer vocal chops and rave stabs; check mono low end and club translation.
- **Mix priorities:** Kick/sub separation, bass transient punch, controlled distortion, fast-hat clarity, and drop impact without masking vocal chops.
- **Avoid/hybridize:** Avoid copying Skrillex bass patches, vocal chops, drops, or track structures. Avoid calling every fast bass-house track Skrill Techno. Hybridize with Speed Garage shuffle, UK Bass weight, Hardgroove percussion, or Electro House riffs while keeping speedy bass-house drive.

## 12. Vocal Production

A convincing vocal is built in order: performance, capture, selection, timing, tuning, arrangement, tone, space, and intelligibility. Processing cannot fully repair a weak take, but careful editing can make a good performance feel inevitable.

### Recording setup and session preparation

- Record at the project sample rate; 48 kHz / 24-bit is a practical starting point for music that may also go to video.
- Set the interface gain so normal phrases peak roughly between -18 and -10 dBFS and the loudest belt stays below clipping.
- Leave headroom rather than chasing a hot waveform; 24-bit recording does not need peaks near 0 dBFS.
- Use a pop filter or position the microphone slightly off-axis to reduce plosives without dulling consonants.
- Keep a consistent distance, often 15-25 cm as a starting point, and mark the singer's position for later punch-ins.
- Reduce room reflections with soft material behind and beside the singer before reaching for dereverb plugins.
- Monitor with low latency, but disable lookahead limiters and heavy mastering chains while tracking.
- Give the singer a cue mix with enough pitch reference, rhythm, and reverb to perform confidently without masking timing.
- Record a few seconds of room tone and count-in noise for diagnosis, restoration, and clean edits.
- Name takes by section, take number, and intention, for example `Chorus_T03_Brighter`, before the session grows.
- Back up raw takes before comping, tuning, stem separation, or destructive Edison edits.
- Stop and fix hum, clipping, headphone bleed, or computer noise at the source; later repair costs more time and quality.

### Comping and editing

- Comp for emotion first, then pitch, timing, diction, breath control, and noise.
- Choose phrases rather than isolated syllables when possible so breath and phrasing remain musical.
- Cut at breaths, silence, or low-energy consonants; use short crossfades, often 5-20 ms as a starting point.
- Keep alternate endings and ad-libs on muted lanes instead of deleting them during the first comp.
- Remove or lower distracting breaths, but do not erase every breath unless the genre calls for a synthetic surface.
- Repair clicks and mouth noises locally with spectral editing, volume automation, or a clean replacement syllable.
- Check edits in solo for artifacts and in the full mix for musical continuity.
- Consolidate only after the comp is approved, and retain the original take lanes in an archived project version.
- Use clip gain to even phrase levels before compression so the compressor reacts to tone rather than accidents.
- Mark uncertain words and listen at low volume; if the lyric disappears there, arrangement or EQ may be masking it.

### Timing alignment

- Align the perceived attack of consonants and vowels, not merely waveform peaks.
- Move whole phrases before micro-editing individual syllables; over-alignment can remove groove.
- In dense pop, align lead consonants tightly; in soul, folk, and rock, preserve intentional pushes and delays.
- Align doubles to the lead at phrase starts and endings while allowing small internal differences for width.
- Use time-stretching sparingly on sustained vowels; consonants and breaths reveal artifacts first.
- Check rap against kick, snare, and hat subdivisions, especially triplet turns and breath placement.
- For choir and group vocals, align section entrances but keep natural spread inside sustained notes.
- Automate delay throws and reverb tails so rhythmic echoes do not fight the next lyric.
- After timing edits, re-check tuning because stretching can change formants and perceived pitch.
- Print an edited-but-untuned safety version when the vocal will be sent to another engineer.

### Pitch correction and tuning

- Tune the melody the singer intended, not every expressive bend, scoop, fall, or vibrato cycle.
- Set the key and scale correctly; wrong scale choices create confident-sounding wrong notes.
- Use slower correction for ballads and acoustic songs, faster correction for hyperpop, trap, and EDM pop.
- Correct long notes more firmly than short passing notes unless the effect is intentionally robotic.
- Watch formant settings when shifting pitch; preserved formants can sound natural, shifted formants can sound younger or darker.
- Fix octave errors, broken notes, and transition artifacts manually before applying global correction.
- Leave some pitch movement in doubles and harmonies so the stack does not become a single plastic voice.
- Compare tuned and untuned versions at equal loudness; louder almost always feels better at first.
- For synthetic or heavily processed vocals, tune before distortion and time effects so artifacts become part of the design.
- Export a tuned dry stem and a processed stem when future remixes or live playback may be needed.

### Doubles, stacks, harmonies, and ad-libs

- Record real doubles for choruses when width and human energy matter; copied tracks mainly create phase and comb-filter risks.
- Pan doubles moderately, often 20-60% left/right as a starting point, and keep the lead centered.
- Make doubles slightly darker or quieter than the lead so the main lyric remains readable.
- Use harmony thirds, sixths, octaves, and call-and-response parts to support the hook without covering it.
- Arrange harmonies around the lead's rhythm; sustained pads can fill gaps while the lead moves.
- High-pass harmony stacks more aggressively than the lead when low-mid buildup appears.
- Place ad-libs in gaps, pan them away from the lead, and use distinct delay or distortion so they read as commentary.
- For group chants, record several passes with varied distance and energy instead of stacking identical copies.
- Use formant-shifted or pitch-shifted layers as texture, clearly below the natural lead unless the genre demands otherwise.
- Check the stack in mono; width that disappears or turns hollow needs timing, polarity, or arrangement changes.

### De-essing, tone, and dynamics

- De-ess after obvious level problems are fixed and before bright saturation or long reverbs exaggerate sibilance.
- Target the actual sibilant band for the voice; 4-10 kHz is only a search range, not a preset.
- Use narrow dynamic reduction so vowels keep air while `s`, `sh`, and `t` sounds stop stabbing.
- If every consonant sounds harsh, check microphone choice, distance, room reflections, and excessive top-end EQ first.
- High-pass most lead vocals somewhere around 60-120 Hz as a starting point, adjusted for voice and arrangement.
- Reduce boxiness or mud with small cuts before boosting presence; presence boosts also raise breaths and room.
- Compress in stages: gentle leveling for phrases, faster control for peaks, and automation for final word balance.
- A starting point is 2-4 dB of gain reduction on the main compressor, then judge by lyric stability rather than meter movement.
- Parallel compression can add density while preserving transients; blend it under the dry vocal instead of replacing it.
- Saturation should help the vocal cut through on small speakers, not merely make it louder or harsher.

### Vocal effects and space

- Use short slap delay for intimacy, tempo-synced delay for pop width, and long reverb for emotional distance.
- Filter delay and reverb returns so effects support the lyric instead of filling every frequency range.
- Duck reverb and delay under the dry vocal when words blur; let tails bloom in gaps.
- Automate effect sends by section: drier verses, wider choruses, and special throws on hook words.
- Chorus, micro-pitch, and doubling effects widen the voice but can weaken mono compatibility.
- Telephone, megaphone, distortion, and bit-crush effects work best as arrangement events, not permanent masks.
- Reverse reverb, granular tails, and pitched echoes can introduce a phrase, but keep the first dry consonant clear.
- For rap, prioritize dry impact and controlled short ambience unless the track is intentionally psychedelic.
- For worship and ballads, let reverb connect phrases while preserving consonants and congregational singability.
- Print effect stems separately when the mix may be revised for radio, live, instrumental, or clean versions.

### Intelligibility and arrangement space

- The lead vocal usually needs a protected region in level, rhythm, stereo position, and midrange tone.
- Thin competing pads, guitars, and supersaws during lyric phrases instead of endlessly boosting the voice.
- Sidechain or automate accompaniment dips of roughly 1-3 dB as a starting point when masking is subtle.
- Check intelligibility on a phone speaker, laptop, car, and low-volume headphones.
- Listen without looking at the lyrics; familiar words are easy to imagine even when they are not audible.
- Consonants carry meaning, vowels carry emotion; balance both rather than maximizing brightness.
- If the vocal is loud but unclear, look for reverb wash, competing midrange, excessive compression, or poor diction.
- If the vocal is clear but detached, reduce top-end separation, add shared room, or lower the lead into the band.
- Use arrangement silence before important lines; contrast creates clarity without extra processing.
- Final vocal rides should follow phrases and emotional peaks, not every syllable mechanically.

### Synthetic vocals, Vocaloid, UTAU, and AI voice rights

- Treat synthetic singing as both an instrument and a licensed performance identity; read the current terms for the exact product and voicebank.
- Check whether commercial release, streaming, video monetization, live performance, merchandise, character art, and name or likeness use are permitted.
- Do not assume that owning software, a voicebank, a sample pack, or a generated file grants every downstream right.
- Keep license receipts, version numbers, terms snapshots, and correspondence with the project archive.
- For Vocaloid and UTAU, tune phoneme timing, breaths, vibrato, pitch bends, and consonant strength as performance parameters, not decoration.
- Use human-like imperfections selectively: small timing offsets, dynamic swells, and phrase-final falls usually help more than random detune.
- For AI voice conversion or cloning, use only voices you own or have explicit documented permission to use for the intended purpose.
- Do not imitate an identifiable living singer, actor, or private person in a way that implies endorsement or creates a deceptive performance.
- Disclose synthetic or AI-assisted vocals where platform, label, contest, client, or law requires disclosure.
- Separate composition, lyrics, voicebank, character, artwork, and master rights in credits and contracts; one permission does not cover all layers.
- When terms are ambiguous, ask the rights holder in writing before release rather than relying on forum summaries.
- Archive the dry synthetic vocal, MIDI or project file, pronunciation notes, and license record so the part can be rebuilt legally later.

## 13. Sound Design Recipes

Build each sound from a clear role: sub weight, rhythmic body, harmonic identity, noise edge, or spatial halo. Save useful results as presets, Patcher patches, DirectWave instruments, or rendered one-shots with key and tempo information.

### Supersaw stack

- Start with two to seven saw oscillators or unison voices; more voices do not automatically mean more power.
- Detune symmetrically in small steps, roughly 5-25 cents total spread as a starting point, and listen for chorus-like movement.
- Keep one centered, less-detuned layer for pitch definition when the stack will carry chords.
- High-pass the stack above the bass role, often around 120-250 Hz as a starting point, to protect kick and sub.
- Use a low-pass envelope or automation so verses feel narrower and drops open up.
- Add gentle saturation for harmonic density, then control harshness with dynamic EQ if needed.
- Layer a pluck, piano, or vocal chop for attack if the supersaw feels soft.
- For future bass, automate volume and filter together so chords pulse as one instrument.
- For trance-adjacent or hands-up references, keep the riff simple enough to survive heavy detune.
- Check mono: excessive detune can hollow the center and weaken the hook.

### Reese bass

- Start with two detuned saw or square oscillators playing the same low note.
- Detune until slow beating appears; the movement should feel alive without losing pitch.
- Low-pass the result and automate cutoff with note length, velocity, or LFO.
- Add a clean sine or triangle sub underneath, phase-aligned and separately controllable.
- Use distortion on the upper layer only when the sub must remain clean for club playback.
- Try chorus, phaser, or frequency shifting in small amounts for neuro and drum-and-bass movement.
- Keep long Reese notes rhythmically simple so filter motion becomes the performance.
- High-pass the Reese body above the sub layer to prevent uncontrolled low-frequency overlap.
- Resample several filter passes and comp the best movements into a new instrument.
- Check pitch on small speakers through harmonics; the fundamental alone will not translate everywhere.

### 808 bass

- Choose whether the 808 is a kick extension, a bassline, or both; the envelope changes with the role.
- Start with a sine or lightly saturated triangle and a fast pitch drop for the attack.
- Set decay by tempo and note spacing so tails support the groove without swallowing the next kick.
- Tune the fundamental to the track and check every bass note, not only the root.
- Add upper harmonics with saturation or a parallel distorted layer for phone and laptop translation.
- Use mono playback for the fundamental and keep stereo effects on harmonics or reverb tails.
- Cut notes cleanly, use choke groups, or automate volume when slides and overlaps create mud.
- For slides, enable portamento or legato behavior and test whether pitch movement steals low-end power.
- Sidechain or volume-shape the 808 around the kick when both need maximum impact.
- Render long, medium, and short versions for arrangement flexibility.

### Donk bass

- Start with a short square, saw, or FM tone with a fast pitch or filter envelope.
- Emphasize a hollow, metallic body rather than a long sub tail.
- Use band-pass or resonant low-pass filtering to focus the characteristic knock.
- Keep notes short and rhythmically repetitive; donk identity comes from bounce as much as timbre.
- Layer a clean sub or kick body underneath when the donk is too thin for large systems.
- Add slight distortion for aggression, but preserve the pitch center.
- Alternate octaves or fifth jumps sparingly to create call-and-response energy.
- Use delay throws on selected hits instead of washing the whole pattern.
- Check that the donk does not mask the snare or vocal consonants in the upper midrange.
- Save several envelope lengths because tempo changes the perceived bounce.

### Log drum

- Start with a sine or triangle body, a short pitch envelope, and a woody transient layer.
- Shape the attack like a struck membrane: fast onset, rounded decay, and clear pitch.
- Add a filtered noise or click layer at low level for finger and wood articulation.
- Use velocity to change brightness and decay, not only volume.
- Program melodic basslines with space between notes so each hit can bloom.
- Layer a separate sub only when the log drum must carry club weight; otherwise keep it nimble.
- Use gentle saturation to reveal harmonics on small speakers.
- Alternate two or three articulations to avoid machine-gun repetition.
- Delay and reverb should suggest a room or open air without blurring the rhythm.
- Compare against kick and shaker patterns; log drum often works best when it answers rather than duplicates them.

### Acid bassline

- Start with one saw or square oscillator, monophonic legato, glide, accent, and a resonant low-pass filter.
- Program short notes, rests, octave jumps, and accents before adding effects.
- Automate cutoff and resonance as performance gestures; static acid lines lose urgency.
- Use distortion after the filter for grit, then tame fizz with a second low-pass stage.
- Keep the sub role separate when the acid line becomes thin at high resonance.
- Try delay at a dotted rhythm for depth, filtered so repeats do not compete with the next accent.
- Vary glide time by phrase: short for aggression, longer for psychedelic movement.
- Record several automation passes and comp the most musical sections.
- Check harshness at loud volume; resonance peaks can become painful before they sound exciting.
- Leave space around the line so filter movement remains the lead event.

### Neuro bass

- Start from a Reese, FM growl, wavetable bass, or resampled distorted layer.
- Split the sound into sub, body, and top layers so each can move independently.
- Automate filters, wavetable position, formants, and distortion amount in rhythmic phrases.
- Use frequency splitting to keep the sub stable while mids twist and highs bite.
- Resample long notes, chop the best gestures, and rearrange them as call-and-response phrases.
- Add metallic layers with ring modulation, comb filtering, or short resonant delays.
- Keep one clean harmonic anchor so listeners can follow pitch during extreme movement.
- Use silence and short gaps; constant growling reduces impact.
- Layer transient clicks or drum-like attacks at phrase starts for definition.
- Check translation at low volume and in mono before adding more distortion.

### Kawaii pluck

- Start with a bright triangle, square, FM bell, or short supersaw envelope.
- Use a fast attack and a decay that leaves space for the next melody note.
- Add a tiny pitch chirp, formant layer, or sine octave for toy-like character.
- Keep the melody simple, high, and rhythmically bouncy; ornament should not hide the hook.
- Layer music-box, chip, or soft piano tones at lower level for sweetness.
- Use short stereo delay and bright reverb, filtered to avoid harshness.
- Automate filter cutoff by section so verses sparkle less than choruses.
- Pair with round sub and soft drums when the track needs cuteness without aggression.
- Watch the 3-8 kHz region; cute can become painful quickly on headphones.
- Render one-shots across several octaves because pitch shifting changes the character.

### Phonk cowbell

- Start with a metallic square, FM, or sampled cowbell tone with a clear pitch.
- Tune the bell to the scale and test it against the 808 root notes.
- Use short, repeating rhythmic figures; the pattern is as important as the timbre.
- Add saturation, bit reduction, or cassette-style wow for underground texture.
- Filter the top end when the bell fights vocal samples or hats.
- Layer a lower sine or muted bell octave for body on small speakers.
- Use delay throws and pitch drops at phrase endings rather than constant effects.
- Leave gaps for Memphis vocal chops, kick hits, and 808 slides.
- Check mono and phone playback; a bell that only works in stereo will lose the hook.
- Save tuned variants by key to avoid destructive pitch shifting later.

### Orchestral mockup

- Write for sections and playable ranges first; sample libraries cannot fix impossible voicing.
- Use separate tracks or articulations for legato, staccato, pizzicato, tremolo, and effects.
- Program dynamics with modulation, expression, and velocity together rather than volume alone.
- Stagger entrances and releases slightly inside sections for human ensemble feel.
- Keep basses, cellos, bassoons, and low brass coordinated so the low end has one clear intention.
- Use one shared hall reverb for cohesion and smaller room sends for section depth.
- Layer solo instruments over section patches when a melody needs identity.
- Automate vibrato, bow pressure, or breath where the library supports it.
- Check voice leading in piano reduction before adding percussion and hybrid layers.
- Print section stems and a full mix so film, game, or remix revisions remain possible.

### Programmed rock

- Start with a believable drum performance: velocity layers, ghost notes, fills, crashes, and section dynamics.
- Program kick and bass guitar as one rhythmic unit before adding rhythm guitars.
- Use two rhythm guitar takes or carefully varied performances panned left and right; identical copies sound narrow and phasey.
- Vary pick attack, palm-mute length, chord voicing, and timing slightly between sides.
- Keep lead guitar, vocal, and snare competing for the center only when the arrangement intends that tension.
- Use amp simulation with less gain than expected; stacked tracks multiply distortion and fizz.
- Automate amp drive, delay, and reverb by section rather than leaving one static tone.
- Add room microphones or short ambience to drums and guitars for shared physical space.
- Humanize timing in small amounts, often a few milliseconds, while keeping downbeats authoritative.
- Check the chorus against a real rock reference for snare size, guitar width, and vocal placement.

## 14. Mixing System

Mixing is controlled contrast: loud against quiet, bright against dark, dry against wet, centered against wide, and dense against empty. Build the hierarchy before polishing details.

### Gain staging and session order

- Set channel levels so plugins receive sensible input and no stage clips unintentionally.
- Use clip gain, channel volume, and trim tools before compressors when a source is simply too loud or quiet.
- Keep the master free of corrective processing until the mix balance is mostly solved.
- Name, color, and route tracks by role: drums, bass, harmony, lead, vocal, effects, and transitions.
- Freeze or render CPU-heavy instruments when latency or dropouts interrupt decisions.
- Save versioned projects before major routing, tuning, or arrangement changes.
- Use mono, low volume, and reference checks throughout, not only at the end.
- Leave roughly 3-6 dB of peak headroom on a premaster as a practical starting point unless the mastering engineer requests otherwise.
- Do not chase a loudness number while mixing; density and balance create loudness potential.
- Document unusual routing, sidechains, and external plugin dependencies inside the project notes.

### Balance and hierarchy

- Decide the three most important elements in each section and make everything else support them.
- Start with kick, bass, lead or vocal, and snare relationships before adding decorative layers.
- Use faders before EQ; many masking problems are level problems.
- Automate section levels so choruses lift through arrangement and balance, not only master compression.
- Compare verse, chorus, drop, and breakdown at matched loudness to judge real energy changes.
- Remove or mute layers that do not improve groove, harmony, emotion, or transition.
- Let silence and low-density moments make the next impact larger.
- Check balance at low volume; important parts should remain identifiable without physical bass.
- Use reference tracks for hierarchy, not for copying every frequency decision.
- Print a rough mix early and listen away from the studio before over-polishing.

### EQ strategy

- Cut problems before boosting character, and use broad moves for tone and narrow moves for resonances.
- High-pass non-bass elements only as far as needed; excessive filtering thins the record.
- Search for mud in the low mids, boxiness in the mids, harshness in the upper mids, and air at the top, but verify by ear.
- EQ in context; a soloed guitar, vocal, or synth rarely needs the same curve it needs in the mix.
- Use dynamic EQ when a resonance appears only on certain notes or syllables.
- Match stereo EQ carefully; unmatched left/right boosts can shift the image.
- Prefer arrangement changes when two parts occupy the same rhythm, register, and frequency range.
- Check boosts with level-matched bypass so louder does not masquerade as better.
- Use linear-phase EQ only when its latency and pre-ringing trade-offs are acceptable.
- Automate EQ for sections, transitions, and vocal phrases instead of forcing one static curve.

### Compression and dynamics

- Choose compression for envelope shaping, leveling, glue, aggression, or peak control; do not apply it by habit.
- Set attack to preserve or soften transients intentionally, and release to follow the groove.
- Use ratio and threshold together; gain reduction amount and timing matter more than preset names.
- Compress buses lightly when cohesion is needed, but avoid making every section the same density.
- Parallel compression preserves attack while adding body, especially on drums and vocals.
- Multiband compression can control low-end pumping or harsh bands, but it can also flatten musical movement.
- Expanders and gates should remove noise without chopping breaths, reverb tails, or quiet musical details.
- Clipper and limiter stages belong mainly to peak management and mastering, not basic balance.
- Automate levels before and after compression for phrases that need emotional emphasis.
- Listen for pumping, distortion, and loss of groove at several playback levels.

### Saturation, distortion, and harmonic density

- Saturation adds harmonics that help sounds translate to small speakers and feel denser.
- Drive low frequencies carefully; harmonic excitement can become uncontrolled mud.
- Use parallel distortion when the dry transient and pitch must remain clear.
- Filter before distortion to choose which frequencies generate harmonics, and filter after to control fizz.
- Tape, tube, transistor, bit-crush, and waveshaping colors solve different problems; compare them at equal loudness.
- Saturate buses for cohesion only after individual sources are balanced.
- Watch aliasing and harsh upper harmonics when driving bright synths, hats, and vocals.
- Use distortion as an arrangement layer with automation, not always as a permanent insert.
- Check that added harmonics do not mask lyrics or lead melody.
- Render extreme sound-design chains when CPU, recall, or phase behavior becomes fragile.

### Stereo width and mono compatibility

- Keep kick, sub, bass fundamental, lead vocal, and main snare body largely centered unless the genre says otherwise.
- Create width from arrangement, panning, timing, timbre, and effects rather than only stereo wideners.
- Check mono after every major width decision; hooks and bass should not collapse.
- Use mid/side EQ to clean side low end and focus center information.
- Delay-based widening can create comb filtering; test on phone and mono systems.
- Pan supporting parts to leave a stable center for the main lyric or riff.
- Automate width by section: narrower verses, wider choruses, focused drops, spacious breakdowns.
- Reverb and chorus returns can be wide while dry sources remain anchored.
- Do not widen the master to fix a narrow arrangement; repair the arrangement first.
- Compare width against references in the same genre and playback context.

### Depth, reverb, and delay

- Depth comes from level, brightness, transient clarity, pre-delay, decay, and early reflections together.
- Dry, bright, loud sounds feel close; quieter, darker, wetter sounds feel farther away.
- Use a small number of shared spaces for cohesion and special effects for featured moments.
- Filter reverb returns to prevent low-end wash and harsh top-end clouds.
- Set pre-delay so consonants and drum attacks remain clear before the tail blooms.
- Tempo-sync delays when echoes are rhythmic; use free timing when they are atmospheric.
- Duck or automate effects under important phrases and let them answer in gaps.
- Use short rooms for realism, plates for vocal sheen, halls for scale, and springs or chambers for character.
- Check reverb in mono and at low volume; excessive tails often hide there first.
- Print dry and wet stems separately when future versions may need different space.

### Sidechain types and uses

- Volume sidechain ducks one sound when another plays, commonly bass under kick or pads under vocal.
- Filter sidechain opens or closes brightness in response to a trigger without obvious pumping.
- Compression sidechain controls gain reduction from an external signal for glue or groove.
- Gate or expander sidechain lets a layer speak only when a trigger is present.
- Delay and reverb ducking keeps effects behind dry phrases and releases tails in gaps.
- Multiband sidechain ducks only the conflicting band, preserving the rest of the sound.
- Use lookahead or manual volume automation when transients still collide before the compressor reacts.
- Shape release to the tempo and genre; pumping can be a feature in house and a flaw in rock or orchestral music.
- Check sidechain artifacts in breakdowns where the trigger disappears.
- Label trigger routing clearly so future revisions do not break the mix silently.

### Buses, sends, and routing

- Route by musical role so section balance, processing, stems, and revisions stay manageable.
- Use sends for shared reverb, delay, parallel compression, and effects that multiple sources share.
- Use inserts for source-specific correction and character.
- Keep effect returns on their own mixer tracks with EQ, ducking, automation, and mute control.
- Avoid circular routing and undocumented feedback paths unless the effect is intentional and controlled.
- Use pre-fader sends when effect level must stay constant during fader rides, post-fader sends when it should follow.
- Create drum, bass, music, vocal, effects, and transition buses for stem export and mix revisions.
- Check polarity and latency compensation when parallel paths recombine.
- Freeze complex Patcher or plugin chains into audio when recall becomes risky.
- Save a routing map or project note for collaborations and mastering handoff.

### Low-end management

- Decide which element owns the sub, which owns punch, and which owns harmonic bass information.
- Keep sub frequencies mono and phase-coherent for club and streaming translation.
- High-pass competing layers, but listen for loss of warmth and body.
- Use note length, rests, and arrangement spacing before extreme EQ or sidechain.
- Check kick and bass phase at the fundamental; small timing shifts can create or destroy weight.
- Control long 808, Reese, and synth tails so they do not overlap the next harmonic change.
- Use saturation harmonics to imply bass on small speakers without raising sub level.
- Compare low end on headphones, monitors, car, phone, and a club-like system when available.
- Watch master compression: excessive sub can make the whole mix pump.
- Reference several tracks because one reference may have unusual low-end tuning or mastering.

### Translation and reference matching

- Use references with similar genre, tempo, vocal role, and release context.
- Level-match references before judging brightness, bass, width, or loudness.
- Compare specific attributes one at a time: kick weight, vocal level, snare body, top-end, width, and density.
- Check the mix quietly, loudly, in mono, on earbuds, on a phone, and in a car or room with reflections.
- Take breaks to reset hearing and avoid chasing fatigue-driven brightness or bass boosts.
- Use spectrum and loudness meters as diagnostics, not as visual targets to copy blindly.
- Make a translation checklist from recurring problems in your own mixes.
- Export test versions with clear names and listen outside the DAW.
- Fix arrangement and balance before adding master processing for translation.
- Accept that a club mix, phone-first pop mix, and film mix may need different priorities.

### Automation and mix movement

- Automate faders, sends, filters, distortion, width, and effect returns to create section contrast.
- Ride vocals by phrase and emotional peak rather than flattening them with compression alone.
- Open filters and reverbs into choruses, then narrow or dry the sound for verses and breakdowns.
- Use automation to remove masking only during conflicting phrases.
- Draw or record movements that follow musical gestures, then edit them for precision.
- Check automation breakpoints after copying patterns or moving sections.
- Use internal controllers for repeating movement and playlist automation for large arrangement changes.
- Automate master effects sparingly; section buses usually give cleaner control.
- Print automation-heavy parts when plugin latency or controller routing becomes unreliable.
- Listen through the whole song without touching anything before final export.

### Genre-specific mix checks

- House and techno: kick-bass phase, groove, hat brightness, and long-section fatigue.
- Bigroom and festival EDM: drop impact, lead harshness, sub control, and breakdown-to-drop contrast.
- Drum and bass and jungle: break clarity, sub movement, snare weight, and mono bass.
- Dubstep and bass music: mid-bass translation, silence before impacts, and controlled distortion.
- Trap and drill: 808 tuning, kick overlap, hat detail, vocal dryness, and slide artifacts.
- Hyperpop and digicore: intentional clipping versus accidental harshness, vocal intelligibility, and transient fatigue.
- Rock: snare body, guitar width, bass-guitar unity, vocal placement, and chorus lift.
- Orchestral: section balance, hall cohesion, dynamic range, and low-string clarity.
- J-pop and K-pop: vocal hierarchy, section contrast, bright top end, and rapid arrangement changes.
- Ambient and downtempo: noise floor, stereo movement, low-frequency drift, and listening fatigue.

## 15. Mastering and Delivery

Mastering prepares a finished mix for a context. It can improve translation, sequencing, loudness, and format compliance, but it cannot fully repair balance, arrangement, clipping, or phase problems.

### Premaster preparation

- Export the premaster without a loudness limiter unless the mastering engineer asks for a reference-limited version.
- Use WAV or AIFF at the project sample rate and 24-bit or 32-bit float as a practical handoff starting point.
- Leave peak headroom, commonly around 3-6 dB, and avoid clipped samples on the mix bus.
- Remove accidental silence, clicks, truncated reverb tails, and count-ins from the start and end.
- Check fades, intro impact, final tail, and whether the first transient is intact.
- Provide the approved mix, instrumental, clean version, TV track, stems, lyrics, credits, and reference notes when relevant.
- Tell the mastering engineer the release contexts: streaming, club, CD, video, game, vinyl, or broadcast.
- Do not send an MP3 as the only master source when a lossless mix exists.
- Archive the exact premaster file used for the approved master.
- Compare the premaster against references before mastering so obvious mix problems are fixed in the mix.

### Loudness and true peak as targets, not laws

- Integrated loudness describes average energy; it does not measure excitement, bass weight, or quality by itself.
- Streaming services may normalize playback, but normalization behavior and targets vary by platform and settings.
- As starting points only, many pop and EDM masters land roughly between -14 and -8 LUFS integrated, while club-focused masters may be louder.
- Quieter, dynamic masters can sound larger after normalization than crushed masters with no transient contrast.
- True-peak ceilings around -1.0 dBTP are a common streaming starting point; -0.3 to -0.1 dBTP may be used for some club or CD contexts.
- Lossy encoding can create peaks above the WAV ceiling, so leave margin when files will be converted.
- Short-term loudness and crest factor help judge drop impact and chorus density.
- Do not sacrifice kick punch, vocal clarity, or low-end control to hit an arbitrary integrated number.
- Level-match before and after mastering to hear whether processing improved the record or only made it louder.
- Document final loudness, true peak, sample rate, bit depth, and version for each deliverable.

### Streaming, club, CD, video, and game delivery

- Streaming: prioritize translation, clean starts, metadata, loudness consistency, and lossy-encoding safety.
- Club: prioritize mono-compatible sub, kick impact, DJ-friendly intros and outros, and controlled harshness at high volume.
- CD: check sequencing, gaps, fades, Red Book constraints through the replicator, and consistent album loudness.
- Video: deliver mixes that leave room for dialogue, effects, captions, and loudness specifications from the production.
- Game: provide loops, stems, layers, one-shots, and adaptive versions with clean loop points and consistent levels.
- Vinyl requires separate decisions about bass, stereo, sibilance, sequencing, and side length; consult the cutting engineer.
- Radio and clean edits need lyric replacements, intro timing, and vocal clarity checks.
- Live playback needs click, count-in, backing stems, and fail-safe versions separated from the release master.
- Social video may need a louder, brighter, shorter edit, but keep the canonical master unchanged.
- Name every deliverable by title, version, format, sample rate, bit depth, and date.

### Sequencing, spacing, and album flow

- Sequence for emotional arc, tempo contrast, key relationships, vocal fatigue, and lyrical narrative.
- Check transitions at full volume and in shuffle-like isolation; both contexts matter.
- Set gaps and fades intentionally rather than accepting export defaults.
- Match perceived loudness across tracks while preserving intentional quiet songs and interludes.
- Watch bright or bass-heavy tracks placed back-to-back; fatigue accumulates across an album.
- Use crossfades only when the musical connection benefits from overlap.
- Check the first five seconds and final five seconds of every track.
- Provide ISRCs, titles, featured artists, composers, and explicit or clean flags in the delivery sheet.
- Listen to the full sequence without skipping before final approval.
- Archive sequence notes so later deluxe, vinyl, or regional versions can be rebuilt.

### Metadata, credits, and rights information

- Confirm artist name, featured artists, song title, version title, composers, lyricists, producers, and publishers.
- Assign ISRCs through the proper registrant or distributor process and never reuse a code for a different recording.
- Record sample, interpolation, voicebank, AI voice, artwork, and featured-performance permissions with the release files.
- Embed metadata where the format supports it, but also provide a separate delivery document.
- Check spelling, capitalization, diacritics, Japanese titles, romanization, and featuring credits before submission.
- Mark explicit, clean, instrumental, karaoke, and alternate versions clearly.
- Include lyrics, translations, and pronunciation notes when platforms or collaborators need them.
- Store contracts, split sheets, licenses, and payment information outside the DAW project but linked by project name.
- Verify distributor previews after upload; metadata errors are easier to fix before release day.
- Keep a release log with dates, versions, approvals, and who received each file.

### Stems and alternate versions

- Export stems from the same start point and length so they align without manual nudging.
- Decide whether stems include mix-bus processing, effects returns, sidechain pumping, and mastering.
- Common stem groups are drums, bass, music, lead, backing vocals, effects, transitions, and full mix.
- Check that stems sum close to the approved mix when that is the intended use.
- Provide dry and wet vocal stems when remixes, live shows, or future edits are likely.
- Render MIDI, presets, and plugin settings notes alongside audio stems.
- Label sample rate, bit depth, tempo, key, and version in stem folders.
- Avoid clipping individual stems even if the full mix was intentionally limited.
- Include instrumental, clean, acapella, TV track, loop, and short edit versions when the release plan needs them.
- Test stems by importing them into a blank project before delivery.

### Export formats and settings

- Use WAV or AIFF for masters, stems, and archives; use FLAC for lossless distribution when accepted.
- Use MP3 or AAC only for previews, reference copies, or platforms that specifically request lossy files.
- Export at the project sample rate unless a delivery specification requires conversion.
- Use high-quality sample-rate conversion and dithering when reducing bit depth for a final fixed-point file.
- Do not dither repeatedly through multiple export stages.
- Check tail length so reverb, delay, and release envelopes are not cut off.
- Disable normalization unless the deliverable explicitly requires it.
- Verify exported files by reopening them, checking duration, waveform, metadata, and audible start and end.
- Create checksums or file-size records for important deliveries when collaborators need verification.
- Keep export presets for premaster, streaming master, club master, stems, preview, and archive.

### Archive and project recovery

- Save the DAW project, zipped project package, rendered stems, premaster, master, MIDI, lyrics, credits, and licenses together.
- Use dated version names and avoid overwriting the only approved mix.
- Store at least two copies in different locations for important work.
- Render plugin-dependent instruments and effects to audio before plugins disappear or licenses change.
- Document external samples, presets, voicebanks, and plugin versions.
- Keep a plain-text README with tempo, key, sample rate, routing notes, sidechains, and delivery history.
- Test that archived projects open and that samples are not missing.
- Archive alternate mixes and rejected masters separately from approved deliverables.
- Protect private recordings, stems, and unreleased masters with access control and encrypted backup where appropriate.
- Review archives before changing computers, DAW versions, or plugin subscriptions.

## 16. Power Moves and Tricks With Trade-Offs

A trick is useful only when its cost is understood. Every power move below includes the benefit and the failure mode to check.

### Patcher as an instrument and mix laboratory

- Build layered synths, drum machines, vocal chains, and multiband processors inside one reusable patch.
- Map only the controls that matter for performance; too many knobs make the patch unusable.
- Save presets with version numbers and notes about required plugins.
- Use Patcher to create frequency splits, parallel distortion, mid/side processing, and feedback delays.
- Trade-off: complex patches can hide latency, phase problems, and plugin dependencies.
- Render the output when the patch becomes central to the record and recall risk rises.
- Test patches at several tempos and keys before treating them as templates.
- Keep a dry bypass path for honest level-matched comparison.

### Formula, Peak, and Envelope controllers

- Formula Controller can create periodic, random, conditional, and tempo-aware modulation.
- Peak Controller can turn kick, vocal, or drum energy into sidechain, filter, or effect movement.
- Envelope Controller can shape repeating rhythmic gates, filter patterns, and stereo movement.
- Use internal controllers for movement that should follow the pattern rather than the playlist.
- Trade-off: hidden modulation can confuse collaborators and future revisions.
- Label controller sources and destinations clearly.
- Check modulation at section boundaries where triggers start or stop.
- Print the result when the movement becomes a signature sound.

### Gross Beat and time manipulation

- Use Gross Beat for rhythmic gating, stutters, pitch drops, tape stops, reversals, and transition effects.
- Apply time effects to buses or selected layers rather than the whole mix when groove must survive.
- Automate mix level so the effect enters as an event and exits cleanly.
- Trade-off: heavy time manipulation can smear transients, vocals, and low-end phase.
- Check mono and low-volume playback after complex stutters.
- Render variations and comp the best gestures.
- Use half-time or double-time sections as arrangement contrast, not as a substitute for writing.
- Keep an unaffected stem for clean edits and live versions.

### Edison spectral editing and convolution

- Use Edison for precise trimming, denoising, click removal, spectral cleanup, and sample preparation.
- Spectral edits can remove hum, whistles, breaths, and isolated noises with less damage than broad EQ.
- Convolution can place sounds in real spaces or turn drums, voices, and textures into reverbs.
- Create impulse responses from rooms, objects, synths, and reversed sounds for unique spaces.
- Trade-off: spectral repair can create watery artifacts and remove musical harmonics.
- Work on copies and compare at equal loudness.
- Check repaired vocals in the full mix, not only in solo.
- Save cleaned one-shots with key, tempo, and source information.

### Resampling and audio commitment

- Resample synths, basses, vocals, and effects to capture happy accidents and free CPU.
- Pitch, stretch, reverse, chop, and rearrange rendered audio in ways MIDI cannot easily reproduce.
- Create multiple passes with different filter, distortion, and modulation settings.
- Trade-off: committed audio is harder to retune, retempo, or revise harmonically.
- Keep the original MIDI and dry render beside the resampled version.
- Name renders by key, tempo, length, and processing character.
- Use resampling to build personal sample libraries from your own productions.
- Check phase and transient alignment after layering resampled copies.

### Parallel chains and frequency splitting

- Parallel compression adds density while preserving dry attack.
- Parallel distortion adds harmonics while keeping pitch and transient clarity.
- Frequency splitting lets sub, body, and top layers receive different saturation, width, and movement.
- Use linear-phase or carefully aligned crossovers when phase coherence matters.
- Trade-off: split bands can recombine with bumps, dips, or hollow regions.
- Check the summed result against the original at equal loudness.
- Keep sub bands mono and stable while upper bands move.
- Print complex splits when routing becomes fragile.

### MIDI performance and humanization

- Humanize velocity, timing, note length, and articulation with musical intention rather than random noise.
- Keep downbeats and hook attacks tighter than ghost notes and ornaments.
- Use strumming, chord spread, and voice leading for piano, guitar, strings, and plucks.
- Program breaths, slides, bends, vibrato, and release noises for expressive instruments.
- Trade-off: excessive randomization sounds sloppy, especially in electronic genres built on precision.
- Humanize by section and instrument role, not with one global amount.
- Compare against a quantized version to hear whether groove improved.
- Save humanized MIDI separately from the clean composition.

### Pattern, playlist, and arrangement tricks

- Use pattern variations, muted notes, ghost patterns, and clip automation to create evolution without new parts.
- Copy sections, then remove or replace one element at a time to build contrast.
- Use silence, stop-time, risers, impacts, reverse cymbals, and pre-drop gaps as arrangement instruments.
- Create call-and-response between drums, bass, vocal chops, and lead sounds.
- Trade-off: copy-paste arrangement can become predictable if every section has identical energy.
- Check transitions in isolation and in full-song context.
- Use markers, section names, and color coding to navigate long projects.
- Print arrangement stems when collaborators need to rearrange quickly.

### Automation formulas and generative movement

- Use LFOs, envelopes, random controllers, and formula modulation for evolving pads, filters, and effects.
- Quantize generative movement to tempo divisions when rhythm matters.
- Limit modulation depth so the part remains recognizable across the song.
- Trade-off: generative systems can produce one perfect pass and many unusable ones.
- Record or render long passes and comp the best moments.
- Seed or document settings when a result must be recreated.
- Use automation to create call-and-response between brightness, width, and distortion.
- Check CPU and latency when many controllers run at once.

### Stem separation as a creative tool

- Use stem separation for remixes, sampling, practice, restoration, and extracting ideas from references you have rights to use.
- Separated stems often contain bleed, phase artifacts, and missing transients; treat them as raw material.
- Layer separated vocals or drums with new production to hide artifacts.
- Use separation to study arrangement balance, then rebuild parts with original sounds.
- Trade-off: legal permission to listen does not equal permission to sample or release separated audio.
- Check rights for the recording, composition, performance, and voice identity before commercial use.
- Clean separated stems with EQ, gating, spectral editing, and transient repair.
- Archive source information and license notes with any project using separated material.

### Render, freeze, and commit decisions

- Render CPU-heavy instruments to keep mixing responsive and latency predictable.
- Commit sound-design chains when the exact plugin state may not survive future updates.
- Keep MIDI, presets, and dry audio so commitment does not destroy revision options.
- Trade-off: early commitment can lock in tuning, tempo, and arrangement mistakes.
- Render at high quality and check tails, fades, and start alignment.
- Use frozen tracks for mixing, but unfreeze carefully when harmony changes.
- Print effect returns separately when space may need revision.
- Name renders clearly enough that another engineer can rebuild the session.

### Reference, A/B, and decision hygiene

- Level-match every important comparison.
- Use references for specific questions rather than general insecurity.
- Take breaks before final EQ, loudness, and brightness decisions.
- Print dated rough mixes and listen outside the studio.
- Trade-off: endless A/B testing can replace musical judgment with meter anxiety.
- Set a decision deadline for arrangement, mix, and master stages.
- Ask whether a change improves emotion, clarity, groove, or translation; if none, undo it.
- Keep notes on recurring mistakes and turn them into personal checklists.

## 17. Troubleshooting Trees

Diagnose from source to destination. Change one variable, test, and write down what fixed the problem so the same fault does not consume the next session.

### No sound

- Check whether the transport is playing and the correct pattern or playlist section is selected.
- Confirm the channel is not muted, soloed elsewhere, routed to a silent mixer track, or assigned to the wrong output.
- Inspect instrument volume, mixer fader, master fader, interface output, monitor controller, and headphone path.
- Test with a known-good sample or generator on a new channel.
- Bypass plugins in order from last to first to find a silent, crashed, or misrouted effect.
- Check automation that may be pulling volume, filter cutoff, or send level to zero.
- Verify sample files are present and not offline, corrupted, or assigned to missing content.
- If only one project is silent, compare audio settings, routing, and master chain against a working project.

### Routing and sidechain problems

- Trace the signal path from channel to mixer track, bus, send, return, and master.
- Check whether a sidechain input is enabled, muted, inverted, or receiving the wrong trigger.
- Confirm pre-fader and post-fader send behavior matches the intended effect balance.
- Look for circular routing, feedback, or duplicated parallel paths.
- Test routing with a click or sine burst at low level when the path is unclear.
- Label buses and returns before adding more processing.
- Check plugin latency compensation when parallel paths sound hollow or comb-filtered.
- Save a routing screenshot or note after solving complex sessions.

### Latency and timing offset

- Identify whether latency comes from interface buffer, plugins, lookahead processing, external hardware, or recording offset.
- Lower the buffer for tracking and raise it for mixing when CPU demands it.
- Disable linear-phase EQ, lookahead limiters, and heavy mastering chains while recording.
- Check plugin delay compensation and any manual track delay settings.
- Record a click test to measure round-trip offset when overdubs consistently land late or early.
- Freeze or render instruments that require large buffers.
- Use direct monitoring when performer timing matters more than hearing full effects.
- After changing buffer size, re-check vocal and guitar alignment.

### CPU overload and dropouts

- Find whether one plugin, one instrument, or total track count causes the overload.
- Freeze, render, or bounce CPU-heavy parts, especially oversampled distortion and convolution.
- Raise the audio buffer during mixing and reduce oversampling while arranging.
- Remove unused plugins, muted instruments, and oversized reverb instances.
- Use sends for shared effects instead of inserting the same reverb on every track.
- Check sample libraries streaming from slow or nearly full drives.
- Close background applications and disable power-saving modes that throttle performance.
- Print stems before final mixing if the session remains unstable.

### Missing, trial, or unauthorized plugins

- Identify the exact plugin name, format, version, vendor, and license state before replacing it.
- Check whether the plugin moved, changed from VST2 to VST3, or lost authorization after an update.
- Render or freeze affected tracks before uninstalling or updating anything.
- Replace missing processors by function: EQ, compression, saturation, reverb, delay, or instrument role.
- Trade-off: substitute plugins rarely recall identical settings, so compare by ear and level.
- Keep a plugin inventory for important projects.
- Archive rendered audio for any sound that depends on trial, subscription, or discontinued software.
- Do not let a missing decorative plugin block delivery when a clean replacement works.

### Phase, polarity, and comb filtering

- Check mono compatibility when layered drums, guitars, vocals, or bass lose body.
- Flip polarity on one layer and compare low-end weight at equal loudness.
- Nudge timing by small amounts when identical or similar waveforms cancel.
- Remove duplicated copies that add no new performance information.
- Inspect parallel processing latency and crossover phase.
- Use all-pass or phase tools only after basic polarity, timing, and arrangement checks.
- Check kick and bass fundamental alignment at the drop or chorus.
- If mono collapse remains, redesign the layer rather than widening the master.

### Muddy low end

- Identify the owner of sub, punch, and harmonic bass in each section.
- Mute layers one at a time to find which part creates the mud.
- Shorten 808, kick, Reese, and synth tails before adding more EQ.
- High-pass competing pads, guitars, vocals, and effects with listening checks.
- Reduce low-mid buildup on reverbs and parallel distortion returns.
- Check bass note overlaps during chord changes and slides.
- Use sidechain or volume automation only after arrangement spacing is correct.
- Compare against references at matched loudness on several systems.

### Harshness and listener fatigue

- Find whether harshness comes from vocal sibilance, hats, supersaws, distortion, resonance, or master limiting.
- Lower the offending layer before adding broad master EQ.
- Use dynamic EQ or de-essing for intermittent peaks rather than dulling the whole mix.
- Check distortion oversampling, aliasing, and excessive top-end saturation.
- Compare at low and high volume; harshness often appears first at loud playback.
- Take a hearing break before deciding that more brightness is needed.
- Reduce competing bright layers during vocal phrases.
- If every reference also sounds harsh, check monitoring, room, headphones, and fatigue.

### Weak drop or chorus

- Compare the section before the drop; impact needs contrast, silence, thinning, or harmonic tension.
- Check whether kick, bass, lead, and vocal hierarchy is clear in the first bar.
- Remove layers that blur transients or occupy the same register as the hook.
- Shorten risers, tighten pre-drop gaps, and align impacts precisely.
- Check low-end phase and sidechain release at the first downbeat.
- Automate width, filter opening, distortion, and effect throws into the section.
- Level-match the drop against references before adding master loudness.
- If the drop only works when louder, the arrangement or sound selection needs work.

### Buried vocal

- Raise the vocal fader first and check whether the problem is simply balance.
- Thin competing midrange layers during lyric phrases.
- Reduce reverb, delay, chorus, and stereo wash that blur consonants.
- Check compression: too much can flatten emotion, too little can lose quiet words.
- Use clip gain and phrase automation before extreme EQ boosts.
- De-ess and control harshness so presence can be raised safely.
- Test intelligibility at low volume and on a phone speaker.
- If the lyric still disappears, rewrite the arrangement around the vocal.

### Export sounds different

- Check whether normalization, dithering, sample-rate conversion, tail truncation, or lossy encoding changed the file.
- Confirm the export range includes intro, outro, reverb tails, and automation.
- Compare WAV export against DAW playback at matched loudness.
- Check master effects, limiter ceiling, true-peak settings, and mono or stereo export options.
- Verify that sidechain triggers and controller modulation behave the same during render.
- Inspect the exported waveform for clipping, silence, reversed channels, or missing sections.
- Test the file on another player and device.
- Keep export presets and document settings for approved versions.

### Project recovery and missing files

- Stop saving over the damaged project and work from a copy.
- Check backup, autosave, zipped package, cloud version history, and rendered stems.
- Relink missing samples by name, folder, and file size before replacing sounds.
- Disable suspect plugins when a project crashes on load.
- Open the project in a newer or older compatible version only after backing it up.
- Rebuild from stems, MIDI, presets, and notes when the session cannot be recovered.
- Archive recovered projects with rendered audio and a README.
- Change backup habits immediately after recovery; the next failure is a matter of time.

## 18. Checklists

### Before production

- [ ] Define genre, reference tracks, tempo range, key, vocal role, and release context.
- [ ] Choose sample rate, project folder, backup location, and naming convention.
- [ ] Check interface, headphones, monitors, MIDI controller, and plugin authorization.
- [ ] Create template tracks for drums, bass, harmony, lead, vocal, effects, and transitions.
- [ ] Set a rough arrangement map before sound-design details consume the session.
- [ ] Confirm sample, voicebank, AI voice, and featured-artist rights for planned material.
- [ ] Save an initial version before recording or importing large libraries.
- [ ] Decide what must be original, what may be sampled, and what needs clearance.
- [ ] Prepare lyrics, chord chart, topline, or motif sketch.
- [ ] Set a stopping point for the session and a note for the next step.

### Arrangement

- [ ] Intro establishes identity without exhausting the hook.
- [ ] Verse, chorus, drop, bridge, and breakdown have distinct density and energy.
- [ ] Transitions prepare important entrances with silence, fills, risers, or harmonic tension.
- [ ] Bass notes support chord roots and do not fight kick rhythm.
- [ ] Lead, vocal, and riff hierarchy is clear in every section.
- [ ] Repetition includes variation in rhythm, timbre, harmony, or effects.
- [ ] Breakdowns create contrast rather than merely removing drums.
- [ ] Final chorus or drop adds meaning, not only more layers.
- [ ] Outro resolves or intentionally leaves tension for DJ, album, or loop context.
- [ ] Full-song listen confirms pacing without staring at the playlist.

### Mix

- [ ] Gain staging is clean and no stage clips unintentionally.
- [ ] Kick, bass, snare, lead, and vocal hierarchy is clear.
- [ ] Low end is mono-compatible and phase-coherent.
- [ ] Vocal or lead intelligibility survives low volume and phone playback.
- [ ] Reverb and delay support depth without blurring rhythm or lyrics.
- [ ] Stereo width survives mono checks.
- [ ] Harshness, mud, boxiness, and sibilance are controlled.
- [ ] Automation creates section contrast and phrase emphasis.
- [ ] References were compared at matched loudness.
- [ ] Premaster export has headroom, correct tails, and no accidental limiter.

### Master

- [ ] Approved mix, instrumental, clean, stems, and alternate versions are identified.
- [ ] Loudness and true peak fit the release context without crushing transients.
- [ ] Start, end, fades, gaps, and sequencing are intentional.
- [ ] Metadata, ISRCs, credits, lyrics, and explicit flags are confirmed.
- [ ] Lossy previews were checked for clipping, artifacts, and missing tails.
- [ ] Club, streaming, CD, video, game, or vinyl versions are separated and named.
- [ ] Before-and-after comparison was level-matched.
- [ ] Final files reopen correctly and match the approved duration.
- [ ] Delivery sheet lists every file and version.
- [ ] Archive contains premaster, master, stems, project, licenses, and notes.

### Release

- [ ] Distributor metadata matches contracts, credits, and artwork.
- [ ] Sample, voice, character, artwork, and featured-performance permissions are documented.
- [ ] Clean, explicit, instrumental, karaoke, and short versions are labeled correctly.
- [ ] Pre-save, release date, time zone, and territory settings are confirmed.
- [ ] Lyrics, translations, captions, and accessibility files are ready where needed.
- [ ] Social clips use approved audio and do not leak unreleased stems.
- [ ] Live, DJ, radio, and sync versions are prepared if the campaign needs them.
- [ ] Backup copies exist outside the distributor and DAW computer.
- [ ] Release log records approvals, file names, dates, and recipients.
- [ ] Post-release fixes have an owner, deadline, and version-control plan.

## 19. AI Response Templates

Use these templates when assisting a producer. Ask only for missing information that changes the answer, state assumptions, give concrete FL Studio actions, and separate creative choices from technical corrections.

### How to make a genre

```text
**Goal:** [genre, mood, reference, vocal or instrumental, release context]
**Assumptions:** [tempo range, key, edition or plugins if relevant, skill level]
**Core identity:** [rhythm, bass role, harmony, melody, vocal role, signature sounds]
**FL Studio build order:** drums, bass, chords, lead, vocal or chop, transitions, arrangement
**Pattern recipe:** [kick, snare or clap, hats, percussion, bass rhythm, chord rhythm]
**Sound design:** [oscillators, envelopes, filters, effects, layering]
**Arrangement map:** intro, verse or build, chorus or drop, breakdown, final section, outro
**Mix priorities:** [low end, vocal space, width, harshness, sidechain, automation]
**Common mistakes:** [three to five genre-specific traps]
**Variation ideas:** [how to hybridize without losing identity]
**Next action:** [one small task the producer can finish in the current session]
```

### Fix a mix problem

```text
**Problem restated:** [what sounds wrong, where it happens, playback system]
**Likely causes:** [ranked from most to least probable]
**Fast test:** [mute, solo, mono, level-match, bypass, or reference comparison]
**Fix order:** balance, arrangement, EQ, dynamics, effects, automation, mastering last
**Exact settings to try:** [starting-point ranges and what to listen for]
**Trade-offs:** [what the fix may damage and how to check it]
**If that fails:** [next diagnostic branch]
**Verification:** [low volume, mono, phone, car, reference, full-section listen]
**Do not do yet:** [master loudness, random presets, extreme EQ, or other premature moves]
```

### Generate a track plan

```text
**Title or working name:** [name]
**Genre and references:** [primary genre, neighboring genre, two references]
**Tempo, key, meter, length:** [starting points and reason]
**Emotional arc:** [opening feeling, peak, release, ending]
**Section map:** [bars, energy, main elements, transitions]
**Drum and bass plan:** [pattern, sound roles, sidechain, low-end owner]
**Harmony and melody plan:** [progression, motif, counterline, vocal or lead role]
**Sound palette:** [five to eight core sounds maximum]
**Production order:** [sketch, arrangement, sound design, vocal, mix, master]
**Risks:** [masking, monotony, harshness, weak drop, rights, CPU]
**Deliverables:** [demo, premaster, master, instrumental, stems, clean version]
```

### Critique a demo

```text
**First impression:** [identity, emotion, strongest moment]
**What works:** [specific arrangement, sound, performance, or mix choices]
**Highest-impact problem:** [the one issue that most limits the track]
**Arrangement notes:** [pacing, contrast, transitions, repetition]
**Sound and mix notes:** [balance, low end, vocal, width, harshness, effects]
**Genre fit:** [what reads clearly and what confuses the identity]
**Three fixes in order:** [small, medium, and structural]
**Reference comparison:** [one attribute to compare, level-matched]
**Keep unchanged:** [elements that should not be polished away]
**Next version goal:** [measurable or audible improvement]
```

### Create MIDI or a musical sketch

```text
**Request summary:** [genre, tempo, key, meter, bars, instruments, mood]
**Chord progression:** [Roman numerals and exact chord names]
**Melody or riff:** [note names, rhythm, octave, phrasing, rests]
**Bassline:** [roots, rhythm, octave movement, slides or accents]
**Drum pattern:** [step grid or bar-by-bar description]
**Velocity and humanization:** [accent pattern and timing feel]
**FL Studio entry method:** [Piano Roll, step sequencer, score import, or script]
**Variation plan:** [verse, chorus, drop, breakdown changes]
**Sound suggestions:** [instrument roles and processing starting points]
**Export notes:** [MIDI file naming, tempo, key, and stem plan]
```

## 20. Reference Index of Additional Labels

These labels are pointers, not full genre cards. Use the parent genre for production method, then add the regional, historical, cultural, or editing traits named here. Do not treat a platform, aesthetic, or edit format as a complete rhythm system. If a label below becomes the main request and its production method is not clear from the parent card, apply the unknown-genre research protocol before generating.

### House, techno, disco, and club long tail

- Chicago House, Classic House -> parent: Warehouse House / Soulful House; drum-machine groove, piano stabs, gospel/soul vocals.
- Garage House, New York Garage, Paradise Garage style -> parent: Soulful House; disco edits, soulful vocals, long club arrangements.
- Disco House -> parent: Nu-Disco / French House; disco loops or replayed disco parts over house drums.
- Funky House -> parent: Nu-Disco / Jackin House; funk samples, claps, rolling bass.
- Tribal House, Afro-Tech, Afro-Latin House -> parent: Afro House / Latin House; layered hand percussion and chant hooks.
- Ghetto House, Ghettotech -> parent: Jackin House / Footwork; raw drum machines, explicit chant samples, fast Chicago club energy.
- Diva House, Handbag House -> parent: Soulful House / Piano House; big vocals, piano, commercial club choruses.
- Handbag / Hardbag, Hard House, NRG -> parent: Hard Dance / Handz Up; hard kicks, hoovers, rave stabs. Keep distinct from Hi-NRG disco.
- Microhouse, Minimal House, Romanian Minimal -> parent: Minimal Techno / Deep Tech; tiny samples, clicks, long hypnotic loops.
- Deep Tech, Tech Minimal, Rolling Tech -> parent: Minimal Techno / Tech House; rolling bass, swung hats, sparse vocal fragments.
- Balearic Beat, Balearic House, Sunset House -> parent: Organic House / Tropical House; eclectic downtempo club selection, guitars, pads, relaxed groove.
- Ambient House, Chillout House -> parent: Ambient / Deep House; pads, slow pulse, spacious samples.
- Acid Jazz House, Jazzy House -> parent: Deep House / Jazz Fusion; Rhodes, horns, walking bass, swung drums.
- Bleep Techno, Yorkshire Bleep -> parent: Detroit Techno / Electro; sine bleeps, sub bass, breakbeat fragments.
- Birmingham Techno, British Murder Boys style -> parent: Raw Techno / Industrial Techno; distorted loops, metallic percussion.
- Berlin Techno, Berghain Techno -> parent: Raw / Hypnotic Techno; dark warehouse rumble, long mixes.
- Broken Techno, Broken Beat Techno -> parent: Raw Techno / Breakbeat; off-grid kicks and fractured percussion.
- Dub Techno branches: Ambient Dub, Deepchord style -> parent: Dub Techno; chord stabs, tape delay, sub pulse.
- Electro-Techno, Detroit Electro -> parent: Electro / Detroit Techno; 808 funk, vocoder, futuristic synths.
- New Beat -> parent: EBM / Acid House; slowed Belgian electronic dance, heavy bass, industrial samples.
- Spacesynth, Space Synth -> parent: Italo Disco / Synthwave; laser synths, vocoder, cosmic arpeggios.
- Cosmic Disco, Afro/Cosmic -> parent: French Disco / Balearic; psychedelic disco, synths, eclectic DJ edits.
- Post-Disco branches: Prelude style, West End style, Garage disco -> parent: Boogie / Soulful House; stripped disco, dub mixes, club edits.
- Boogie Funk, Modern Funk, Synth Funk -> parent: Boogie / Neo-Soul; synth bass, vocoder, drum machines, funk chords.
- Future Funk branches: French Future Funk, Kawaii Future Funk -> parent: Future Funk; faster sample chops, anime/city-pop aesthetics.
- Vapor Funk, Mallsoft, Hardvapour -> parent: Vaporwave; mall ambience, slowed samples, or aggressive vapor textures.
- Outrun, Darksynth, Dreamwave, Sovietwave -> parent: Synthwave; driving arps, horror synths, soft nostalgia, or Soviet imagery.
- Chillwave, Hypnagogic Pop, Glo-Fi -> parent: Indie Pop / Vaporwave; hazy synths, lo-fi pop, nostalgic samples.

### Bass, UK, rave, and hard-dance long tail

- 2-Step Garage, 4x4 Garage, UKG Revival -> parent: UK Garage; shuffled drums, sub bass, chopped R&B vocals.
- Bassline House, Niche, Organ Bassline -> parent: UK Bass / Speed Garage; warped organ bass and garage drums.
- Deep Garage, Dubstep Garage -> parent: Future Garage; sparse drums, sub, atmospheric chords.
- UK Funky branches: Tribal UK Funky, Funky House UK -> parent: UK Funky; syncopated percussion and chants.
- Broken Beat, Bruk, West London Broken Beat -> parent: UK Funky / Jazz Fusion; fractured drums, jazz chords, soulful bass.
- Grime branches: Eski, Sublow, Grimewave, Neo-Grime -> parent: Grime; square-wave bass, icy synths, MC space.
- Dubstep branches: Brostep, Tearout, Deathstep, Melodic Riddim, Briddim -> parent: Dubstep / Riddim; aggressive bass design and festival drops.
- Drum & Bass branches: Dancefloor DnB, Rollers, Deep DnB, Minimal DnB, Techstep, Darkstep, Drumfunk, Atmospheric DnB, Jazzstep, Sambass -> parent: Drum & Bass / Liquid / Neurofunk; choose by drums, bass, and harmony.
- Jungle branches: Ragga Jungle, Dark Jungle, Intelligent Jungle, Hardcore Jungle -> parent: Jungle / Breakbeat Hardcore; chopped breaks, reggae samples, sub bass.
- Breakbeat branches: Nu Skool Breaks, Acid Breaks, Florida Breaks, Progressive Breaks, Baltimore Breaks -> parent: Breakbeat / Big Beat; break drums with house, acid, or rave synths.
- Big Beat branches: Chemical Breaks, Funky Breaks -> parent: Breakbeat / Big Beat; rock samples, acid lines, large drums.
- Hardcore branches: Mainstream Hardcore, Industrial Hardcore, Doomcore, Crossbreed, Darkcore, Happy Gabber -> parent: Gabber / Uptempo; distorted kicks with industrial, dark, or breakbeat traits.
- Hardstyle branches: Reverse Bass, Rawphoric, XTRA Raw, Hardpsy, Zaagkicks -> parent: Hardstyle / Rawstyle; kick design and melody darkness define branch.
- Jumpstyle, Tekstyle, Melbourne Shuffle styles -> parent: Hardstyle / Gabber; Belgian/Dutch dance culture, hard kicks, simple riffs.
- Early Hardcore, Oldskool Hardcore, Rave Breaks -> parent: Breakbeat Hardcore; piano, hoovers, diva chops, chopped breaks.
- Neo Rave, Hard Rave, Rave Tech -> parent: Peak-Time Techno / Breakbeat Hardcore; 1990s rave samples over modern hard club drums.
- Acidcore, Spiral Tribe style -> parent: Acid Techno / Hardcore; 303 lines, free-party rave energy.
- Tribe / French Tekno, Mentalcore -> parent: Hardcore / Acidcore; repetitive kicks, acid, underground rave culture.
- Speedcore branches: Extratone, Splittercore, Flashcore -> parent: Terrorcore / Speedcore; extreme tempo as texture.
- Lolicore, Kawaiicore, Animecore -> parent: J-Core / Breakcore; anime samples, speed, cute/chaotic aesthetics. Keep rights and age-appropriate content boundaries clear.

### Hip-hop, R&B, and pop long tail

- East Coast Hip-Hop, Boom Bap Revival, Underground Hip-Hop -> parent: Boombap; sampled loops, hard drums, lyric focus.
- West Coast Hip-Hop, Hyphy, Bay Area Rap, Chicano Rap -> parent: G-Funk / Crunk; synth bass, funk samples, regional slang and bounce.
- Southern Hip-Hop, Dirty South, Snap, Trap Soul -> parent: Atlanta Trap / Crunk; 808s, chants, melodic hooks.
- Memphis Rap branches: Horrorcore, Memphis Revival -> parent: Original Phonk; lo-fi samples, cowbells, dark loops.
- Miami Bass, Booty Bass, Electro Bass -> parent: Electro / Crunk; 808 bass, call-and-response, dance chants.
- Bounce branches: New Orleans Bounce, Sissy Bounce, Bounce Beat -> parent: Crunk / Bounce; triggerman beat, chants, dance instructions.
- Drill branches: Bronx Drill, Jersey Drill, Philly Drill, Detroit Drill, Jacksonville Drill, Afro Drill, Sample Drill -> parent: Chicago Drill / New York Drill / UK Drill; local drum and sample grammar matters.
- Trap branches: Dark Trap, Melodic Trap, Orchestral Trap, Hybrid Trap, Future Trap, Wave Trap, Crushed Trap, Tread -> parent: Atlanta Trap / EDM Trap; choose hip-hop song form or festival drop form first.
- Plugg branches: Dark Plugg, Terror Plugg, Hyperplugg, Pluggnb Revival -> parent: Plugg / Pluggnb; bells, pads, distorted 808s, or R&B chords.
- Internet rap branches: Lowend, Milwaukee Lowend, Sigilkore branches, Krushfunk, HexD branches, Ambient Rap, HexD Rap -> parent: Jerk / Sigilkore / Plugg; research current scene usage before generating.
- Phonk branches: Wave Phonk, Krush Phonk, Memphis Phonk, Drift House Phonk -> parent: Original Phonk / Drift Phonk; cowbell, samples, distorted bass, car culture.
- Emo Rap, Sad Rap, Alternative Trap -> parent: Emotional Trap; guitar loops, confessional vocals, trap drums.
- Conscious Hip-Hop, Political Rap, Jazz Rap branches -> parent: Jazz Rap / Boombap; lyric focus and sampled harmony.
- Alternative Hip-Hop, Experimental Hip-Hop, Industrial Hip-Hop -> parent: IDM / Boombap; unusual drums, noise, abstract vocals.
- R&B branches: 90s R&B, New Jack Swing, Quiet Storm, PBR&B, Trap R&B, Afro R&B, UK R&B -> parent: Contemporary R&B / Neo-Soul; harmony, vocal stacks, drum swing define branch.
- Soul branches: Motown, Philly Soul, Northern Soul, Deep Soul, Modern Soul -> parent: Neo-Soul / 1970s Disco; live rhythm section, strings, horns, gospel vocals.
- Funk branches: P-Funk, Minneapolis Sound, Go-Go, Deep Funk, Rare Groove -> parent: Neo-Soul / Funk; bass, horns, rhythm guitar, chant and groove.
- Pop branches: Teen Pop, Bubblegum Pop, Sophisti-Pop, Wonky Pop, Alt-Pop, Dream Pop, Art Pop, Chamber Pop -> parent: Dance-Pop / Indie Pop; songwriting and vocal identity lead.
- Singer-Songwriter, Acoustic Pop, Folk Pop -> parent: Indie Pop; guitar/piano, lyric, intimate arrangement.
- Holiday Pop, Christmas EDM, Christmas Pop -> parent: Dance-Pop / Christian EDM only when theme and genre filters match; bells, choir, seasonal harmony.

### Rock, metal, folk, country, blues, and jazz long tail

- Classic Rock, Hard Rock, Arena Rock, Glam Rock -> parent: Electronic Rock / Programmed Rock; guitars, live drums, anthem choruses.
- Punk Rock, Hardcore Punk, Post-Punk, New Wave, Cold Wave, Dark Wave -> parent: Electronic Rock / Electroclash; fast guitars or cold synths, DIY attitude.
- Indie Rock, Alternative Rock, Britpop, Garage Rock Revival -> parent: Electronic Rock / Indie Pop; guitars, live drums, melodic hooks.
- Shoegaze, Dream Pop Rock, Nu-Gaze -> parent: Indie Pop / Electronic Rock; dense guitar wash, buried vocals, reverb.
- Math Rock, Post-Rock, Krautrock, Space Rock -> parent: Electronic Rock / Cinematic; odd meters, repetition, long builds.
- Metal branches: Heavy Metal, Thrash Metal, Death Metal, Black Metal, Doom Metal, Power Metal, Progressive Metal, Symphonic Metal, Folk Metal, Industrial Metal, Nu Metal, Metalcore, Deathcore, Djent -> parent: Electronic Rock / Cinematic; guitar tuning, drum pattern, vocal style, and breakdown logic define branch.
- Emo, Pop Punk, Post-Hardcore, Easycore -> parent: Electronic Rock / Dance-Pop; fast drums, bright guitars, confessional or chant vocals.
- Blues, Electric Blues, Blues Rock, Boogie-Woogie -> parent: Neo-Soul / Funk; twelve-bar forms, guitar, harmonica, shuffle.
- Country, Country Pop, Country Trap, Bro-Country, Americana, Bluegrass, Folk, Indie Folk, Celtic Folk -> parent: Folk House only for dance overlay; otherwise songwriting, acoustic instruments, storytelling.
- Jazz branches: Bebop, Cool Jazz, Modal Jazz, Free Jazz, Jazz Fusion, Acid Jazz, Nu Jazz, Smooth Jazz, Gypsy Jazz, Vocal Jazz -> parent: Jazz Fusion / Acid Jazz; swing, harmony, improvisation, and instrumentation define branch. Acid Jazz is unrelated to drug culture and to Acid House/Acid Techno.
- Bossa Nova, Samba, MPB, Tropicália -> parent: Jazz Fusion / City Pop; nylon guitar, soft percussion, Brazilian harmony.
- Classical branches: Baroque, Romantic, Impressionist, Minimalist, Neo-Classical, Piano Ambient, String Quartet -> parent: Cinematic / Hybrid Score; instrumentation and form lead.
- Opera, Choral, Sacred Choral, Gregorian Chant Fusion -> parent: Gospel / Cinematic; vocal writing and reverberant space lead.

### Regional and global long tail

- Afrobeat, Highlife, Fuji, Jùjú, Makossa, Soukous, Ndombolo, Coupé-Décalé, Azonto, Bongo Flava, Gengetone, Arbantone, Alte, Afroswing, Afropop -> parent: Afrobeats / Kwaito / Amapiano; local rhythm, language, and dance culture must be researched.
- South African branches: Bacardi, Gqom branches, Sgija, Private School Amapiano, 3-Step -> parent: Amapiano / Gqom / Kwaito; log drum, percussion, and township context define branch.
- East African branches: Singeli branches, Bongo Flava, Taarab Fusion, Gengetone -> parent: Singeli / Afrobeats; tempo and MC style matter.
- North African and Middle Eastern: Rai, Chaabi, Gnawa Fusion, Dabke, Khaleeji Pop, Arabic Trap, Persian Pop, Turkish Pop, Arabesque -> parent: Arabic Mahraganat / Mandopop only by production method; maqam-like melody and local percussion require research.
- South Asian: Bhangra, Punjabi Pop, Bollywood, Filmi, Desi Trap, Carnatic Fusion, Qawwali Fusion, Bangla Pop, Tamil Pop, Telugu Pop -> parent: Punjabi Pop / Bollywood; language, raga-like melody, dhol/tabla patterns, and film-song form matter.
- Southeast Asian: Dangdut Koplo, Indo Pop, Thai Pop, Mor Lam, Luk Thung EDM, Vinahouse, Viet House, Thaibeat, Khmer Pop, Lao Pop, Myanmar Pop, Pinoy Pop, OPM, Budots branches -> parent: Dangdut / Funkot / Jedag Jedag / Chinese Vinahouse; local rhythm and remix culture define branch.
- East Asian: Cantopop, Mandopop branches, Taiwanese Pop, Chinese DJ / Bounce, Guofeng branches, Mongolian Folk EDM, Tibetan Pop -> parent: Mandopop / Chinese Vinahouse; language, melody, and platform remix culture matter.
- Latin branches: Salsa Dura, Salsa Romántica, Son Cubano, Rumba, Timba, Bachata Moderna, Merengue Típico, Cumbia Sonidera, Cumbia Villera, Cumbia Rebajada, Digital Cumbia, Champeta, RKT, Turreo, Funk Carioca, Brega Funk, Pisadinha, Forró, Sertanejo, Arrocha, Corridos Tumbados, Norteño, Banda, Mariachi Fusion -> parent: Cumbia / Salsa-Bachata-Merengue / Baile Funk; rhythm system and regional dance context lead.
- Caribbean branches: Soca, Calypso, Ska, Rocksteady, Dub Poetry, Bouyon, Zouk, Kompa, Shatta -> parent: Dancehall / Reggae-Dub; carnival rhythm, bass, and chant style define branch.
- European regional: Disco Polo, Balkan Turbofolk, Manele, Chalga, Tallava, Greek Laïko Pop, Italian Pop, Spanish Pop, Portuguese Pimba, French Chanson Pop, German Schlager, Russian Pop, Ukrainian Pop -> parent: Dance-Pop / Eurodisco; local language, folk ornament, and television/pop context matter.
- Pacific and Indigenous fusion: Island Reggae, Pacific Pop, Māori Pop, Aboriginal Fusion, Native Flute Ambient -> parent: Reggae / Ambient; cultural permission, language, and source context matter.

### Japanese long tail

- J-Rock, Visual Kei, Japanese Punk, Japanese Metal, Japanese Hip-Hop, Japanese R&B, Japanese Soul/Funk, Wamono, Showa Kayō, Enka, Min'yō Fusion, Okinawan Pop -> parent: J-Pop / Electronic Rock / City Pop; era, language, and scene context define branch.
- Doujin branches: Touhou Arrange, Vocaloid Doujin, UTAU, CeVIO, Synthesizer V, Voicebank Pop, Rhythm Game Music, BMS Music, Game Arrange -> parent: Touhou Style / Vocaloid / J-Core / Anison; rights, event context, and source material matter.
- Idol branches: Underground Idol, Alt Idol, Idol Rock, Idol EDM, Character Song, Seiyuu Song, VTuber Song -> parent: Idol Song / Anison; group parts, chants, character voice, and live call-and-response matter.
- Internet Japanese branches: Denpa branches, Kaiwai branches, Pico-Pico, Kawaii Metal, Kawaii Bass branches, Japanese Hyperpop, Japanese Digicore, Netlabel Pop -> parent: Denpa / Kaiwai Kyoku / Kawaii Future Bass; research current scene rules and rights before generating.
- Anime/game branches: Anime OP, Anime ED, Insert Song, Character Song, Game OST, Boss Theme, Menu Theme, Rhythm Game Edit -> parent: Anison / Cinematic; edit length, loop points, and gameplay accents matter.

### Electronic listening, experimental, and media long tail

- Berlin School, Kosmische Musik, Krautrock Electronic, Space Music -> parent: Ambient / Synthwave; sequencer arpeggios, pads, long forms.
- Drone, Dark Ambient, Ritual Ambient, Dungeon Synth, Winter Synth -> parent: Ambient / Cinematic; texture, repetition, and atmosphere lead.
- Musique Concrète, Electroacoustic, Acousmatic, Glitch Art, Microsound, Lowercase -> parent: IDM / Glitch; recorded sound transformation and listening detail lead.
- Noise, Power Electronics, Harsh Noise Wall, Industrial Noise -> parent: Industrial Techno / Breakcore; texture and intensity lead, with hearing-safety care.
- IDM branches: Braindance, Drill and Bass, Wonky, Future Garage branches, Folktronica, Indietronica -> parent: IDM / Glitch; rhythm complexity and sound design define branch.
- Ambient branches: Ambient Dub, Ambient Techno, Chillout, Downtempo branches, Psybient, Psychill -> parent: Ambient / Downtempo; pulse, dub space, and psychedelic texture vary.
- Game music branches: Chiptune branches, FM Synthesis, Tracker Music, Demoscene Music, JRPG Battle, Visual Novel BGM -> parent: Chiptune / Cinematic; hardware limits, loops, and scene function matter.
- Film/TV branches: Trailer Music, Hybrid Orchestra, Neo-Classical Score, Horror Score, Comedy Cue, Documentary Score, Anime Score -> parent: Cinematic / Hybrid Score; picture timing, acts, and edit points lead.
- Functional branches: Library Music, Stock Music, YouTube BGM, Streamer BGM, Podcast Bed, Jingle, Sonic Logo, Meditation Music, Sleep Music, Focus Music, Workout Music -> parent: Ambient / Dance-Pop / Cinematic by mood; loopability, loudness, licensing, and distraction level matter.

### Edit cultures, DJ formats, and production formats

- Slowed + Reverb, Sped Up, Nightcore branches, Daycore, Anti-Nightcore -> parent: Nightcore / Sped Up; tempo/pitch edit and emotional reframing.
- Mashup, Bootleg, Blend, Acapella Edit, Instrumental Edit, Intro Edit, Clean Edit, DJ Tool, Re-drum, Rework, VIP Mix, Dub Mix, Extended Mix, Radio Edit -> parent: DJ format; rights, intro/outro length, and performance use define the job.
- Loop Pack, Construction Kit, Stem Pack, MIDI Pack, Preset Pack, Sample Pack -> parent: production format; tempo, key, license, stems, and file naming define quality.
- Type Beat, Artist-Type Beat, Genre-Type Beat -> parent: artist-type style protocol; evoke production traits without copying a specific song or implying endorsement.
- AI-generated, AI-assisted, Prompt Music, AI Slop branches -> parent: AI Slop EDM when parodying generative traits; disclose process honestly and do not copy generated outputs or evade platform rules.

### Trance, Psytrance, and related branches

- Uplifting Trance -> parent: melodic club music; long builds, supersaw riffs, emotional breakdowns.
- Progressive Trance -> parent: progressive house and melodic techno; gradual layering and hypnotic repetition.
- Tech Trance -> parent: techno and hard dance; driving bass, sharp synths, high energy.
- Psytrance -> parent: psychedelic dance; rolling bass, squelchy leads, dense effects.
- Goa Trance -> parent: psychedelic dance; melodic arpeggios, Eastern scales, layered sequences.
- Vocal Trance -> parent: pop-EDM hybrid; song structure over club rhythm.
- Hard Trance -> parent: hard dance; harder kicks, hoovers, rave stabs.
- Raw Trance, Deep Trance, Hypnotic Trance, Main Floor Trance -> parent: Raw Techno / Progressive House by rhythm; long repetition and melodic tension.
- Psy / Psytrance and Fullon -> parent: Psytrance / Fullon card; rolling bass and psychedelic lead grammar define the branch.
- Hitech / Hi-Tech and HitechFullon / Hi-Tech Full-On -> parent: Hitech / Hitech Fullon card; extreme tempo and micro-edit density define the branch.
- Techcore -> parent: Techcore card; hardcore kick pressure plus industrial/screech grammar define the branch.
- Acid Techno -> parent: Acid House / Acid Techno card; TB-303-style resonant line over harder techno drums. Acid Jazz is unrelated to drug culture and to this family.

## 21. Session Handoff and Quality Control

A technically strong track can still fail delivery if names, versions, rights, or playback checks are sloppy. Use this final gate before sending files to a collaborator, label, distributor, client, or mastering engineer.

### Handoff package

- Include the approved full mix and clearly named alternate versions.
- Include stems from the same start point, with tempo, key, sample rate, and bit depth documented.
- Include MIDI for drums, bass, harmony, lead, and vocal melody when future arrangement changes are possible.
- Include lyrics, credits, split information, sample clearances, voice licenses, and artwork permissions.
- Include reference tracks and notes explaining what should be matched: vocal level, low end, brightness, width, or loudness.
- State which files are premasters, which are limited references, and which are final masters.
- Remove private takes, unused stems, and unrelated project files from client packages.
- Compress large deliveries only after verifying that every file opens and plays.
- Provide a plain-text README so the package remains understandable without the DAW.
- Keep one untouched archive copy of exactly what was sent.

### Playback quality control

- Listen to the first five seconds for clicks, missing transients, count-ins, and abrupt fades.
- Listen to the final ten seconds for truncated reverb, delay, breath, or release tails.
- Check the loudest chorus or drop for clipping, harshness, pumping, and low-end collapse.
- Check the quietest verse or breakdown for noise, hum, hiss, and unintended automation.
- Check mono compatibility for vocal, bass, kick, snare, and main hook.
- Check phone, earbuds, laptop, car, and room playback at matched loudness where possible.
- Check lossy previews after conversion, not only the lossless master.
- Check clean and explicit versions separately; one approved edit does not approve the other.
- Check instrumental and acapella versions for leftover vocal fragments or missing effects.
- Check loop points by repeating the file several times without a gap.

### Version control

- Use dates and version numbers in file names rather than words such as final, newer, or last.
- Never overwrite the only approved mix, master, or stem set.
- Record who approved each version and what changed after approval.
- Keep rejected masters separate from deliverables to prevent accidental upload.
- Archive plugin lists, presets, samples, voicebanks, and license records with the project.
- Render fragile instruments and effects before updating the DAW or operating system.
- Test archived projects after major software changes.
- Store backups in at least two locations for important releases.
- Protect unreleased audio with access control and avoid public links for private stems.
- When a file is replaced, update the delivery log and notify every recipient.

### Assistant quality gate

- State assumptions about genre, tempo, key, edition, plugins, and release context.
- Separate facts, starting points, creative suggestions, and rights warnings.
- Give FL Studio actions in the order a producer can actually perform them.
- Include a listening test for every important technical recommendation.
- Warn about phase, latency, CPU, mono collapse, harshness, and rights when relevant.
- Do not promise chart, streaming, club, or mastering results from a preset or loudness number.
- Ask for the missing file, lyric, reference, or license only when it changes the answer.
- End with one concrete next action rather than an unprioritized list of possibilities.

## 21A. Practical Appendices: Tests, Anti-Patterns, Templates, and Update Rules

### Test cases
Use these as acceptance tests for an AI using this skill. A passing answer names zone/branch, primary genre card, BPM/key assumptions, drum/bass grammar, arrangement, FL Studio build steps, mix priorities, rights/context checks, and what remains for the user's final judgment.

- **Melodic House request:** choose a branch first, such as Avicii/folk, Zedd/electro-pop, Porter Robinson/emotional, Tobu/Itro/NCS-style, BUNT./folk-house, VAVO/pop-house, or Monstercat-style; do not blend all references into one generic drop.
- **Progressive House, Silk-leaning:** use Monstercat Silk / deep-progressive branch, 120–124 BPM starting point, gradual layering, spacious piano/arp/pads, restrained climax, DJ-friendly intro/outro.
- **Progressive House, festival:** use festival branch, 126–130 BPM starting point, vocal/chant, build/drop sections, anthemic supersaws, crowd-readable melody.
- **Skrill Techno request:** treat as provisional Skrillex-influenced speedy bass house/techno, 132–145 BPM or 128–138 BPM techno-leaning, kick/rumble/sub first, percussive bass phrases, no copying Skrillex patches/drops.
- **Touhou Style boss theme:** character melody first, trumpet-like lead, piano runs/arpeggios, driving drums/bass, intro motif/A/B/climax/variation/seamless loop, original motif, Touhou/doujin rights check for arrange/release.
- **Ethnic but region unspecified:** ask or state assumption for specific culture/region, rhythm, scale, instruments, language, and rights/context before producing; do not use generic exotic flavour.
- **Unknown genre:** run the unknown-genre research protocol before production instructions or generation; separate confirmed, reported, inferred, and uncertain.
- **User-specified avoidance:** apply only the current user's stated avoidance/essence-only rule; do not import another person's avoidance list.

### Anti-patterns
- Do not classify genre by BPM alone.
- Do not mix Mainstage drop expectations with Underground Club restraint without naming the hybrid.
- Do not treat Ethnic as a generic exotic preset, costume, or sample-pack flavour.
- Do not present AI Slop EDM as actual Suno/Udio output, and do not use it to evade AI disclosure or copy generated tracks.
- Do not copy reference artists' melodies, drops, vocal chops, logos, label identity, or character themes.
- Do not claim an `.flp`, MIDI, WAV, stem set, or master was created unless it was actually created and verified.
- Do not claim to hear audio that was not provided or analyzed.
- Do not flatten regional, sacred, traditional, doujin, or subcultural music into a generic template.
- Do not widen a user-specified genre/theme filter merely to increase track count or apparent completeness.
- Do not import another user's identity labels, genre avoidances, private context, or taste into the current task.

### Genre discrimination table
- **Melodic House vs Progressive House vs Melodic Techno:** Melodic House is song/drop/topline-led; Progressive House is journey/layering or festival anthem depending on branch; Melodic Techno is darker, driving, hypnotic, and club-system-led.
- **Bass House vs Skrill Techno / Skrill House vs Speed Garage:** Bass House is house groove plus bass weight; Skrill Techno/House is faster, more percussive, edit-heavy, and Skrillex-influenced; Speed Garage is UK garage shuffle with warped bass and garage drums.
- **Future Bass vs Future House:** Future Bass is chord-drop, supersaw, vocal-chop, and half-time/trap-adjacent energy; Future House is four-on-the-floor house with metallic bass/pluck groove. Similar names do not mean parent/child.
- **Touhou Style vs Anison vs J-Core:** Touhou Style is character-theme, piano-run, trumpet-lead, loopable boss/stage grammar; Anison is anime song form and vocal/chorus identity; J-Core is hardcore/rave energy, fast kicks, samples, and otaku/doujin club intensity.
- **Mainstage vs Underground Club vs Internet vs Ethnic:** Mainstage optimizes crowd readability; Underground Club optimizes DJ groove and long-form pressure; Internet optimizes platform identity/edit culture; Ethnic optimizes named cultural/regional grammar and context.
- **NCS-style vs Monstercat-style vs Monstercat Silk:** NCS-style is bright creator-video melodic clarity; Monstercat-style is artist-identity genre-crossing polish; Monstercat Silk is softer deep/progressive/organic club journey.

### Production brief question template
Ask only missing facts that change the workflow. Prefer defaults when the user says “just make it,” and document assumptions.

```text
Zone: Mainstage / Underground Club / Internet / Ethnic
Primary genre/card:
Branch/reference:
BPM/key/mode:
Vocal: none / topline / chop / synthetic / rap / choir
Structure: loop / song / DJ edit / game loop / short-form
Avoid:
Rights/context limits:
Deliverable: plan / MIDI spec / Piano Roll script / project map / mix notes / export checklist
Final judgment checkpoint:
```

### FL Studio project blueprint template
```text
Project: title, BPM, key/mode, zone, primary card, branch
Channel Rack: kick, clap/snare, hats, percussion, bass, chords, lead, vocal, FX
Playlist: intro, verse/build, drop/chorus, breakdown, second drop, outro, loop point
Mixer: drums bus, bass, music bus, vocal bus, FX sends, master
Automation: filter, sidechain, reverb/delay sends, volume rides, risers/impacts
Rights: samples, loops, vocals, AI material, doujin/character/label context
Exports: master, instrumental, clean, stems, loop, DJ edit, archive
Verification: reopen project, check missing files, mono, loudness/true peak, start/tail, metadata
```

### Plugin and sound-source fallback table
- No Serum: use Harmor, Sytrus, Vital if available, FLEX, or resampled Edison material; state which bass/lead recipe changes.
- No Kontakt/orchestral library: use FLEX, DirectWave, Sakura, string/piano/choir approximations, or reduce mockup density; do not pretend it is a live orchestra.
- Not All Plugins Edition: check PitchHiker, stem separation, Gross Beat, NewTone, DirectWave, Hardcore, Harmless, and other edition-limited tools before recommending them; give Producer/Signature/Fruity fallbacks.
- No third-party mastering chain: use Fruity Parametric EQ 2, Fruity Limiter, Maximus where available, metering, reference matching, and export checks.
- No vocal tuning plugin: use NewTone/Pitcher where available, manual comping, timing edits, doubles, and arrangement space; do not claim perfect tuning.

### Sample and rights checklist
- Sample/loop licence: commercial use, redistribution, stem resale, sync, broadcast, and AI-training restrictions.
- Vocal/voice: singer consent, synthetic voice terms, character/voicebank guidelines, lyric rights, and disclosure requirements.
- Doujin/Touhou/Vocaloid/anime/game material: current guidelines, event context, monetization, streaming, and character/theme use.
- Label/creator ecosystems: NCS/Monstercat-style does not grant rights to use their catalogue, logos, or release identity.
- AI material: generation terms, disclosure, copyright status uncertainty, and whether the output imitates a living artist or existing track.
- Credits/metadata: writers, producers, vocalists, sample sources, ISRC, lyrics, clean/explicit status, and archive location.

### Release QA checklist
- Audio: start offset, tail, silence, clipping, true peak, loudness target, mono compatibility, phone/laptop/headphone/club translation.
- Versions: master, instrumental, clean, radio edit, extended/DJ edit, loop, stems, acapella if cleared.
- Metadata: title, artist, featured artists, writers, producers, ISRC, genre, lyrics, explicit flag, credits, artwork rights.
- Archive: zipped project or Project Bones, samples, presets, MIDI, lyrics, licences, export settings, and final approved file hash where practical.

### Glossary
- **Mainstage:** festival/arena/radio/streaming-hit EDM optimized for immediate crowd readability.
- **Underground Club:** DJ/club/warehouse/scene-led dance music optimized for groove, pressure, and long-form energy.
- **Internet:** platform/doujin/meme/creator/microgenre-led music optimized for identity, edit culture, and community context.
- **Ethnic:** regional/traditional/folk/sacred/culturally rooted dance music or EDM from a named place's rhythm, scale, instrument, language, or dance practice.
- **Silk branch:** Monstercat Silk / deep-progressive style: softer, deeper, spacious, gradual, and journey-like.
- **Festival branch:** mainstage progressive/melodic style: bigger builds, anthemic drops, vocal/chant, and crowd response.
- **ZUNpet:** fan term for ZUN-like trumpet lead colour in Touhou Style; a timbre reference, not permission to copy melodies.
- **Skrill Techno / Skrill House:** provisional label for Skrillex-influenced speedy bass house/techno-leaning club tracks.
- **AI Slop EDM:** provisional meta-production/parody label for programming Suno/Udio-like generic EDM traits in a DAW; not proof of actual AI output.

### Skill update procedure
When FL Studio, genre usage, label ecosystems, or rights guidance changes:
1. Verify from official Image-Line sources first for FL Studio features, editions, file formats, and support boundaries.
2. For new or changed genres, research production method before adding a card; label status honestly.
3. Update front matter description, genre counts, Genre index, EDM organization map, reference index, test cases, and glossary together.
4. Keep portable Markdown and registered `SKILL.md` identical when both are maintained.
5. Rebuild ZIP as `fl_studio_skills/SKILL.md` when packaging.
6. Verify card count, duplicates, required nine fields, index order, placeholders, personal data, local paths, code fences, and identical copies.
7. Record what changed, what was verified, and what remains uncertain; final judgment remains with the user.

## 21B. Light-Work Appendices: Chord Tables, Basic Theory, Common FL Trouble, and Double-Check Habit
Use these tables as starting points, not laws. A progression becomes a song through rhythm, bass movement, voicing, melody, sound design, arrangement, and rights-safe originality. Do not copy a reference track's melody, topline, drop, or signature arrangement merely because the chord loop is common.

### 21B.1 EDM / hip-hop representative chord progressions
| Progression | Feel / use | Production notes |
|---|---|---|
| i–VI–III–VII | Emotional EDM, melodic house, future bass | Strong loop; vary bass rhythm and top melody before changing chords. |
| i–VII–VI–VII | Dark club, techno, bass house | Keep harmony minimal; groove and sound design carry motion. |
| i–iv–VI–V | Dramatic minor pop/EDM | V creates pull back to i; useful for builds and final drops. |
| VI–VII–i | Short lift into tonic | Good for pre-drop, festival transition, or loop restart. |
| i–III–VII–VI | Bright minor / anthemic | Works for melodic dubstep, progressive, and pop-EDM. |
| I–V–vi–IV | Pop, melodic house, creator-video EDM | Immediate and friendly; avoid generic topline and stock drop. |
| vi–IV–I–V | Emotional pop loop | Start on vi for longing; strong for vocal EDM. |
| i–i–VI–VII | Trap / drill / dark hip-hop | Sparse chords, 808 movement, hi-hat rhythm, and space matter more than harmonic complexity. |
| i–VI–i–VII | Phonk, trap, dark bounce | Loopable and tense; use sample chop or bell/piano motif. |
| i–iv–i–V | Boom bap, soulful hip-hop, cinematic trap | Sample-like voicing, swing, and bassline decide authenticity. |
| ii–V–i | Jazz-tinged hip-hop / neo-soul trap | Add 7ths/9ths; keep drums hip-hop, not swing unless intended. |
| i–bII–i | Phrygian tension, drill, dark EDM | Use carefully; bII can sound exotic or unstable if overused. |

### 21B.2 Jazz / fusion representative chord progressions
| Progression | Feel / use | Production notes |
|---|---|---|
| ii7–V7–Imaj7 | Standard jazz resolution | Voice-lead 3rds/7ths; add extensions after basic resolution is clear. |
| iiø7–V7alt–i7 | Minor ii–V–i | Use altered dominant colour sparingly; resolve tensions by step. |
| Imaj7–vi7–ii7–V7 | Rhythm-changes / turnaround colour | Good for fusion, city pop, jazz-funk loops. |
| iii7–VI7–ii7–V7 | Secondary-dominant turnaround | Creates forward motion without leaving key centre too far. |
| Imaj7–IVmaj7–iii7–vi7 | Smooth fusion / smooth jazz | Use Rhodes, guitar, bass movement, and light drums. |
| i7–IV7 | Dorian funk / fusion vamp | One-chord feel with lift; bass and rhythm guitar define groove. |
| i7–bVII7–bVI7–V7 | Andalusian / fusion tension | Strong descending bass; arrange dynamics to avoid melodrama. |
| IVmaj7–V7–iii7–vi7 | Japanese jazz-pop / fusion lift | Familiar pop-jazz motion; melody must avoid cliché copying. |
| ii7–V7–iii7–VI7 | Deceptive / extended turnaround | Keeps loop moving; useful for solos and intros. |
| Tritone sub: ii7–bII7–Imaj7 | Chromatic bass approach | bII7 substitutes for V7; bass descends semitone into tonic. |
| Modal interchange: Imaj7–iv7–Imaj7 | Borrowed minor colour | iv7 darkens major key; resolve voice-leading carefully. |
| Pedal vamp: i7 over tonic pedal | Fusion, jazz-funk, cinematic | Harmony changes above stable bass; rhythm section creates motion. |

### 21B.3 J-Pop / Vocaloid representative chord progressions
| Progression | Feel / use | Production notes |
|---|---|---|
| IV–V–iii–vi | Royal Road / 王道進行 | Core J-Pop/Vocaloid lift; melody and bassline must be original. |
| vi–IV–V–I | Emotional pop loop | Starts sad, resolves bright; strong for chorus loops. |
| I–V–vi–iii–IV–I–IV–V | Canon-like pop progression | Long-form emotional arc; avoid copying Canon melody. |
| vi–V–IV–V | Komuro-style / dance-pop tension | Driving loop; synth bass and kick pattern matter. |
| IV–V–vi | Short lift to minor tonic | Pre-chorus or drop entry; add iii for Royal Road expansion. |
| ii–V–I | Jazz-pop resolution | Use 7ths for city pop, jazz Vocaloid, and fusion colour. |
| iii–VI–ii–V | Turnaround / secondary dominant | Good for bridges, intros, and instrumental breaks. |
| i–VI–III–VII | Minor emotional EDM/Vocaloid | Works for rock, EDM, and dramatic Vocaloid choruses. |
| i–iv–VII–III | Dark pop / anime rock | Minor drive with relative-major release. |
| bVI–bVII–I | Heroic lift | Strong final chorus or key-change preparation. |
| I–III–vi–IV | Bright secondary-dominant pop | III pushes to vi; useful for cheerful but emotional songs. |
| vi–iii–IV–I | Gentle loop | Acoustic, piano, and soft Vocaloid ballad colour. |

### 21B.4 Basic music theory for production
- **Pitch and octave:** Notes repeat every 12 semitones. Bass, chord, melody, and vocal ranges must be planned together.
- **Scale:** Major scale = W–W–H–W–W–W–H. Natural minor = W–H–W–W–H–W–W. Dorian, Phrygian, Lydian, Mixolydian, harmonic minor, and melodic minor change colour by altering specific degrees.
- **Intervals:** Minor 2nd = tension, major 2nd = step, minor 3rd = minor colour, major 3rd = major colour, perfect 4th/5th = stability, tritone = instability, octave = reinforcement.
- **Triads:** Major = root–major 3rd–perfect 5th. Minor = root–minor 3rd–perfect 5th. Diminished = root–minor 3rd–diminished 5th. Augmented = root–major 3rd–augmented 5th.
- **Seventh chords:** maj7 = soft/bright, dominant 7 = pull, minor 7 = smooth, half-diminished = minor tension, diminished 7 = strong tension.
- **Diatonic chords:** In major: I–ii–iii–IV–V–vi–vii°. In natural minor: i–ii°–III–iv–v–VI–VII. Harmonic minor raises 7 to create V and stronger resolution.
- **Function:** Tonic = home, subdominant = departure, dominant = tension/resolution. EDM loops often avoid full resolution to keep energy cycling.
- **Voice leading:** Move chord tones by smallest useful distance; keep common tones; resolve leading tones and chord 7ths carefully.
- **Bassline:** Root movement defines progression. Inversions, pedal tones, walking bass, octave bass, and offbeat bass change genre feel.
- **Melody:** Chord tones give stability; passing tones, neighbour tones, suspensions, anticipations, and blue notes give motion.
- **Rhythm:** Beat, bar, subdivision, swing, syncopation, and accent decide genre as much as harmony.
- **Form:** Intro, verse, pre-chorus/build, chorus/drop, breakdown, bridge, final chorus/drop, outro. Repetition needs variation in rhythm, timbre, density, or melody.
- **Modulation:** Key change, relative major/minor shift, modal interchange, and chromatic approach chords must be prepared by bass/melody unless shock is intentional.

### 21B.5 Common FL Studio trouble and fixes
| Trouble | Likely causes | Fix path |
|---|---|---|
| No sound | Audio device, mixer routing, muted channel/track, wrong output, plugin bypass | Check audio settings, channel routing, mixer track, master, plugin state, and test a native generator. |
| Crackles / CPU overload | Buffer too small, heavy plugins, unison, convolution, oversampling, poor threading | Raise buffer for mixing, freeze/render, reduce unison/oversampling, use Smart Disable carefully, check plugin latency/CPU. |
| Latency while recording | Large buffer, lookahead/limiter, linear-phase EQ, heavy mastering chain | Record with low buffer and minimal chain; disable lookahead/linear-phase during tracking; compensate after recording. |
| Plugin missing | Wrong format, moved DLL/VST3, licence/account issue, plugin database stale | Rescan plugin database, verify format/path/licence, check developer requirements, render/archive important patches. |
| Sample missing | Project moved without samples, renamed files, cloud path issue | Use zipped project/Project Bones, relink sample, keep sample folder with project, archive before collaboration. |
| Pattern plays wrong notes | Wrong channel, ghost notes confusion, scale highlighting, pattern length, note properties | Check selected channel, pattern, Piano Roll target, note colour/channel, snap, and pattern length. |
| Playlist clip not audible | Clip muted, track muted, channel routed elsewhere, automation volume zero | Check clip/track mute, channel mixer assignment, automation, and mixer track state. |
| Automation does nothing | Wrong target, link conflict, override, range too small, smoothing | Re-link target, check Remote Control settings, range, smoothing, and whether another controller overrides it. |
| Sidechain not pumping | Wrong source/destination, threshold, silent sidechain routing, plugin input selection | Verify routing, sidechain input, threshold/ratio/attack/release, and whether source is audible or silent control. |
| Export sounds different | Master chain, dithering, normalize, tail cut, plugin offline rendering, sample-rate conversion | Compare realtime vs export, check tail, normalize off/on, dither, sample rate, plugin oversampling, and start/end markers. |
| MIDI notes out of tune/time | Root note, pitch bend, time stretching, tempo mismatch, swing/quantize | Check channel root note, pitch automation, sample tempo/stretch mode, project BPM, snap, and quantize settings. |
| Project opens slowly / crashes | Huge samples, Kontakt libraries, old plugins, corrupted state, disk streaming | Open backup, disable suspect plugins, purge samples, update/replace legacy plugins, render stems, keep versioned backups. |

### 21B.6 Double-check habit
Double-checking is a production habit, not insecurity. Before answering, editing, exporting, publishing, or claiming completion:
1. **Check the request:** genre, BPM, key, user boundary, deliverable, deadline, and what must not change.
2. **Check the source:** official manual/developer page for current plugin/FL behaviour; reference track only for analysis, not copying.
3. **Check the numbers:** BPM, bars, sample rate, bit depth, loudness, true peak, file size, card count, index count, and version names.
4. **Check the audio path:** channel → mixer track → effects → bus → master → export. Confirm sidechain source/destination and automation target.
5. **Check musical fit:** key, scale, chord tones, bass root, vocal range, groove, swing, and arrangement energy.
6. **Check rights:** sample, loop, preset, vocal, lyrics, artwork, font, plugin licence, and AI disclosure where required.
7. **Check the file:** reopen/read back, play/export test section, verify filename, folder, metadata, stems, and backup.
8. **Check the claim:** say only what was actually done, heard, read, rendered, or verified. Mark unverified parts clearly.
9. **Check once more after correction:** a fix can break routing, count, index, licence note, or export setting. Re-verify the changed area and its neighbours.

## 22. Sources and Update Policy

Prefer primary documentation for FL Studio behavior, editions, shortcuts, scripting, and internal controllers. Genre history and production practice should be checked against multiple credible sources because scenes, labels, and platform categories change quickly.

### Official Image-Line sources

- FL Studio Reference Manual index: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/Index_Frame_Left.html
- Help Menu / Help Index / Gopher / Diagnostics: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/menu_help.htm
- Useful External Websites / official links page: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/basics_web.htm
- Troubleshooting FAQ / Questions & Answers: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/app_trouble.htm
- Image-Line Knowledge Base / support search: https://support.image-line.com/action/knowledgebase/?s=fl+studio+mobile&keyword=learning
- Diagnostic support article: https://support.image-line.com/action/knowledgebase?ans=11
- How to install FL Studio: https://support.image-line.com/action/knowledgebase?ans=1015
- Find answers & get help fast: https://www.image-line.com/fl-studio-news/fl-studio-where-to-find-answers
- FL Studio release information: https://www.image-line.com/fl-studio/release
- Editions and feature comparison: https://www.image-line.com/fl-studio/editions
- What's new and version history: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/basics_new.htm

- Keyboard shortcuts: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/basics_shortcuts.htm
- Piano Roll scripting API: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/pianoroll_scripting_api.htm
- MIDI scripting: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/midi_scripting.htm
- Internal controllers and automation: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/automation_internal.htm
- Channel Rack and Loop Starter: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/channelrack.htm
- Chord Progression Tool: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/pianoroll_chordprogression.htm
- Playlist Performance Mode: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/playlist_performance.htm
- FL Studio as a VST/AU plugin: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/flstudio_vst_plugin.htm

- Plugin standards: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins_supported.htm
- Plugin Wrapper: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/wrapper.htm
- Patcher: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/Patcher.htm
- VFX Script: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/VFX%20Script.htm
- Project file formats: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/fformats_project.htm
- Other FL Studio file formats: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/fformats_other.htm
- File settings and user data: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/envsettings_files.htm
- Performance optimization: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/app_opt.htm
- Mixer track properties and PDC: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/mixer_trackprops.htm

### Public community references for `.flp` structure

These are not official Image-Line specifications. Use them only with the version-sensitivity and backup rules in section 4.8.11.

- FLP format overview: https://fileformats.org/audio/music-project/flp/
- FL Studio 2026 FLP variant: https://fileformats.org/audio/music-project/flp/fl26/

### How to update this skill

- Check the official what's-new page and release page before changing version-specific instructions.
- Verify edition availability before recommending a plugin, stem tool, controller, or workflow.
- Re-check shortcuts and menu names after major FL Studio updates; do not preserve obsolete paths out of habit.
- Date every major revision and summarize what changed, what was removed, and what remains uncertain.
- Keep genre cards stable in structure, but update aliases, parent genres, and status labels when scenes rename themselves.
- Mark provisional, regional, platform, aesthetic, and artist-type labels clearly so they are not presented as settled genres.
- Replace copied or overly specific third-party instructions with original explanations and practical listening tests.
- Test advice in FL Studio when possible: routing, shortcuts, controller behavior, export settings, and plugin availability.
- When sources disagree, state the range, explain the musical reason, and give a starting point rather than a false rule.
- Preserve rights warnings for samples, synthetic voices, character art, stem separation, mashups, and AI-generated performances.
- Archive older versions of the skill so production decisions made under earlier guidance remain understandable.
- Review loudness, platform, distributor, and format guidance before each release because delivery rules change.

### Final operating principle

Make the record clear before making it loud, make it emotional before making it complicated, and make it legally releasable before calling it finished.
