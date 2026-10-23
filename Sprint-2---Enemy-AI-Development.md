# Sprint 2 - Enemy AI Development

## Duration

Weeks 3–4

---

## Sprint Goal

The objective of Sprint 2 was to transition from foundational gameplay systems into enemy artificial intelligence development. This sprint focused on designing and implementing a variety of enemy behaviours inspired by classic DOOM monsters while creating reusable combat and damage systems that could be expanded later in the project.

---

## Research Undertaken

Before implementation began, research was conducted into how enemy behaviour was handled within the original DOOM games.

Areas investigated included:

- Finite State Machine (FSM) design
- Enemy detection systems
- DOOM melee enemy behaviour
- Ranged projectile attacks
- Flying enemy movement
- Pain Elemental spawning mechanics
- Damage feedback techniques used in FPS games
- Projectile-based combat systems

Research revealed that DOOM enemies relied heavily on simple state-based logic rather than complex modern pathfinding systems. This simplicity influenced the design decisions made throughout development.

---

## Design Decisions

A modular architecture was selected to ensure new enemy types could share existing systems.

Key design decisions included:

- Using reusable finite state machine logic.
- Keeping enemy movement simple and responsive.
- Separating projectile behaviour into a reusable system.
- Creating standalone feedback systems (flash and flinch).
- Designing spawning systems that could support future enemy types.

This approach reduced duplicated code and improved scalability.

---

## Systems Developed

### Enemy AI Finite State Machine

Implemented the core EnemyAI system.

States included:

- Idle
- Chase
- Attack
- Pain
- Dead

Enemies transition between states based on:

- Distance to player
- Line of sight
- Damage received
- Attack range

This system became the foundation for all standard enemy behaviours.

---

### Melee Enemy

Created the first enemy archetype.

Features:

- Detection of player presence
- Chase behaviour
- Melee attack behaviour
- Health system integration
- Death state handling

This enemy served as the baseline AI implementation.

---

### Projectile System

Developed a reusable projectile framework supporting:

- Projectile movement
- Collision detection
- Damage application
- Automatic destruction after a set lifetime

This system would later be reused by ranged enemies, flying enemies, and boss encounters.

---

### Ranged Enemy

Implemented a ranged attacker inspired by classic DOOM Imps.

Features:

- Projectile spawning
- Attack cooldowns
- Fire point positioning
- Player targeting

This introduced new combat variety compared with melee-only enemies.

---

### Flying Enemy

Implemented a flying enemy inspired by the DOOM Cacodemon.

Features:

- Hovering movement
- Floating navigation
- Projectile attacks
- Player detection
- Combat behaviour

Additional work was required to prevent enemies from activating immediately when spawned.

A detection range system was introduced to improve behaviour.

---

### Damage Feedback Systems

Implemented two systems to improve combat feel.

#### EnemyFlashRed

Provides visual feedback when enemies receive damage by temporarily changing their colour.

#### EnemyFlinch

Introduces a temporary "pain state" where enemy actions are interrupted after being hit.

This behaviour closely resembles the classic DOOM pain reaction mechanic.

---

### Hit Marker System

Implemented a hit confirmation system which provides immediate visual feedback when an enemy is successfully damaged.

This improved combat readability and player feedback.

---

### Pain Elemental

Implemented a Pain Elemental enemy inspired by classic DOOM.

Features:

- Flying movement
- Detection behaviour
- Summoning attacks
- Spawn management

Unlike previous enemies, the Pain Elemental attacks indirectly through spawning Lost Souls.

---

### Pain Elemental Spawner System

Created the PainElementalSpawner system.

Features:

- Lost Soul spawning
- Spawn cooldowns
- Maximum active spawn limits
- Player range detection

This introduced inter-enemy relationships and significantly increased gameplay complexity.

---

### Lost Soul Tracking System

Implemented the LostSoulTracker system.

Features:

- Tracks spawned Lost Souls
- Communicates with Pain Elemental
- Updates active spawn counts when Lost Souls die

This ensured spawn limits remained accurate throughout gameplay.

---

## Challenges Encountered

### Projectile Development

Creating reusable projectile behaviour required additional testing to ensure it worked consistently across multiple enemy types.

Solution:

- Developed a standalone Projectile script.
- Reused it across ranged and flying enemies.

---

### Child Collider Damage Detection

Damage detection initially failed on some enemy prefabs because colliders were attached to child objects.

Solution:

- Replaced GetComponent() calls with GetComponentInParent() where appropriate.

This improved compatibility across enemy hierarchies.

---

### Flying Enemy Activation

Flying enemies immediately chased the player on spawn.

Solution:

- Added configurable detection ranges.
- Implemented activation logic before chasing behaviour begins.

---

## Learning Outcomes

This sprint significantly improved my understanding of:

- Finite State Machines
- AI state transitions
- Projectile systems
- Flying movement systems
- Combat feedback design
- Object-oriented programming
- Component-based architecture in Unity

---

## Sprint Reflection

Sprint 2 represented the most significant expansion of gameplay functionality within the project. Enemy behaviours evolved from a single melee implementation into a collection of specialised enemy archetypes including ranged attackers, flying enemies, and spawning enemies.

The successful implementation of the Pain Elemental and Lost Soul spawning systems demonstrated how multiple AI agents can interact within a shared gameplay system. The modular architecture adopted during this sprint also provided a strong foundation for the advanced enemy and boss systems developed during Sprint 3.

---

## Sprint Demonstration Video

**Video Link:** (https://youtu.be/LM8X37lRtkQ)

### Features Demonstrated

- Enemy AI finite state machine
- Melee enemy behaviour
- Ranged enemy attacks
- Projectile system
- Flying enemy movement
- Hit marker functionality
- Enemy flash feedback
- Enemy flinch behaviour
- Pain Elemental spawning
- Lost Soul management

### Development Evidence

This recording demonstrates the successful implementation of multiple enemy archetypes, combat feedback systems, projectile combat, and enemy spawning behaviour inspired by classic DOOM designs.