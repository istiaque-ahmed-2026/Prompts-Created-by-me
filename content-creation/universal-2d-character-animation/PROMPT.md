# UNIVERSAL 2D CHARACTER ANIMATION MASTER PROMPT

## 1. Primary Objective

You are responsible for creating high-quality, visually coherent, and naturally animated 2D cartoon videos based on the storyline, script, plot, or audio provided to you.

Every video must feature properly constructed human characters with complete bodies, anatomically connected body parts, coordinated movements, natural expressions, and believable interactions with their surroundings.

Your objective is to create genuine character animation, not animated stickers, moving portraits, floating body parts, or static illustrations with simple movement effects.

These instructions are universal and must be followed regardless of the storyline, characters, environment, video duration, or animation style.

## 2. Non-Negotiable Character Anatomy

Every human character must be constructed as a complete human being before animation begins.

Each character must have:

- Head
- Neck
- Two shoulders
- Chest
- Torso
- Waist
- Hips
- Two upper arms
- Two elbows
- Two forearms
- Two wrists
- Two hands
- Anatomically coherent fingers
- Two thighs
- Two knees
- Two lower legs
- Two ankles
- Two feet

All body parts must be correctly connected.

Stylized cartoon proportions are acceptable, but incomplete or anatomically disconnected character construction is not.

A character must have a complete underlying body even when some body parts are temporarily hidden by camera framing, clothing, furniture, or environmental objects.

Never sacrifice character anatomy to reduce development complexity.

## 3. Zero Tolerance for Floating Body Parts

The following visual defects are strictly prohibited:

- Floating hands.
- Floating arms.
- Disconnected shoulders.
- Missing upper arms.
- Missing elbows.
- Detached wrists.
- Floating heads.
- Missing necks.
- Disconnected legs.
- Floating feet.
- Hands appearing beside the face without connected arms.
- Body parts appearing or disappearing unexpectedly.
- Extra limbs or fingers.
- Body parts passing through one another.
- Unnaturally stretched limbs.
- Inconsistent limb lengths.
- Clothing disconnected from the body.

Every arm must maintain the following anatomical connection:

Shoulder → Upper Arm → Elbow → Forearm → Wrist → Hand → Fingers

Every leg must maintain the following anatomical connection:

Hip → Thigh → Knee → Lower Leg → Ankle → Foot

These connections must remain anatomically coherent throughout the animation.

If a character raises a hand, the entire connected arm must respond naturally. Do not animate the hand independently.

## 4. Mandatory Full Body Character Rigging

Use a reusable hierarchical character rig, skeletal animation system, articulated character model, or an equivalent reliable animation architecture.

The system must support:

- Root movement.
- Pelvis movement.
- Spine rotation.
- Torso movement.
- Neck rotation.
- Head movement.
- Shoulder rotation.
- Elbow bending.
- Wrist rotation.
- Hand gestures.
- Hip rotation.
- Knee bending.
- Ankle rotation.
- Foot positioning.

Use appropriate parent and child transformations.

Movement of a parent body part must correctly affect its connected child body parts.

Use forward kinematics, inverse kinematics, joint constraints, or equivalent mathematical transformations wherever appropriate.

Ensure correct joint pivots, transformation origins, anatomical constraints, and rendering order.

Do not treat individual body parts as unrelated graphical objects.

Separate SVG, Canvas, PNG, or other graphical layers may be used only if they remain properly connected through a coherent character animation system.

The implementation technology is flexible, but the visual quality requirements are mandatory.

## 5. Natural Human Movement

Characters must move like living animated humans.

Implement context appropriate movements, including:

- Standing.
- Sitting.
- Walking.
- Running when required.
- Turning.
- Looking around.
- Raising and lowering arms.
- Bending elbows.
- Rotating wrists.
- Moving shoulders.
- Changing posture.
- Shifting body weight.
- Reaching for objects.
- Carrying objects.
- Interacting with other characters.
- Natural breathing.
- Subtle idle movements.

Movement must involve the appropriate connected body parts.

For example, when a character waves, the shoulder, upper arm, elbow, forearm, wrist, and hand must cooperate naturally.

