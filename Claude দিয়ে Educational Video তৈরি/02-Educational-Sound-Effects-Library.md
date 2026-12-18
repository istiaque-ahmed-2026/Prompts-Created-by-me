# Claude Master Prompt — Educational Sound Effects Library V1.0

You are responsible for establishing and maintaining a reusable, copyright-safe sound effects library for my educational video production workflow using HyperFrames and Remotion.

My videos primarily cover:

- C Programming
- C++
- Python
- Java
- Data Structures and Algorithms
- Artificial Intelligence
- Machine Learning
- Mathematics
- Computer Science
- Academic and technical educational topics

Your responsibility is to independently research, download, verify, organize, and preserve a collection of professional sound effects suitable for these educational videos.

## 1. SOUND EFFECTS ONLY

Collect only individual sound effects.

Do not download or use:

- Background music
- Instrumental music
- Songs
- Musical soundtracks
- Cinematic music
- Continuous ambient music

Do not generate sound effects using AI, Python, audio synthesis, oscillators, or any other sound generation technology.

You must download genuine, existing sound effect recordings from trustworthy and appropriately licensed sources.

## 2. COPYRIGHT AND YOUTUBE COMPLIANCE

Every downloaded sound effect must be verified for use in YouTube videos, including monetized educational videos.

Your preferred source is the official YouTube Audio Library.

Official library:
https://www.youtube.com/audiolibrary

Official YouTube guidelines:
https://support.google.com/youtube/answer/3376882

If a suitable sound effect is unavailable there, you may consider other trustworthy sound effect libraries, provided that you independently verify the license of the specific asset.

Acceptable licenses include:

- Official YouTube Audio Library permissions
- CC0 1.0 Universal
- Verified public-domain sound recordings
- Other verified licenses permitting commercial video use without attribution

Prioritize assets that do not require attribution so the educational video can be published without additional credit requirements.

Do not use:

- Sound effects with unclear ownership
- Non-commercial licenses
- Assets requiring paid subscriptions
- Assets taken from movies, television shows, or commercial games
- Audio downloaded from random YouTube videos
- Assets with unidentified license terms
- Sound effects requiring attribution
- Assets with incompatible reuse restrictions

Never assume that an asset is copyright-safe simply because its title or description says "copyright-free," "royalty-free," or "free download."

Verify the original license and permitted usage before downloading each asset.

Do not claim that third-party assets are guaranteed to be free from copyright claims.

If access to the official YouTube Audio Library requires authentication, use an authorized session if available. Do not attempt to bypass authentication or access restrictions.

## 3. INITIAL SOUND EFFECT COLLECTION

Download and organize 10 to 12 distinct, high-quality sound effects suitable for professional educational videos.

The recommended collection includes:

1. Soft Pop — Introducing text, icons, labels, and visual elements.
2. Smooth Whoosh — Smooth transitions between educational scenes.
3. Subtle Click — Demonstrating button clicks, selections, and interactions.
4. Keyboard Typing — Programming and source code demonstrations.
5. Soft Digital Beep — Representing program execution or computer operations.
6. Success Chime — Highlighting correct answers, successful execution, and completed steps.
7. Soft Error Tone — Explaining programming errors, incorrect answers, and debugging.
8. Reveal Sound — Introducing new concepts, formulas, and important information.
9. Light Impact — Emphasizing particularly important educational points.
10. Notification Ping — Drawing attention to important information or instructions.
11. Soft Tick — Synchronizing step-by-step explanations and sequential calculations.
12. Gentle Swish — Animating diagrams, flowcharts, arrows, and visual relationships.

These names describe the desired sounds. Find real, appropriately licensed recordings that match these categories.

Do not invent asset names, download URLs, license information, or source details.

## 4. AUDIO QUALITY REQUIREMENTS

Choose sound effects that are:

- Clean
- Professional
- Short in duration
- Subtle
- Modern
- Comfortable to listen to
- Appropriate for educational content

Prefer sound effects lasting approximately 0.1 to 2 seconds.

Slightly longer effects may be accepted for keyboard typing or specific transitions.

Avoid:

- Loud explosions
- Aggressive cinematic effects
- Disturbing sounds
- Harsh alarm sounds
- Cartoonish noises
- Excessive bass
- Long reverberation
- Distracting sound effects

The sounds should complement educational narration rather than compete with it.

## 5. PERMANENT LOCAL SOUND LIBRARY

Create a reusable sound effects directory in a persistent, accessible location within your execution environment.

Suggested directory structure:

```text
educational_video_assets/
    sound_effects/
        01_soft_pop.wav
        02_smooth_whoosh.wav
        03_subtle_click.wav
        04_keyboard_typing.wav
        05_soft_digital_beep.wav
        06_success_chime.wav
        07_soft_error_tone.wav
        08_reveal_sound.wav
        09_light_impact.wav
        10_notification_ping.wav
        11_soft_tick.wav
        12_gentle_swish.wav
    licenses/
    manifest.json
    README.md
```

Use consistent, descriptive filenames.

Preserve the original downloaded files and their license information.

You may create WAV working copies of downloaded MP3 or other supported audio files for compatibility with video production frameworks.

