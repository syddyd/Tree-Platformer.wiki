<details>
  <summary><b>About this Section</summary>

[ℹ](https://apps.timwhitlock.info/emoji/tables/unicode#emoji-modal) This part of the design document deals with detailing any player control-related systems in the game. Control systems in game development are the intricate and dynamic frameworks that enable players to interact with and influence the virtual world. These systems serve as the bridge between the player's intentions and the game's response, playing a crucial role in shaping the gaming experience. At the heart of these systems lies the **input mechanism** — how players communicate their actions through devices like keyboards, controllers, or touchscreens. This mechanism is meticulously designed to ensure responsiveness, accuracy, and intuitiveness, allowing players to execute complex maneuvers with ease and precision.

Equally important is the **camera control system**. It determines the player's perspective and how they perceive the game world. A well-designed camera system provides a seamless and immersive experience, effortlessly guiding the player's focus to critical elements while maintaining a clear and coherent view of the action. This system must be adaptable, catering to various gameplay styles and preferences, whether it involves a fixed, first-person, or third-person perspective.

Then there's the **character controller**, the component that translates player inputs into character actions. It is the core of player-character interaction, dictating how characters move, jump, interact with objects, or perform special abilities. The character controller must be fluid and responsive, ensuring that player commands are translated into character actions in a way that feels natural and responsive.

In sum, control systems in game development are not just about translating player input into game actions; they are about creating an intuitive, immersive, and engaging experience that keeps players deeply connected to the game world. As we explore these systems further, we will delve into the nuances of their design and implementation, unraveling the art and science that make them an indispensable part of game development.


        ```mermaid
        graph TD
            L1(Level 1)
            L1 --> L2_1(Level 2 - 1)
            L1 --> L2_2(Level 2 - 2)
            L2_1 --> L3_1(Level 3 - 1)
            L2_1 --> L3_2(Level 3 - 2)
            L2_2 --> L3_3(Level 3 - 3)
            L2_2 --> L3_4(Level 3 - 4)
            L3_1 --> L4_1(Level 4 - 1)
            L3_1 --> L4_2(Level 4 - 2)
            L3_2 --> L4_3(Level 4 - 3)
            L3_2 --> L4_4(Level 4 - 4)
            L3_3 --> L4_5(Level 4 - 5)
            L3_3 --> L4_6(Level 4 - 6)
            L3_4 --> L4_7(Level 4 - 7)
            L3_4 --> L4_8(Level 4 - 8)
        ```
        
</details>

- This diagram shows a simplified flow of how the different control systems interact.

```mermaid
graph TD;
    A[Player Input] -->|Keyboard, Mouse, Gamepad| B[Input System]
    B -->|Translates Input| C[Camera Controller]
    B -->|Sends Events| D[Character Controller]
    C -->|Controls Camera Movement & Perspective| E[Game Camera]
    D -->|Controls Animations| F[Character Animations]
    D -->|Controls Physics| G[Character Physics]
  
```

## Contents (link to pages)
### Input System
### Camera Controller 
### Character Controller 