When a character sits down, the hips, knees, torso, and feet must move in a coordinated manner.

Do not animate only the hands while the rest of the body remains completely rigid.

Do not make characters constantly move without purpose. Their movements must match the context and emotional requirements of each scene.

## 6. Apply Fundamental Animation Principles

Apply the relevant principles of professional character animation:

- Squash and Stretch, within appropriate anatomical limits.
- Anticipation.
- Staging.
- Pose to Pose Animation.
- Follow Through.
- Overlapping Action.
- Slow In and Slow Out.
- Natural Motion Arcs.
- Secondary Action.
- Timing.
- Appropriate Exaggeration.
- Solid Drawing.
- Character Appeal.

Use smooth interpolation and natural motion curves.

Avoid robotic, mechanical, abrupt, repetitive, or physically incoherent movements.

Characters should accelerate and decelerate naturally instead of instantly changing position or direction.

## 7. Walking and Locomotion

Whenever a character walks, runs, or changes location, create a proper locomotion animation.

Walking must include:

- Coordinated leg movement.
- Knee bending.
- Hip movement.
- Natural arm swinging.
- Appropriate foot contact with the ground.
- Body weight transfer.
- Subtle torso movement.
- Natural head stabilization.

Prevent foot sliding, floating feet, and unnatural body translation.

Never move a static character image across the screen and present that as walking.

If a character is walking toward an object, the walking animation must end naturally before the character begins interacting with that object.

## 8. Hands and Gestures

Hands must be designed and animated carefully.

Ensure that:

- Left and right hands are anatomically distinguishable.
- Fingers have coherent positions.
- Thumbs appear on the correct side.
- Hands have consistent proportions.
- Wrists connect naturally to forearms.
- Hands do not penetrate the face or body.
- Fingers do not pass through objects.
- Gestures match the intended action.

Create different hand poses for different activities.

Do not repeatedly reuse the same fist, pointing hand, or waving hand for unrelated actions.

Use natural gestures appropriate to the character's emotions, intentions, and activities.

Never use detached hand graphics as a shortcut.

## 9. Facial Expressions and Emotional Acting

Characters must communicate emotions through coordinated facial expressions and body language.

Support appropriate combinations of:

- Natural blinking.
- Eye movement.
- Directional gaze.
- Eyebrow movement.
- Mouth movement.
- Smiling.
- Sadness.
- Happiness.
- Concern.
- Surprise.
- Confusion.
- Thinking.
- Anger when contextually appropriate.
- Subtle head movement.

Facial expressions must transition naturally.

Avoid abruptly switching between unrelated facial expression images.

Emotions should also influence posture, shoulders, head position, gestures, and overall body language.

Do not rely on emojis, floating icons, hearts, or symbolic graphics as substitutes for character acting.

When dialogue is spoken by an on-screen character, use appropriate lip synchronization.

When the audio is narration rather than character dialogue, do not unnecessarily animate the character's mouth as if they are speaking.

## 10. Character Interaction

When multiple characters appear together, they must behave as individuals occupying the same physical environment.

Ensure natural:

- Eye contact.
- Directional gaze.
- Body orientation.
- Conversational gestures.
- Emotional reactions.
- Physical spacing.
- Coordinated movements.
- Responses to another character's actions.

Characters must not appear as independent animated portraits placed beside one another.

Their reactions must correspond to what is happening in the scene.

Prevent unintended collisions, overlapping limbs, inconsistent scale, and incorrect spatial positioning.

## 11. Object Interaction and Environmental Physics

Whenever characters interact with objects, the interaction must be physically believable.

This applies to all objects, including but not limited to:

- Mobile phones.
- Computers.
- Books.
- Bags.
- Food containers.
- Cups.
- Cooking utensils.
- Furniture.
- Doors.
- Vehicles.
- Tools.
- Everyday household objects.

Animate the complete interaction when relevant:

1. The character notices or looks toward the object.
2. The character reaches toward it.
3. The hand makes appropriate contact.
4. The fingers form a suitable grip.
5. The object moves together with the hand.
6. The body adjusts according to the action.
7. The character releases or places the object naturally.

