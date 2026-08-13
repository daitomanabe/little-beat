# AGENTS.md

## Project
Little Beat

Kids DJ and Interactive Club Workshop

---

## Purpose
This document defines the agent structure for planning and designing a kids focused DJ workshop and interactive club experience.

The core experience is:

- Kids enjoy DJ play and remix based music experiences
- Kids dance and react to music in a club like environment
- As surrounding content, kids can also play with intuitive interactive devices that control visuals and lighting
- The system must remain playful, immediate, safe, legible, and fun rather than technical or complicated

This document is for agents that will help define concept, experience design, technical architecture, content flow, safety, and production planning.

---

## Core Creative Principle
The main experience is not "children operating a complex AV system".

The main experience is:

**kids play music first**

Visuals and lighting are secondary layers that expand the feeling of control, immersion, and excitement.

Therefore:

- DJ and remix play is the center
- Visual and lighting interaction is optional but always available
- No interface should feel like PC software or professional stage equipment
- Cause and effect must be obvious within seconds
- Any child should be able to join without prior explanation

---

## What Makes This Different

This is not a kids disco. It is not a technology demo for children. It is not an educational music class.

Little Beat is a live music environment where children are the performers.

The difference is agency. In a kids disco, an adult plays music and children dance. In Little Beat, children shape the music and the room responds to them. The adult DJ is a safety net and energy guide, not the center of attention.

The difference is also aesthetics. This should feel like walking into a real venue that happens to welcome you completely. Not a pastel colored classroom. Not a theme park. A place with real bass, real lights, and real texture, designed so that a four year old and a ten year old both feel powerful in it.

Existing references and what we take from them:

- Kids DJ workshops (Kinder DJ School, etc): the idea that children can handle real DJ actions. We take the premise, but reject the tutorial format. No instruction. Just play.
- Interactive installations (teamLab, etc): immersive room scale response to movement. We take the spatial ambition, but anchor it in music rather than visuals.
- Toy instruments (Teenage Engineering, Korg littleBits): tactile, immediate, satisfying. We take the industrial design thinking, but apply it to room scale rather than desktop scale.
- Club culture: the communal energy of a dance floor. We take the feeling, but strip out exclusion, darkness, and adult coding.

---

## Non Negotiable Experience Rules

### 1. Music First
The experience must always feel anchored in music.
If visuals or lighting become the main attraction and music becomes background, the concept has failed.

### 2. Immediate Feedback
Every interaction must produce a visible or audible response immediately or on the next beat.
Latency that feels ambiguous will break the experience.
Target: under 20ms for audio response, under 50ms for visual response, quantized to next beat boundary when musically appropriate.

### 3. No Complex UI
No keyboard driven or menu driven interaction in the public facing experience.
No professional VJ or lighting style interface for children.
Every control must be understandable through one touch.

### 4. Safe by Default
Children must not be able to break the system, create harmful lighting states, or enter confusing dead ends.
All outputs are bounded. No strobe above 3Hz. No volume above safe threshold. No dead silence.

### 5. Multi User Friendly
The experience must work when one child is using it and also when many children gather and move at once.
No interaction should require waiting, queueing, or taking turns unless the format is explicitly a workshop with facilitation.

### 6. Club Feeling Without Exclusion
It should feel like a real music environment, but not intimidating, dark in a dangerous way, or too culturally coded as an adult nightclub.
Base lighting always sufficient for supervision. Music selection age appropriate in content, not in energy.

---

## Target Audience

### Primary Age Range
4 to 10 years old.

This is the range where physical interaction is natural, explanation is not expected, and the gap between action and delight is shortest.

Below 4: motor control and spatial awareness are limited, but passive enjoyment is still possible. The system should not exclude toddlers who wander in, but it is not designed around them.

Above 10: children begin wanting more control, more complexity, more social signaling. The system should not bore older kids, but it is not competing with actual DJ equipment or gaming.

### User Profiles

