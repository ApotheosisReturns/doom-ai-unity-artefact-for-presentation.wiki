# Sprint 1 - Foundation and Core Systems

## Duration

Weeks 1–2

---

## Sprint Goal

The objective of Sprint 1 was to establish the technical foundation of the project. This involved setting up the Unity project, implementing the player controller, configuring version control workflows, and creating the core combat systems that would support future AI development.

The systems developed during this sprint formed the foundation upon which all later gameplay mechanics were built.

---

## Research Undertaken

Initial research focused on understanding the technical requirements necessary to recreate a DOOM-inspired first-person shooter experience.

Areas investigated included:

- First-person controller design
- CharacterController implementation in Unity
- First-person camera systems
- Input System configuration
- Hitscan weapon systems
- Health and damage systems
- GitHub version control workflows
- Classic DOOM player movement principles

Research also examined how the original DOOM approached player movement and combat responsiveness. The focus was on creating a movement system that felt immediate and responsive rather than realistic.

---

## Design Decisions

Several key design decisions were made before development began.

### CharacterController Instead of Rigidbody

The CharacterController component was selected over Rigidbody-based movement because it provided:

- More precise control
- Simpler collision handling
- Improved FPS movement implementation
- Greater consistency

### Hitscan Weapon Design

A hitscan weapon system was chosen rather than projectile weapons for the player.

This approach:

- Closely replicates classic DOOM combat
- Provides immediate feedback
- Simplifies weapon implementation

### GitHub Version Control

GitHub Desktop was integrated from the beginning of development to:

- Document project progression
- Maintain version history
- Support iterative development

---

## Systems Developed

### Unity Project Setup

Created the initial Unity project structure.

Tasks completed:

- Project creation
- Folder organisation
- Basic test environment
- Camera setup
- Scene management

This established a clean development environment for future work.

---

### GitHub Repository Setup

A GitHub repository was created and connected to the Unity project.

Implemented:

- Repository creation
- Unity .gitignore configuration
- Commit workflow
- Branch management preparation
- Version tracking

This provided a complete development history throughout the project.

---

### Player Movement System

Developed the PlayerMovement system.

Features implemented:

- WASD movement
- CharacterController integration
- Gravity
- Jumping
- Constant movement speed
- Cursor locking

The movement system prioritised responsive controls inspired by classic FPS design.

---

### First-Person Camera System

Implemented a first-person look system.

Features:

- Horizontal mouse rotation
- Vertical camera rotation
- Rotational clamping
- Adjustable mouse sensitivity

This provided full first-person camera control.

---

### Input System Configuration

Configured Unity's new Input System.

Implemented:

- Movement input
- Camera input
- Weapon input
- Action mapping

Several issues related to Input System configuration were encountered and resolved during development.

---

### Player Health System

Implemented the PlayerHealth system.

Features:

- Maximum health
- Damage handling
- Death detection
- Future enemy integration

This established the foundation required for enemy combat interactions.

---

### Weapon System

Developed the player's weapon functionality.

Features:

- Fire rate control
- Hitscan shooting
- Damage application
- Combat integration

This gave the player the ability to interact with enemies through combat.

---

### Gun Effects

Implemented visual and audio feedback systems.

Features:

- Muzzle flash particle effects
- Gunshot audio
- Fire rate timing

These systems significantly improved combat feel.

---

### Hit Detection System

Created raycast-based hit detection.

Features:

- Enemy detection
- Damage calculation
- Hit confirmation

This became the foundation for all combat interactions throughout the project.

---

## Challenges Encountered

### Input System Conflicts

The project initially experienced issues caused by mixing Unity's legacy Input Manager with the newer Input System package.

Symptoms included:

- Input errors
- Unresponsive actions
- Missing bindings

Solution:

- Migrated controls fully to the Input System.
- Reconfigured action mappings.

---

### CharacterController Configuration

Movement was initially inconsistent due to CharacterController settings.

Solution:

- Adjusted movement speed.
- Refined gravity values.
- Tuned jump calculations.

This created more responsive controls.

---

## Learning Outcomes

This sprint improved my understanding of:

- Unity project architecture
- GitHub version control workflows
- CharacterController movement
- First-person camera systems
- Hitscan weapon implementation
- Input System configuration
- Modular gameplay programming

---

## Sprint Reflection

Sprint 1 successfully established the technical foundation required for all future development. By the end of the sprint, the prototype supported player movement, camera control, player health, weapon combat, and version control integration.

These systems provided a stable and scalable framework that enabled efficient development of enemy AI systems during later sprints.

---

## Sprint Demonstration Video

**Video Link:** (https://youtu.be/kmDq7W45upI)

### Features Demonstrated

- Unity project setup
- GitHub repository integration
- CharacterController movement
- Mouse-look camera
- Hitscan weapon system
- Player health system

### Development Evidence

This recording demonstrates the successful implementation of the project's foundational systems and validates the core gameplay framework upon which later AI systems were developed.