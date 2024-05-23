<details>
  <summary><b>About this Section</summary>

[ℹ](https://apps.timwhitlock.info/emoji/tables/unicode#emoji-modal) In a 2D computer game, an AI system that focuses on controlling NPCs (Non-Player Characters) and enemy AI plays a crucial role in creating an engaging and dynamic gameplay experience. Here's an in-depth look at its purposes and integration:

### Purposes of NPC and Enemy AI in Games

1. **Behavioral Complexity**: AI controls NPCs and enemies, giving them complex behaviors beyond basic scripted actions. This includes patrolling, engaging in combat, responding to player actions, and interacting with the environment.
2. **Dynamic Interaction**: The AI allows NPCs and enemies to interact dynamically with players and each other, creating unique and unpredictable gameplay experiences.
3. **Strategic Gameplay**: Enemies controlled by AI can analyze the player's actions and adapt their strategies, making the gameplay more challenging and strategic.
4. **Realism and Immersion**: Sophisticated AI contributes to the realism of the game world, making NPCs and enemies behave in a way that's believable and consistent with the game's setting.
5. **Narrative Integration**: AI-driven characters can play a role in the game's narrative, reacting to story events and contributing to the plot progression.

### Integration with the Game System

Integration of such AI systems typically involves several components:

1. **AI Framework**: The core AI logic is built into a framework that defines basic behaviors, decision-making processes, and reaction patterns. This framework is often modular, allowing for different behaviors to be plugged in or modified based on specific needs.
2. **Game Engine Integration**: AI systems are integrated with the game engine, allowing them to utilize the engine's capabilities for physics, animation, and rendering. For example, AI packages in Bethesda's Creation Engine are integrated to manage NPC behaviors within the game world.
3. **Scripting and AI Tools**: Game designers use scripting languages and AI tools provided by the game engine to customize and control AI behaviors. These tools allow for the tweaking of AI without altering the core code.
4. **Data-Driven AI**: AI behaviors can be data-driven, meaning they are defined and modified using external data files rather than hard-coded. This approach allows for easier updates and modifications.

### Modular Integration Advice

1. **Component-Based Design**: Design AI systems as a collection of independent components (e.g., navigation, perception, decision-making). This modular approach allows for easier maintenance and updates.
2. **Use of AI Middleware**: Consider using AI middleware solutions that can be integrated into your game engine. Middleware can provide sophisticated AI capabilities without the need for building everything from scratch.
3. **Data Abstraction**: Separate the AI decision logic from the game data. This allows AI decisions to be made based on abstracted data, making the AI system more adaptable to different scenarios.
4. **Scalable Complexity**: Design AI systems to be scalable in complexity. Simple behaviors can be used for less critical NPCs, while more complex and resource-intensive AI can be reserved for key characters or enemies.
5. **Customization Tools**: Provide tools or interfaces for designers to customize AI behaviors. This allows for fine-tuning and adjustments without diving into the core AI code.
6. **Event-Driven Architecture**: Utilize an event-driven architecture where AI reacts to game events (player actions, environmental changes, etc.). This keeps AI responsive and integrated with the game world.
7. **Performance Considerations**: Ensure the AI system is optimized for performance, especially important in multiplayer games where server resources are shared among multiple players.

By following these guidelines, AI systems can be effectively integrated into a game in a way that enhances the gameplay experience, maintains high performance, and allows for future expansions or modifications.

</details>

## Functional Requirements
- **Needs-based AI**
    - Allow NPCs to make choices based on their needs and desires. For instance, an NPC might seek food when hungry or a place to rest when tired.
- **Daily Routines and Schedules**
    - Allow NPCs to follow daily routines, such as waking up, going to work, eating, interacting with others, and sleeping. These routines can be interrupted by player interactions, specific game events, or AI events that have a higher priority.
- **Behavioral Decision Making**
    - Use decision/behavior trees to determine NPC AI actions. These decision-making processes consider factors like personality, current situation, and player actions, leading to varied and context-specific behaviors.
- **Quest-Responsive Behavior**
    - Allow for NPCs to exhibit different behaviors based on the player's progression in quests or storylines, affecting their disposition towards the player or other game elements.
- **Environmental Interaction**
    - Design NPCs AI to interact with the game world, like using items, picking up objects, and navigating around obstacles using pathfinding algorithms.
- **Dynamic Reactions**
    - Allow NPCs to react to the player's actions and changes in the game environment, such as player-committed actions, political changes, or environmental conditions like weather.
- **Complex Dialogue System**
    - Include a comprehensive dialogue system, enabling NPCs to have detailed conversations with the player and each other, influenced by their knowledge, relationship status, and ongoing events in the game.
- **Faction and Relationship Dynamics**
    - Have NPCs belong to various factions and have relationships with each other, influencing their behavior and interactions, like determining friendliness or hostility.
- **Scripted Behaviors for Specific Events**
    - Allow for certain NPC behaviors to be specifically scripted for particular events or narrative moments, temporarily overriding their standard AI routines.
- **Modular and Extendable Design**
    - Design the AI system to be modular, allowing developers to add new behaviors or modify existing ones easily, enhancing the game's interactivity and depth.

## Behaviour Tree AI Diagram

- Example
<img width="966" alt="image" src="https://github.com/syddyd/Tree-Platformer/assets/159822361/9c6a68d8-cb4e-4fac-8fb3-90efba12aa5b">

