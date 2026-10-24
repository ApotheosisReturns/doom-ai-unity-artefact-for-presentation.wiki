# Sprint 3 - Advanced AI and Boss Systems

## Duration

Weeks 5–6

---

## Sprint Goal

The objective of Sprint 3 was to expand enemy behaviour beyond standard combat interactions and develop more specialised AI systems. The focus shifted toward advanced enemy archetypes, enemy variation, boss design, and gameplay balancing.

This sprint represented the final stage of gameplay development and introduced the most unique behaviours within the prototype.

---

## Research Undertaken

Research focused on advanced enemy behaviours present in classic DOOM.

Areas investigated included:

- Lost Soul behaviour
- Charging enemy mechanics
- Boss encounter design
- Baron of Hell combat behaviour
- Enemy variation systems
- Enemy balancing principles
- AI state design

Research indicated that many DOOM enemies relied on simple systems combined with unique behaviours to create gameplay variety.

---

## Design Decisions

Several design decisions guided development.

### Variation Through Existing Systems

Rather than continually creating entirely new AI systems, enemy variants would reuse and modify existing behaviour.

Examples included:

- Fast Lost Soul
- Tank Lost Soul
- Elite Imp

This approach improved scalability and reduced code duplication.

### Boss Phase Design

The boss would feature multiple difficulty states rather than a single static behaviour.

This would:

- Increase encounter depth
- Improve gameplay variety
- Demonstrate advanced state-based AI

---

## Systems Developed

### Lost Soul Charger

Implemented a charge-based enemy inspired by the classic DOOM Lost Soul.

Features:

- Flying movement
- Charge attacks
- Recovery states
- Collision damage
- State transitions

This enemy introduced a completely new attack style compared with previous enemies.

---

### Fast Lost Soul

Created a lightweight variation of the Lost Soul.

Characteristics:

- Reduced health
- Increased movement speed
- Increased aggression

The goal was to pressure the player through speed.

---

### Tank Lost Soul

Created a defensive variation.

Characteristics:

- Increased health
- Lower speed
- Higher survivability

This variant required more player focus to eliminate.

---

### Elite Imp

Created an enhanced ranged enemy.

Features:

- Improved durability
- Enhanced combat presence
- Increased encounter difficulty

This demonstrated how enemy variation can be achieved without entirely new systems.

---

### Baron Boss

Implemented the project's primary boss encounter.

Features:

- Large health pool
- Projectile attacks
- Detection system
- Combat phases
- Enrage state

The Baron Boss serves as the final combat challenge within the prototype.

---

### Boss Enrage Phase

Implemented a secondary behaviour phase activated at low health.

Features:

- Faster movement
- Increased attack frequency
- Increased difficulty

This introduced dynamic encounter escalation.

---

### Gameplay Balancing

Conducted testing and balancing across all enemy archetypes.

Areas adjusted:

- Health values
- Damage values
- Attack cooldowns
- Chase speeds
- Projectile timings

Balancing aimed to ensure enemy variety while maintaining fairness.

---

## Challenges Encountered

### Lost Soul Charge Behaviour

The charger enemy initially failed to consistently damage the player during repeated charge attacks.

Solution:

- Revised collision handling.
- Refined trigger interactions.
- Improved charge state transitions.

---

### Boss State Management

The Baron Boss required multiple behaviour states that interacted with health thresholds.

Solution:

- Added clear state transitions.
- Created dedicated enrage logic.
- Improved cooldown management.

---

### Enemy Variant Balancing

Enemy variants often felt either too weak or too similar to existing enemies.

Solution:

- Adjusted movement speed.
- Modified health values.
- Tuned attack performance independently.

---

## Learning Outcomes

This sprint improved my understanding of:

- Advanced finite state machines
- Boss design
- Enemy balancing
- Collision-driven attacks
- State-based combat systems
- Gameplay iteration
- Variant-based development

---

## Sprint Reflection

Sprint 3 successfully expanded the prototype beyond standard enemy interactions and introduced more specialised gameplay systems. Enemy variants, charger behaviour, and boss mechanics added considerable gameplay depth without requiring entirely separate architectures.

The use of reusable systems proved highly effective and demonstrated the benefits of modular game development. By the completion of Sprint 3, the prototype contained a diverse range of enemy archetypes inspired by classic DOOM while maintaining a manageable and scalable codebase.

---

## Sprint Demonstration Video

**Video Link:** (https://www.youtube.com/watch?v=j83xvV83Cuc)

### Features Demonstrated

- Lost Soul Charger
- Fast Lost Soul
- Tank Lost Soul
- Elite Imp
- Baron Boss
- Boss phase transitions
- Gameplay balancing

### Development Evidence

This recording demonstrates the implementation of advanced enemy archetypes, reusable AI systems, specialised attack behaviours, and boss mechanics developed during the final sprint.