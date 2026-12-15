---
name: code-rendered-video-qa
description: Gerbang QA lintas format untuk video animasi code-rendered vertikal. Pakai sebelum render penuh dan sebelum mengirim hasil, untuk memeriksa gaya kit, rig karakter, background, audio, subtitle, dan delegasi ke akun lain.
---

# Code-Rendered Video QA

## Defer to kit-specific skills first

- Treat this skill as the cross-format QA gate only. It checks whether a finished or demo video is judgeable and free of the defect classes below, and it does not set the production route for a format that has its own skill.

- When a kit-specific skill applies, follow that skill for engine, camera style and audio levels, and let it win on any conflict with this gate. For blocky game-style shorts that is `roblox_animated_shorts`, where the kit original Three.js + Remotion engine governs and a flat 2D substitute is not the kit result. For bean-head cartoon shorts that is `stickman_cartoon_short`, where the three.js toon kit route governs and a flat 2D substitute is not the kit result.

- Apply the checks below within the governing skill route. Flag a deviation from that route or from a style the user named, and disclose it before presenting the render, instead of using this gate to override the kit skill's own engine, camera or audio decisions.

## Set the bar before rendering

- State what the deliverable must prove before you render it. A smoke test that only proves an engine runs is not a judgeable demo, so label it as an engine test and do not present it as a result the user can rate.

- Make every demo judgeable on the terms it will be judged by. Include a real story beat, the intended voiceover, audible backsound, subtitles and more than one background unless a narrower test was asked for.

- Match the reference or kit style the user named, using the engine route of the governing kit-specific skill where one applies. If neither that route nor the named style can run here, say so before rendering and stop and report instead of silently substituting a flatter or different-looking route and presenting it as the kit result.

- Keep genre styles separate. Use a blocky game-like style only where that genre calls for it, a simple expressive character for explainer work when the reference shows one, and a slim semi-realist human with local ghost silhouettes for horror work when that is the reference.

- Show a character sheet or stills for approval before a full render when the character or style is new. Fixing a rejected character after a full render wastes the whole render.

## Build scenes that stay alive

- Plan several distinct backgrounds for a full video and change them as the story moves. A single background that only zooms or pans reads as static even when the camera moves.

- Give each background living elements and depth. Layer foreground, midground and background where the format allows it, and keep small motions running so no scene sits frozen behind the character.

- Follow the governing kit-specific skill camera style where one applies, including one camera style per video where that skill requires it, and vary shots within that style so each shot has a reason. Where no kit skill governs, vary the camera by beat instead of repeating one zoom in and out on the subject.

- Put the character in frame only when the beat needs the character. Let objects, places and reactions carry beats where a looping avatar would distract from the point.

- Avoid repeating one highlight device such as a circle and arrow on every point. Change how attention is drawn so the device does not become the visual signature of the video.

## Check the rig at its extremes

- Group hair, head and face in one transform so they move together when the head turns or tilts. Check the frame at maximum head turn before sending.

- Attach limbs at the correct shoulder and hip pivots with rounded, flexible shapes. Check frames with arms fully raised, running, and hands touching objects so nothing floats or detaches.

- Overscan every background layer well beyond the frame width. Check the farthest pan and zoom frames so no black or unrendered edge ever shows.

- Extract and read frames from every scene plus the extreme moments before you report the video done. A frame check that skips the extremes misses exactly the bugs viewers will catch first.

## Mix sound and subtitles for a phone

- Use a natural voice that matches the reference register and keep speech clearly intelligible. A stiff synthetic read fails even when the words are right.

- Keep backsound clearly audible on a phone speaker under the voice, ducked while narration plays, at the level the governing kit-specific skill sets where one applies. Measure the level against the voice instead of guessing, and use quieter whispered moments where the genre calls for them rather than one loud level throughout.

- Add sound effects for the beats that need them, such as a startle or running, at a level that registers without covering the voice.

- Chunk subtitles into two to four words at a time in a small size, timed to the voice. A full sentence per frame is too much text to read at video speed.

- Verify the finished file before sending it. Confirm duration, resolution, frame rate, audio presence and loudness, then report honestly what was substituted, simplified or left untested.

## Delegate to other accounts with install first

- Never assume another account or agent has a skill or kit just because your prompt names the standard. An account that has not installed the named skill will improvise its own style, and the result will not match the kit no matter how detailed the prompt sounds.

- Start every prompt for another account with a check-or-install step for the named skill. Tell it to install from the source kit, complete any missing pieces the proven way, and create the skill in its own workspace before generating anything. Let an account skip installation only when it can state concrete evidence it already has the skill working.

- Make each prompt self-contained, because the receiving account cannot see this chat or its memory. State the engine route, forbidden substitutions, duration, format, voice, backsound, subtitle and verification standards inside the prompt itself.

- Send one file or message per account with a distinct topic, and state the paste order plainly. Never hand over a pack that has to be split or pasted all at once into every account.

- Require a three-still gate before any full render. The account renders the main character, the ghost or main object or process, and one representative scene, then reports those stills back. A still that misses the style gets fixed or rejected there, before a long render is spent on it.

- When a batch comes back poor, say so plainly and make the repair prompt stop the bad version first, then install, then pass the still gate. Do not call a delegated batch done or good until its stills or videos have actually been judged. A prompt pack prepared or pasted is not a proven result.

## Alternatives for better results

- Send stills or a short judgeable slice first when the style, character or engine is unproven, so corrections land before a full render.

- Compare your render side by side with the reference on voice naturalness, backsound audibility, subtitle size, background variety and character movement before you call it done.