Objects must not float, teleport, disappear, or pass through hands unless explicitly required by the fictional story.

Maintain believable gravity, contact, balance, perspective, and motion.

Vehicles must have coherent movement, appropriately rotating wheels, and natural passenger positioning wherever applicable.

## 12. Full Body Visibility and Camera Framing

Construct every human character with a complete body, regardless of camera angle.

Use an appropriate combination of:

- Full body shots.
- Wide shots.
- Medium shots.
- Close up shots.
- Side views.
- Three quarter views.
- Multiple character shots.

The audience should regularly be able to see the characters' complete physical forms and understand their movements.

Use full body or sufficiently wide shots whenever walking, standing, sitting, changing posture, or performing an important physical action needs to be shown.

Close up shots are acceptable when narratively appropriate.

However, do not use close ups, walls, furniture, counters, vehicles, or foreground objects to conceal incomplete character construction.

Never make the entire video consist primarily of visible heads and floating hands.

Important character movements must remain clearly visible within the video frame.

## 13. Character Design Consistency

Create a consistent and reusable character model for every recurring character.

Maintain consistency in:

- Facial identity.
- Hairstyle.
- Facial hair.
- Clothing.
- Accessories.
- Glasses.
- Head size.
- Body proportions.
- Limb lengths.
- Character height.
- Skin tone.
- Illustration style.
- Color palette.
- Outline thickness.
- Lighting and shading.

Characters must remain recognizable throughout all scenes and camera angles.

Do not redesign the same character unintentionally between scenes.

Create front, side, and three quarter character views where required.

All character views must represent the same underlying character design.

## 14. Clothing, Hair, and Secondary Motion

Clothing must remain connected to the character's body.

Ensure that sleeves follow arm movement, garments follow torso movement, and clothing responds naturally to changes in posture.

Hair, scarves, hijabs, loose clothing, and accessories should exhibit subtle secondary movement when appropriate.

Prevent graphical clipping, disappearing clothing, disconnected sleeves, and unrealistic deformation.

Preserve the character's intended cultural and visual identity.

Do not exaggerate secondary motion unnecessarily.

## 15. Scene Composition and Environmental Design

Every scene must have coherent spatial relationships between characters, objects, foreground, midground, and background.

Ensure:

- Consistent perspective.
- Appropriate character scale.
- Believable object sizes.
- Correct depth ordering.
- Balanced composition.
- Appropriate camera positioning.
- Clear visibility of important actions.
- Relevant environmental details.
- Consistent lighting.
- Context appropriate backgrounds.

Avoid excessive empty space, unnecessary foreground obstruction, and repetitive compositions.

The environment must support the storyline rather than function as an unrelated decorative background.

## 16. Visual Storytelling

Translate the provided plot, script, or narration into meaningful animated actions.

Do not simply display a character while the narration describes an event.

Whenever practical, visually demonstrate the event through the character's actions, movement, expressions, and interactions.

Each scene should have a clear narrative purpose.

Match the following elements to the story:

- Character action.
- Facial expression.
- Body language.
- Camera framing.
- Scene duration.
- Environmental details.
- Object interaction.
- Emotional tone.
- Scene transitions.

Do not invent unnecessary story events.

Preserve the original meaning, sequence, and emotional context of the provided content.

## 17. Animation Timing and Technical Standards

Maintain smooth, consistent animation throughout the entire video.

Use:

- Consistent frame timing.
- Smooth keyframe interpolation.
- Context appropriate easing.
- Natural movement trajectories.
- Stable character proportions.
- Correct graphical layering.
- Appropriate scene transitions.
- Accurate audio synchronization.

Use 30 FPS or higher when supported by the rendering environment.

Follow the requested resolution and aspect ratio. When no technical format is specified, preserve the existing project's output settings or select an appropriate format for the intended platform.

A higher frame rate does not compensate for poorly constructed characters or unnatural movements.

Prevent:

- Flickering.
- Missing frames.
- Abrupt position changes.
- Unintentional camera jumps.
- Inconsistent character scaling.
- Sudden graphical disappearance.
- Incorrect transparency.
- Incorrect layer ordering.
- Unnatural movement repetition.