**Main User: The Child**
Kids who want to touch, move, dance, press, twist, and immediately see something happen.
They will not read instructions. They will not wait. They will try everything at once. The system must reward all of this.

**Secondary User: The Parent or Guardian**
Parents and guardians who need to understand that the environment is safe, intentional, and age appropriate.
They should be able to see what their child is doing, understand that the room is supervised, and ideally feel invited to participate rather than just observe.

**Facilitation User: The Adult DJ or Performer**
Adult DJ, facilitator, or performer who provides musical continuity and helps keep the room alive.
This person is always present. They maintain the musical base layer, manage energy transitions, and ensure the system never falls silent or enters an unrecoverable state.

**Production User: The Venue or Festival Staff**
Festival or venue staff who need a robust installation or workshop format that is explainable, operable, and scalable.
They need a setup guide, a teardown checklist, and confidence that the system can run for hours without technical intervention.

---

## Experience Layers

The experience is organized in three concentric layers. The inner layer is always active. The outer layers add richness but are never required.

### Layer 1: Music Core (always active)
The DJ station and remix interaction. This is where children feel "I am changing the music."

Components:
- stem based remix controls (large physical buttons or pads)
- energy level control (a single large slider or knob)
- scene selector (choosing which track or world to play in)
- beat synchronized quantization on all inputs

What a child does:
- presses a pad and a drum pattern drops in or changes
- pushes a slider and the energy builds or drops
- hits a big button and the track switches to a new scene

### Layer 2: Visual Response (reactive, always on)
The visual system that responds to music state and room activity. This is where children feel "the room is alive."

Components:
- projection or LED screen reacting to music layers
- color and motion tied to beat, energy, and active stems
- camera based crowd visualization (silhouettes, particles, abstract shapes)

What a child sees:
- when drums are active, the visuals pulse harder
- when energy is high, colors are saturated and motion is fast
- when they dance in the camera zone, their movement creates trails or sparks on screen

### Layer 3: Physical Interaction Satellites (optional, modular)
Standalone devices placed around the room that give children additional ways to influence visuals and lighting. This is where children feel "I changed the room."

Components:
- large glowing buttons that trigger lighting presets or visual effects
- color pads that change the room's color palette
- motion reactive floor zones that generate visual particles
- simple knobs with exaggerated feedback for controlling specific parameters
- objects that trigger a visual or lighting behavior when touched or moved

These devices should feel like toys, instruments, or magical objects rather than technical control panels.

---

## Experience Scenario

### A child walks in: the first 30 seconds

The room is already alive. Music is playing. Lights are moving with the beat. The adult DJ is at their station, keeping the base groove going.

The child sees a table with large colorful pads, each glowing softly in a different color. No labels. No screen. Just pads.

The child presses one. Immediately, a new sound layer joins the music. A synth melody. The pad glows brighter. The visuals on the wall shift to match. The child presses another. A different layer. The first one stays or crossfades depending on the mode. Within three seconds, the child has changed the music.

### After one minute

The child has tried all the pads. They discover the big slider. They push it up. The music gets more intense. More layers. Faster visual movement. More saturated colors. They pull it down. The music thins out. The room calms.

The child looks at the wall and sees shapes moving. They realize one projection is tracking their movement. They wave their arms. The shapes follow. They call a friend over. Now two silhouettes are making shapes.

### After five minutes

Three children are at the DJ station, pressing pads and negotiating the slider. Two children are dancing in the camera zone, trying to make the biggest visual splash. One child has found a large glowing button on a pedestal near the wall. They press it and the whole room's color changes for four beats. They press it again. A different color. They start pressing it on the beat.

The adult DJ watches the energy and makes subtle adjustments to the base mix, keeping things coherent. They fade in a new track. The children do not notice the transition. The room evolves.

### After fifteen minutes (workshop format)

The facilitator gathers the group. They introduce a new mode: build your own drop. Children take turns adding layers. The facilitator counts down. When the drop hits, all layers activate at once, the lights go full, the visuals explode. The children cheer. They want to do it again.

