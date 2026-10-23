# Developer Journal - DOOM-Inspired AI Prototype

## Project Overview

This project aims to develop a DOOM-inspired first-person shooter prototype in Unity, focusing on the design and implementation of enemy artificial intelligence systems. The project explores how classic DOOM enemies were structured and adapts those concepts into a modern Unity-based implementation. The primary focus is enemy behaviour, state machines, combat systems, and gameplay feedback.



# Sprint 1 (Weeks 1-2)
## Project Planning and Research

### Sprint Goal
Research DOOM enemy design and establish the foundation of the prototype.

### Research Undertaken
The first stage of development focused on researching the technical implementation of enemy behaviours in classic DOOM. Investigation included:

- Finite State Machine (FSM) architectures.
- DOOM enemy behaviour patterns.
- Ranged and melee combat systems.
- Flying enemy mechanics.
- Hitscan weapon systems.
- Unity CharacterController implementation.

Research indicated that classic DOOM enemies relied primarily on simple FSMs rather than advanced pathfinding systems. This made them computationally efficient while still creating engaging gameplay.

### Design Decisions
A modular AI structure was selected to support:

- Melee enemies
- Ranged enemies
- Flying enemies
- Boss enemies
- Enemy spawning systems

This approach would allow new enemy types to reuse existing systems.

### Development Completed

Implemented:

- GitHub Desktop version control setup.
- Unity project structure.
- CharacterController-based player movement system.
- Camera and mouse-look system.
- Player health system.
- Basic game scene for AI testing.

### Learning Outcomes
During this sprint, I improved my understanding of:

- Unity project organisation.
- Git and GitHub version control workflows.
- CharacterController movement systems.
- FPS camera implementation.

### Challenges Encountered
The main challenge was configuring Unity's Input System. Initial scripts used Unity's legacy Input Manager, which conflicted with the newer Input System package. The issue was resolved by updating input handling and debugging PlayerInput configurations.

### Sprint Reflection
The foundational systems were successfully implemented and established a stable platform for enemy AI development.



# Sprint 2 (Weeks 3-4)
## Core Combat and Enemy AI

### Sprint Goal
Develop the game's basic combat systems and first enemy type.

### Development Completed

#### Weapon System
Implemented a DOOM-inspired hitscan weapon system featuring:

- Instant attack detection using raycasts.
- Weapon fire cooldowns.
- Muzzle flash effects.
- Gunshot audio effects.
- Enemy hit detection.

#### Enemy AI System
Implemented the EnemyAI finite state machine consisting of:

- Idle State
- Chase State
- Attack State
- Pain State
- Dead State

Enemies transition between states based on:

- Distance to player.
- Line of sight.
- Combat events.

#### Health and Damage
Created a shared damage system supporting:

- Player damage.
- Enemy damage.
- Death handling.
- State transitions after damage.

### Learning Outcomes
This sprint strengthened my understanding of:

- Finite State Machines.
- State transitions.
- Raycast-based combat systems.
- Modular gameplay architecture.

### Challenges Encountered
Enemy detection initially failed when colliders were attached to child objects. This was solved by using:

GetComponentInParent()

instead of:

GetComponent()

allowing damage and hit detection to function consistently.

### Sprint Reflection
This sprint established the foundational AI architecture used throughout the remainder of the project.



# Sprint 3 (Weeks 5-6)
## Enemy Variants and Combat Expansion

### Sprint Goal
Increase gameplay variety by introducing new enemy behaviours.

### Development Completed

#### Ranged Enemy
Implemented a projectile-based enemy featuring:

- Player detection.
- Attack cooldowns.
- FirePoint projectile spawning.
- Projectile trajectory calculations.

#### Projectile System
Created reusable projectile logic including:

- Movement.
- Lifetime handling.
- Collision detection.
- Damage application.

#### Flying Enemy
Implemented a flying enemy inspired by the DOOM Cacodemon.

Features included:

- Hovering behaviour.
- Floating movement.
- Projectile attacks.
- Detection range system.

### Research Undertaken
Research focused on:

- Flying enemy behaviour in classic DOOM.
- Projectile combat systems.
- Floating movement design.

### Learning Outcomes
I learned how to:

- Develop reusable combat systems.
- Create modular projectile logic.
- Implement enemy-specific movement behaviours.

### Challenges Encountered
Flying enemies initially chased the player immediately on spawn. A detection range system was implemented so enemies remain dormant until the player enters range.

### Sprint Reflection
The addition of ranged and flying enemies significantly expanded gameplay complexity while maintaining code reuse.



# Sprint 4 (Weeks 7-8)
## Advanced Enemy Behaviours

### Sprint Goal
Develop more specialised enemy archetypes.

### Development Completed

#### Damage Feedback Systems
Implemented:

EnemyFlashRed
- Visual damage confirmation.
- Temporary colour changes.

EnemyFlinch
- Temporary interruption of behaviour.
- Simulated DOOM-style pain reactions.

#### Lost Soul Charger
Implemented a specialised enemy with:

- Multiple behavioural states.
- Charge attacks.
- Recovery periods.
- Collision-based damage.

#### Enemy Variants
Created:

- Fast Lost Soul.
- Tank Lost Soul.
- Elite Imp.

These variants demonstrate how gameplay can be expanded without developing entirely new AI systems.

### Learning Outcomes
This sprint improved my understanding of:

- Coroutines.
- Temporary state interruption.
- Behaviour specialisation.
- Reusable AI architectures.

### Challenges Encountered
The Lost Soul charge attack initially failed to damage the player correctly after the first collision. This required extensive debugging of Unity trigger events and collision handling.

### Sprint Reflection
Enemy variety increased substantially while maintaining a manageable codebase.



# Sprint 5 (Weeks 9-10)
## Boss Systems and Enemy Spawning

### Sprint Goal
Implement advanced AI systems and encounter mechanics.

### Development Completed

#### Pain Elemental
Created a summoner enemy capable of:

- Detecting the player.
- Spawning Lost Souls.
- Managing spawn limits.
- Tracking active minions.

Supporting systems included:

- LostSoulTracker
- PainElementalSpawner

#### Baron Boss
Implemented a prototype boss enemy featuring:

- Large health pool.
- Projectile attacks.
- Multiple phases.
- Enrage state.

### Research Undertaken
Research focused on:

- DOOM Pain Elemental mechanics.
- DOOM Baron of Hell behaviour.
- Boss encounter design principles.

### Learning Outcomes
This sprint improved my understanding of:

- Spawn management systems.
- Object lifecycle tracking.
- Boss phase transitions.
- Multi-agent gameplay systems.

### Challenges Encountered
Tracking spawned enemies required creating ownership relationships between the Pain Elemental and its spawned Lost Souls. This was solved using the LostSoulTracker system.

### Sprint Reflection
This sprint introduced the most technically complex AI systems of the project and demonstrated significant growth in gameplay programming skills.

---

# Final Project Reflection

The completed prototype successfully demonstrates a variety of enemy AI architectures inspired by classic DOOM. Systems implemented include:

- Melee AI
- Ranged AI
- Flying AI
- Spawner AI
- Charger AI
- Boss AI
- Health and damage systems
- Projectile systems
- Player controller systems
- Visual feedback systems

The project significantly improved my understanding of AI state machines, gameplay programming, Unity development workflows, and version-controlled game development. The use of GitHub throughout development supported iterative implementation and provided a clear record of progression across each sprint.