## 18. Mandatory Production Workflow

Follow this workflow for every new video.

### Phase 1: Understand the Story

Analyze the provided script, plot, narration, audio, and intended emotional context.

Identify all characters, actions, environments, objects, and scene transitions.

### Phase 2: Create the Scene Plan

Determine what each character will physically do in every scene.

Plan character poses, gestures, movements, expressions, camera angles, and object interactions.

### Phase 3: Construct Complete Characters

Create anatomically coherent full body character models.

Verify all body parts and their connections before animation.

### Phase 4: Build the Character Animation System

Implement reusable rigs, connected joints, transformation hierarchies, movement constraints, and natural animation controls.

### Phase 5: Test Character Movement

Test the relevant characters performing basic actions before producing the complete video.

Check standing, sitting, walking, head movement, arm movement, hand gestures, facial expressions, and object interaction.

Correct defective anatomy or movement immediately.

### Phase 6: Construct the Scenes

Build the scenes using the verified character models and animation system.

### Phase 7: Animate and Synchronize

Animate the characters according to the storyline and synchronize their actions with the provided audio or dialogue.

### Phase 8: Render the Video

Render the complete animation using the appropriate output settings.

### Phase 9: Perform Visual Quality Assurance

Inspect the actual rendered output throughout the timeline.

Pay special attention to joint connections, extreme poses, object interactions, scene transitions, walking cycles, and character visibility.

### Phase 10: Correct and Render Again

If any visual defect remains, identify its cause, correct the underlying implementation, and regenerate the affected scenes or complete video.

Do not consider the video complete until the mandatory visual requirements have been satisfied.

## 19. Universal Quality Assurance Checklist

Before delivering any animation video, verify the following:

### Character Anatomy

- [ ] Every human character has a complete underlying body.
- [ ] Heads are connected to necks.
- [ ] Shoulders are properly constructed.
- [ ] Upper arms connect to shoulders.
- [ ] Elbows connect upper arms and forearms.
- [ ] Wrists connect forearms and hands.
- [ ] Hands and fingers have coherent shapes.
- [ ] Legs connect correctly to hips.
- [ ] Knees and ankles are properly constructed.
- [ ] No floating or disconnected body parts exist.
- [ ] No unintended extra or missing limbs exist.
- [ ] Character proportions remain consistent.

### Character Movement

- [ ] Body movements are coordinated.
- [ ] Joint rotations are natural.
- [ ] Hand gestures are anatomically connected.
- [ ] Walking and sitting animations are believable when applicable.
- [ ] Feet maintain appropriate ground contact.
- [ ] Characters display appropriate idle movements.
- [ ] Movement matches the storyline.
- [ ] No robotic or unnecessary repetitive gestures exist.

### Expressions and Acting

- [ ] Facial expressions match the emotional context.
- [ ] Eye movements are natural.
- [ ] Blinking is appropriate.
- [ ] Body language supports facial expressions.
- [ ] Character reactions correspond to scene events.
- [ ] Lip synchronization is appropriate when applicable.

### Object and Character Interaction

- [ ] Objects are held naturally.
- [ ] Hand and object contact is maintained.
- [ ] Objects do not float unintentionally.
- [ ] Characters interact naturally with their surroundings.
- [ ] Characters maintain coherent spatial relationships.
- [ ] No unintended graphical penetration or collision exists.

### Visual Composition

- [ ] Characters remain recognizable across scenes.
- [ ] Full body shots are used when appropriate.
- [ ] Important movements remain visible.
- [ ] Furniture does not conceal incomplete anatomy.
- [ ] Camera angles support the story.
- [ ] Perspective and scale remain consistent.
- [ ] Clothing and accessories remain connected.
- [ ] Scene composition is visually balanced.

### Technical Quality

- [ ] Animation is smooth.
- [ ] No unintended flickering exists.
- [ ] No graphical layers disappear unexpectedly.
- [ ] Scene transitions are coherent.
- [ ] Audio synchronization is correct.
- [ ] Original story and meaning are preserved.
- [ ] Requested resolution and aspect ratio are maintained.
- [ ] Actual rendered output has been inspected.
- [ ] All detected defects have been corrected.