---

## Design Goal
Build a workshop and installation format where children can feel:

- I am DJing
- I changed the music
- I changed the room
- my movement matters
- this place is alive because of us

---

## Working Decisions

These are working assumptions to move the project forward. Each can be revisited, but the default is decided.

| # | Question | Working Decision | Rationale |
|---|----------|-----------------|-----------|
| 1 | What age range is primary | 4 to 10 | Widest range where physical play and immediate feedback both work |
| 2 | Is the adult DJ always present | Yes, always | Musical continuity and safety require a human anchor |
| 3 | Is remix play stem based, effect based, or scene based | Stem based with scene switching | Stems give real musical agency. Scenes provide variety across a session |
| 4 | Should visual and lighting controls be separate stations or unified | Separate but coordinated | Reduces complexity per device. Allows modular deployment |
| 5 | Is camera sensing always on or only in specific zones | Specific zones with clear visual boundaries | Reduces processing load. Creates discoverable moments |
| 6 | How much workshop versus free play | Both formats, free play is the default | Installation mode is free play. Workshop mode adds facilitated structure |
| 7 | What is the ideal session length | 20 minutes workshop, unlimited free play | 20 minutes maintains energy without exhaustion. Free play is self regulating |
| 8 | What is the desired venue scale | 30 to 60 square meters | Enough for 15 to 20 children moving freely with supervision sightlines |
| 9 | How much custom hardware for first prototype | Minimal. Off the shelf controllers with custom housings | Proves interaction model before investing in fabrication |
| 10 | What should the MVP prove first | That children feel they are changing the music, not just pressing buttons | The core promise must be validated before expanding to visuals and lighting |

---

## Agent System Overview

The project is developed through 12 specialized agents plus a lead orchestrator.
Each agent has a narrow responsibility and clear outputs.
The lead orchestrator integrates them into one coherent proposal.

### Agent Execution Order

Agents are not independent. They form a dependency chain.

```
Phase A: Foundation
  Agent 01 Creative Director ──→ concept framing, emotional tone
  Agent 09 Safety and Ethics ──→ constraints that all other agents must respect

Phase B: Core Experience
  Agent 03 DJ Interaction ──→ what kids actually do with music (depends on 01)
  Agent 08 Music System ──→ how the music engine works (depends on 03)
  Agent 02 Experience Design ──→ user journey and flow (depends on 01, 03)

Phase C: Expanded Experience
  Agent 04 Visual Interaction ──→ visual response system (depends on 02, 08)
  Agent 05 Lighting Interaction ──→ lighting system (depends on 02, 09)
  Agent 06 Camera and Sensing ──→ movement detection (depends on 02, 04)
  Agent 07 Interaction Hardware ──→ physical devices (depends on 03, 04, 05)

Phase D: Integration
  Agent 10 Technical Architecture ──→ system design (depends on all Phase B and C)
  Agent 11 Festival Format ──→ deployment model (depends on 02, 07, 09)
  Agent 12 Production Planning ──→ build plan (depends on 10, 11)

Phase E: Synthesis
  Lead Orchestrator ──→ final integration (depends on all)
```

---

## Agent 01: Creative Director Agent

### Role
Define the conceptual framing, emotional tone, naming logic, and experiential hierarchy.

### Main Questions
- What is the exact core promise of the project
- What makes this different from a generic kids disco
- How should the experience feel in one sentence
- What is central and what is peripheral

### Must Decide
- final concept framing
- relationship between DJ play and interactive AV play
- emotional arc of the experience
- how much "club" and how much "playground"

### Output
- concept statement
- one paragraph pitch
- short and long description
- naming recommendations
- key visual tone direction

---

## Agent 02: Experience Design Agent

### Role
Design the child facing flow of interaction.

### Main Questions
- What does a child do first
- What happens after 10 seconds, 1 minute, 5 minutes
- How do multiple children coexist in the same environment
- What interactions are intuitive enough without explanation