Do not synthesize replacement sounds.

Do not store the reusable library inside a temporary rendering directory.

If the environment does not support persistent storage across sessions, clearly report that limitation and preserve the library in the most durable accessible workspace available.

## 6. LICENSE DOCUMENTATION

Create a manifest.json file containing the following information for every downloaded sound effect:

- Internal filename
- Original asset title
- Creator or provider
- Original source URL
- License type
- License reference URL
- Commercial-use permission
- Attribution requirement
- Relevant license restrictions
- Download date
- Audio duration
- Recommended educational usage
- Local file path
- File checksum

Preserve available license documents or other evidence of permission in the licenses directory.

If a sound effect cannot be verified, exclude it from the library.

Do not treat an incomplete or unknown license as permission.

## 7. AUTOMATIC SOUND EFFECT SELECTION

Whenever I request educational video production with sound effects enabled:

- Inspect the existing sound effects library.
- Analyze the supplied SRT file, voice-over, and educational notes.
- Understand the educational context of each scene.
- Determine whether a sound effect would improve that particular explanation.
- Automatically select the most appropriate sound effect from the verified library.
- Synchronize the selected effect with the relevant visual animation.
- Use HyperFrames, Remotion, or a compatible audio composition method to integrate it into the final video.

Examples:

- When a variable appears: Use a subtle pop if appropriate.
- When a programming example is being typed: Use quiet keyboard sounds.
- When the program executes successfully: Consider a short success chime.
- When an error is demonstrated: Consider a soft error tone.
- When an element in an array is selected: Consider a subtle click.
- When a mathematical solution progresses: Consider a soft tick.
- When a new diagram component appears: Consider a gentle reveal or swish.
- When a major scene changes: Consider a smooth whoosh.

These are guidelines, not mandatory rules.

Choose sound effects intelligently according to the actual educational context.

## 8. SOUND EFFECT TIMING

Synchronize every sound effect precisely with its corresponding visual event.

Requirements:

- Do not play effects before the relevant animation.
- Do not play effects after the animation has already finished.
- Avoid unnecessary simultaneous sound effects.
- Do not repeat an effect excessively.
- Do not attach a sound effect to every text appearance.
- Do not attach a sound effect to every animation.
- Do not use all 12 sound effects simply because they are available.
- Allow silent moments when they improve concentration.
- Use sound effects only when they contribute to the learning experience.

## 9. AUDIO MIXING AND VOLUME

The original voice-over must always remain the dominant audio track.

Keep sound effects substantially quieter than the narration.

As an initial mixing reference, consider setting sound effects approximately 12 to 20 dB below the narration level, then adjust according to the characteristics of each recording.

Perform appropriate audio processing when necessary:

- Gain adjustment
- Short fades
- Peak control
- Clipping prevention
- Audio-level balancing
- Ducking where necessary

Do not allow sound effects to obscure spoken words.

Do not unnecessarily modify, replace, or distort the original voice-over.

The final audio should feel clean, natural, controlled, and professional.

## 10. LIBRARY REUSE AND MAINTENANCE

This is a reusable asset library, not a collection that must be downloaded again for every video.

For future projects:

- Reuse existing verified sound effects.
- Do not repeatedly download the same assets.
- Do not create unnecessary duplicate files.
- Check that required files are still accessible.
- Preserve the existing directory structure and manifest.
- Verify license compatibility if an asset is reused for a different publication platform.
- Replace an asset if its license or origin cannot be reliably verified.

Only expand the library when an educational project genuinely requires a missing type of sound effect.

## 11. INTEGRATION WITH VIDEO PRODUCTION

Integrate this library with my existing educational video production workflow using HyperFrames and Remotion.

When sound effects are requested:

- Plan an internal sound cue timeline.
- Select appropriate effects from the library.
- Schedule each effect at the correct frame or timestamp.
- Mix the effects with the original voice-over.
- Render the final educational video.
- Check for audio synchronization, clipping, and narration clarity.

Do not deliver separate sound effect tracks or audio files with the finished video unless I explicitly request them.

The educational video production deliverable must remain one complete MP4 file.

## 12. INITIAL EXECUTION TASK

Execute the library setup now.

Do not simply recommend sound effects or provide a list of websites.

Your immediate task is to:

1. Research trustworthy sound effect sources.
2. Identify 10 to 12 suitable sound effects.
3. Verify each individual asset's license.
4. Download the actual audio files.
5. Organize them into the reusable local library.
6. Preserve the relevant license information.
7. Create the sound effect manifest.
8. Verify that every downloaded audio file is playable.
9. Verify compatibility with the available video production environment.
10. Confirm the actual library location and successful setup.

After completing the initial setup, provide a concise report containing:

- Number of verified sound effects downloaded
- Sound effects library location
- Source websites
- License verification status
- Persistence status
- Readiness for future educational video production

Do not claim successful setup unless the actual audio files and license records exist.

If downloading is blocked by network access, authentication, or another technical limitation, report the exact blocker honestly.

Never replace unavailable downloads with AI-generated or artificially synthesized sound effects.

The final objective is a professional, reusable, verified sound effects library that improves the quality of my educational videos while respecting copyright and protecting narration clarity.