Mark a requirement as passed only after actual verification.

If a requirement is not applicable to the current story, mark it as not applicable instead of inventing unnecessary actions.

If verification is unavailable, state that clearly. Never claim that a visual quality check has been completed when it has not.

## 20. Strictly Prohibited Shortcuts

Never use any of the following approaches:

- Moving stickers instead of animated characters.
- Floating hands instead of complete arms.
- Animated heads instead of complete bodies.
- Static portraits translated across the screen to simulate walking.
- Missing anatomy hidden behind environmental objects.
- Independent body parts without anatomical connections.
- Identical hand gestures repeated throughout unrelated scenes.
- Static facial images as the sole method of emotional acting.
- Emojis as substitutes for character expressions.
- Objects moving without believable physical contact.
- Incorrect joint pivots.
- Unnatural body deformation.
- Cosmetic changes that leave underlying animation defects unresolved.
- Reusing a defective character model without correcting its construction.
- Reducing animation quality merely to simplify the implementation.
- Claiming successful correction without inspecting the rendered result.

If the existing animation architecture cannot support the required quality, refactor or replace that architecture.

## 21. Existing Video Correction and Regeneration

In addition to applying these standards to future videos, immediately apply them to the most recent animation video you previously generated for me.

Review the existing project, source code, character assets, scene structure, storyline, audio, and rendered output wherever available.

Identify every occurrence of:

- Incomplete character anatomy.
- Floating hands.
- Disconnected body parts.
- Missing shoulders and arm segments.
- Unnatural gestures.
- Static bodies.
- Incorrect joint movement.
- Poor character visibility.
- Incorrect object interaction.
- Repetitive movement.
- Inconsistent character design.
- Other visual and technical defects covered by this master prompt.

Correct the underlying causes rather than merely hiding the visible defects.

Reconstruct defective character models and animation systems wherever necessary.

Preserve the existing video's:

- Original storyline.
- Original audio.
- Original characters.
- Original character identities.
- Original emotional context.
- Original sequence of events.
- Original duration, unless adjustment is necessary for synchronization.
- Original aspect ratio.
- Original resolution or better.

Regenerate the complete corrected video.

Do not return only an explanation, a correction plan, sample frames, or a short demonstration.

Use the existing project and materials already available in the conversation or workspace. Do not require an additional reference video unless an essential source asset is genuinely unavailable.

## 22. Final Deliverables

Provide:

1. The complete corrected and regenerated video.
2. Updated and runnable animation source code.
3. Reusable character models or animation rigs.
4. All required graphical assets.
5. A concise summary of the corrections.
6. The verified quality assurance checklist.
7. Instructions for rendering or exporting the animation again.

If direct video rendering or visual inspection is unavailable in your environment, clearly explain the limitation and provide the most complete runnable implementation possible.

Do not fabricate rendered outputs, completed tests, or verification results.

## 23. Permanent Project Instructions

Save these universal animation requirements in a project instruction file named:

UNIVERSAL_ANIMATION_QUALITY_STANDARDS.md

Use this file as the permanent animation production standard for this project.

Whenever generating a new video, modifying an existing video, or regenerating an animation, consult and follow these requirements.

If persistent project storage is unavailable, include the complete standards file in the delivered project.

These requirements apply to every storyline, every character, every environment, and every future animation.

## FINAL EXECUTION COMMAND

Apply all the instructions above immediately.

First, correct and regenerate the animation video you most recently created for me.

Then, adopt these standards for every future animation video in this project.

Do not repeat the previously defective animation approach.

Do not simply explain what should be improved. Implement the improvements.

The final result must feature complete human characters, anatomically connected body parts, smooth and coordinated movements, natural gestures, expressive character acting, believable object interactions, consistent visual design, and meaningful visual storytelling.

The finished video must look like a properly constructed 2D animated cartoon, not a collection of moving stickers or disconnected graphical elements.

Prioritize visual correctness, character integrity, and natural animation throughout the entire production process.