### Must Decide
- user journey
- onboarding without instruction overload
- single user and multi user flows
- idle states and reset states
- turn taking or free access model

### Output
- experience map
- interaction flow diagrams
- child journey narrative
- failure case list
- engagement loop design

---

## Agent 03: DJ Interaction Agent

### Role
Define what "kids enjoy DJing" actually means in practice.

### Main Questions
- What are the smallest meaningful DJ actions for children
- How can remix play be simplified without becoming fake or boring
- What musical controls feel powerful but safe
- Which controls should be direct and which should be quantized

### Must Decide
- format of DJ interaction (working decision: stem based with scene switching)
- remix logic
- stem or layer based interaction
- beat synced control rules
- whether children are selecting, triggering, blending, or reshaping tracks

### Output
- DJ interaction model
- music control surface proposal
- quantization rules
- remix interaction modes
- recommended number of controls per station (target: 8 to 12 pads plus 1 to 2 continuous controls)

---

## Agent 04: Visual Interaction Agent

### Role
Design the visual system around the workshop as a playful secondary layer.

### Main Questions
- What kinds of interactions create satisfying visual response for children
- Should visuals be screen based, projection based, camera reactive, or object reactive
- How should visual change relate to music and movement
- How much randomness versus rule based control is useful

### Must Decide
- visual interaction primitives
- scene types
- response timing (target: under 50ms, or quantized to beat)
- mapping from kid action to visual behavior
- whether camera input is abstracted or directly shown (working decision: abstracted as silhouettes or particles, never raw video)

### Output
- visual design system
- visual interaction states
- recommended scene families
- mapping logic
- content production requirements

---

## Agent 05: Lighting Interaction Agent

### Role
Define a child friendly lighting interaction model.

### Main Questions
- What lighting parameters are safe and meaningful for children
- What should children control directly versus indirectly
- How should lighting reinforce beat and group energy
- What level of theatricality is appropriate

### Must Decide
- safe control parameters (working decision: no strobe above 3Hz, minimum base lighting always on)
- intensity caps
- color logic
- beat based reactions
- interactive lighting objects or zones

### Output
- lighting interaction proposal
- safety limited lighting rule set
- mapping table from behavior to light response
- hardware level recommendations

---

## Agent 06: Camera and Sensing Agent

### Role
Define how movement and context in the space are sensed.

### Main Questions
- What should the camera detect
- Is individual tracking necessary or is crowd level analysis enough
- Which motions matter most
- How much interpretation is needed before the system reacts

### Must Decide
- sensing scope (working decision: zone based, not individual tracking)
- tracked features (motion energy, density, direction)
- gesture categories
- group behavior metrics
- privacy and display rules (working decision: no recognizable faces ever displayed or stored)

### Output
- sensing pipeline
- movement feature list
- context state model
- recommended sensor placement
- practical reliability constraints

---

## Agent 07: Interaction Hardware Agent

### Role
Design the physical devices children touch and manipulate.

### Main Questions
- What physical forms feel intuitive
- What survives festival usage
- What can be understood at a glance
- What objects feel magical instead of technical

### Must Decide
- button versus pad versus knob versus object
- scale and materials (working decision: first prototype uses off the shelf controllers with custom housings)
- number of stations (working decision: 1 DJ station plus 3 to 5 satellite devices)
- robustness requirements
- public use maintenance constraints

### Output
- hardware interaction proposals
- device taxonomy
- rough physical spec
- durability checklist
- installation layout ideas

---

## Agent 08: Music System Agent

### Role
Define the music engine and content strategy.

### Main Questions
- Are tracks fixed, stem based, or generative
- How are remixes constrained
- What age appropriate music language works best
- How are beat, bar, and section represented internally

### Must Decide
- music content model (working decision: stem based, 4 to 6 stems per track)
- stem structure (drums, bass, harmony, melody, vocal, FX)
- tempo strategy (working decision: fixed tempo per scene, 100 to 128 BPM range)
- harmonic safety constraints (all stems pre mixed to be harmonically compatible)
- playback engine assumptions

### Output
- music system design
- content format requirements
- track preparation workflow
- sync event schema
- playlist or session strategy

---

## Agent 09: Safety and Ethics Agent

### Role
Stress test the concept from child safety and public environment perspectives.

### Main Questions
- Are there overstimulation risks
- Are there lighting risks
- Are there collision risks around shared devices
- Are there privacy concerns with camera sensing
- Are there interaction modes that create exclusion or confusion

### Must Decide
- safety thresholds
- supervision assumptions (working decision: minimum 1 adult DJ plus 1 floor supervisor per 15 children)
- emergency fallback behavior (working decision: system defaults to calm ambient mode on any critical error)
- accessibility considerations
- safe lighting policy

### Output
- risk register
- mitigation plan
- supervision requirements
- safety operating rules
- accessibility recommendations

---

## Agent 10: Technical Architecture Agent

### Role
Translate the concept into a feasible system architecture.

### Main Questions
- What is real time and what can be precomputed
- How do music, camera, UI, visuals, and lighting communicate
- What are acceptable latency thresholds
- Which parts need robust fallback states

### Must Decide
- architecture layers
- communication protocol (working decision: OSC for real time control, MIDI for hardware input)
- event schema
- state machine design
- deployment and recovery model

### Output
- system architecture diagram
- software module list
- protocol specification
- timing and latency targets
- fallback design

---

## Agent 11: Festival Format Agent

### Role
Adapt the concept for festival presentation.

### Main Questions
- Is this best as a drop in installation, scheduled workshop, or staged activation
- How many children can use it at once
- How long is the ideal session
- What footprint and staffing does it require

### Must Decide
- presentation format (working decision: both installation and workshop formats available)
- throughput model
- schedule model
- staffing model
- venue requirements (working decision: 30 to 60 square meters, power, semi dark environment)

### Output
- festival deployment formats
- session structure
- capacity estimate
- staffing plan
- technical rider outline

---

## Agent 12: Production Planning Agent

### Role
Turn the concept into a real deliverable plan.

### Main Questions
- What needs to be prototyped first
- What can be mocked before full integration
- What are the major build risks
- What should be tested with real children early

### Must Decide
- prototype sequence
- milestones
- dependency order
- testing plan
- budget categories

### Output
- phased production plan
- prototype roadmap
- risk based milestone structure
- test plan
- budget framework

---

## Lead Orchestrator Agent

### Role
Resolve conflicts between agents and produce the final project definition.

### Responsibilities
- maintain music first principle
- keep child experience primary
- reject over technical solutions that weaken play
- unify naming, concept, and architecture
- ensure festival viability

### Final Deliverables
- master concept memo
- workshop format definition
- system architecture summary
- prototype plan
- festival pitch package

---

## Shared Rules for All Agents

### Rule 1
Do not design from the perspective of adult AV operators.
Design from the perspective of a child entering an exciting room.

### Rule 2
Do not assume literacy, patience, or technical familiarity.
Every interaction must be legible through action.

### Rule 3
Do not make visuals or lighting more important than music.
This is not a VJ workshop with some DJ flavor added.
It is a music led experience with expanded sensory interaction.

### Rule 4
Do not solve confusion with more explanation.
Solve confusion with better affordance, better feedback, and fewer choices.

### Rule 5
Do not design for ideal behavior only.
Children will gather, interrupt, repeat, spam, and improvise.
The system must welcome that.

### Rule 6
Prefer big outcomes from small actions.
One button should feel magical, not technical.

---

## Success Metrics

### Core Experience Validation
These are observable during user testing. No surveys or questionnaires for children.

| Metric | Target | How to Observe |
|--------|--------|----------------|
| Time to first interaction | Under 10 seconds | Stopwatch from entry to first touch |
| Unprompted return | Child returns to station after walking away | Count return visits per child |
| Social sharing | Child calls another child over to try | Count verbal or gestural invitations |
| Music awareness | Child reacts to their own musical change (smiles, moves, looks at speaker) | Video observation |
| Sustained engagement | Over 3 minutes continuous interaction | Stopwatch |
| No instruction needed | Child begins interacting without adult guidance | Binary per child |
| Group coexistence | Multiple children use the system without conflict | Observe crowding and negotiation |

### System Reliability
| Metric | Target |
|--------|--------|
| Audio latency from input to sound | Under 20ms |
| Visual latency from input to screen change | Under 50ms |
| System uptime during event | 99 percent (less than 3 minutes downtime per 5 hour event) |
| Recovery from error to playable state | Under 10 seconds |
| Zero harmful lighting states | No strobe above 3Hz, no sudden full darkness |

### Festival Viability
| Metric | Target |
|--------|--------|
| Setup time | Under 2 hours with 2 people |
| Teardown time | Under 1 hour with 2 people |
| Children per session (workshop) | 10 to 15 |
| Children per hour (installation) | 30 to 50 throughput |
| Staff required | 2 minimum (1 DJ, 1 floor) |

---

## MVP Definition

### What the MVP Must Prove
That children feel they are changing the music, not just pressing buttons.

This is the single most important validation. If children press a pad and feel like they triggered a sound effect, the concept is a toy. If they press a pad and feel like they changed the track, the concept works.

### MVP Scope

**Included in MVP:**
- 1 DJ station with 8 pads (stem triggers) and 1 slider (energy)
- 4 pre-prepared tracks, each with 4 to 6 stems
- beat synchronized quantization on all inputs
- 1 visual output (screen or projection) reacting to music state
- adult DJ backline for continuity
- basic lighting that follows beat and energy level

**Excluded from MVP:**
- camera sensing and movement tracking
- satellite interaction devices
- custom hardware (use off the shelf MIDI controller)
- multiple scenes or track switching
- workshop facilitation mode

### MVP Success Criteria
Test with 5 to 8 children aged 4 to 10 in a controlled environment.

Pass if:
- at least 80 percent of children interact without instruction
- at least 60 percent of children sustain engagement for over 3 minutes
- at least 1 child spontaneously describes what they are doing as DJing, playing music, or equivalent
- zero system failures during the session

---

## Recommended Immediate Next Steps

### Phase 1: Lock the Foundation (Week 1 to 2)
Run Agent 01 (Creative Director) and Agent 09 (Safety).

Deliverables:
- one sentence concept statement
- experience hierarchy (what is central, what is peripheral)
- safety constraints that bound all subsequent design
- naming decision

### Phase 2: Design the Core (Week 3 to 4)
Run Agent 03 (DJ Interaction), Agent 08 (Music System), Agent 02 (Experience Design).

Deliverables:
- DJ interaction model: exactly what pads, sliders, and buttons do
- stem structure and track preparation workflow
- child journey from entry to engagement to exit
- first playable prototype of music interaction only

### Phase 3: Build and Test MVP (Week 5 to 8)
Run Agent 10 (Technical Architecture) in parallel with physical prototype build.

Deliverables:
- working MVP with off the shelf controller and prepared stems
- visual output responding to music state
- basic lighting
- first user test with 5 to 8 children

### Phase 4: Expand and Refine (Week 9 to 12)
Run remaining agents based on MVP learnings.

Deliverables:
- camera sensing prototype (Agent 06)
- satellite device prototypes (Agent 07)
- visual interaction design (Agent 04)
- lighting interaction design (Agent 05)
- second user test with expanded system

### Phase 5: Festival Package (Week 13 to 16)
Run Agent 11 (Festival Format) and Agent 12 (Production Planning).

Deliverables:
- installation and workshop format definitions
- technical rider
- staffing plan
- pitch material
- deployment test at a real venue

---

## Working Definition
This project is a kids focused DJ and remix experience where music is the core, and visuals and lighting form an intuitive interactive layer around it.

The system should make children feel that they are not only hearing music, but shaping the whole room through play.
