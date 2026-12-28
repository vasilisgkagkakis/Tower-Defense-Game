# NOVA Line Tower Defense

A comprehensive 3D tower defense game built with Unity, featuring procedural wave generation, strategic turret placement, and immersive sci-fi environments.

**▶ [Play it in your browser on itch.io](https://trelobill.itch.io/nova-line)**. Nothing to install.

## Screenshots

### Main Menu
![Main Menu](Assets/Screenshots/MainMenuScreenshot.png)

### Gameplay
![Gameplay Screenshot](Assets/Screenshots/GamePlay1Screenshot.png)

![Gameplay Screenshot 2](Assets/Screenshots/GamePlay2Screenshot.png)

### Pause Menu
![Pause Menu](Assets/Screenshots/PausedMenuScreenshot.png)

### Instructions
![Instructions UI](Assets/Screenshots/InstructionsScreenshot.png)

## Overview

NOVA Line Tower Defense is a sophisticated tower defense game that challenges players to defend their base against waves of increasingly powerful enemies. The game combines strategic resource management, tactical turret placement, and real-time combat mechanics in a polished sci-fi setting.

## Key Features

### Core Gameplay Systems

**Wave Management System**
- Procedural wave generation with dynamic difficulty scaling
- Boss battles every 5th wave with enhanced rewards
- Progressive enemy health and count increases based on exponential difficulty curves
- Randomized spawn timing to prevent predictable patterns
- Support for both procedural and pre-designed wave configurations

**Strategic Turret Placement**
- Three distinct turret types with unique capabilities and costs
- Real-time placement preview with visual feedback (green/red tinting)
- Collision detection preventing placement in invalid locations
- Keyboard shortcuts (1, 2, 3) for rapid turret selection
- Dynamic cost validation with real-time affordability checks

**Advanced Combat Mechanics**
- Multi-barrel turret systems with staggered firing patterns
- Hitscan damage system for instant hit registration
- Intelligent target acquisition with configurable targeting priorities
- Missile turrets with predictive targeting and physics-based projectiles
- Visual bullet trails and impact effects

### Enemy AI & Progression

**Intelligent Enemy Behavior**
- NavMesh-based pathfinding for realistic movement
- Four distinct enemy types with varying health and characteristics
- Distance-traveled tracking for advanced AI behaviors
- Ragdoll physics system for realistic death animations

**Dynamic Difficulty Scaling**
- Exponential health multipliers (1.2x per wave)
- Progressive enemy count increases (base + wave * 0.75)
- Boss enemies with 2.5x health multipliers
- Balanced reward system scaling with difficulty

### User Interface & Experience

**Comprehensive UI System**
- Real-time currency and life tracking
- Wave progress indicators with boss wave highlighting
- Interactive main menu with instructions panel
- Game over screen with performance statistics
- Pause system with complete game state management

**Audio Integration**
- Centralized audio management system
- Separate volume controls for music and sound effects
- Turret-specific shooting sounds
- Missile thrust and explosion audio feedback

**Input Management**
- Mouse-based turret placement and camera controls
- Right-click camera rotation (disabled during pause/game over)
- Keyboard shortcuts for efficient gameplay
- ESC key functionality for menu navigation

### Technical Architecture

**Performance Optimization**
- Singleton pattern implementation for manager classes
- Efficient object pooling for bullets and effects
- Optimized collision detection using LayerMask systems
- Coroutine-based wave spawning for smooth performance

**Code Quality Features**
- Comprehensive error handling and null checks
- Modular component-based architecture
- Event-driven communication between systems
- Clean separation of concerns across game systems

**Data Management**
- ScriptableObject-based tower configuration system
- PlayerPrefs integration for persistent settings
- Resource management system with validation
- Extensible enemy and wave data structures

## Game Balance & Progression

### Economy System
- Kill rewards: 3 + (current wave) currency per enemy
- Boss kill bonus: 2x normal reward
- Wave completion rewards: 30-150 currency depending on wave type
- Progressive wave bonuses: +5 currency per wave level

### Turret Specifications
- **Basic Turret**: 100 currency, rapid-fire capability
- **Advanced Turret**: 600 currency, higher damage output
- **Missile Turret**: 400 currency, area damage with predictive targeting

### Enemy Scaling
- **Regular Enemies**: 55-75 base health (Types 1-3)
- **Boss Enemies**: 380 base health with exponential scaling
- Health multiplier: 1.2^(wave-1) for progressive difficulty

## Technical Implementation

**Engine**: Unity 6000.1.8f1 with Built-in Render Pipeline  
**Programming Language**: C# with modern language features  
**Architecture Pattern**: Component-Entity-System with Manager singletons  
**Physics**: Unity Physics with NavMesh integration  
**Audio**: Integrated AudioSource management with volume controls  
**UI Framework**: Unity UI (uGUI) with TextMeshPro integration  

## Development Highlights

This project demonstrates proficiency in:
- Advanced Unity development patterns and best practices
- Complex game state management and UI systems
- Performance optimization and memory management
- Modular architecture design for scalability
- Mathematical algorithms for game balance and difficulty progression
- Audio system integration and management
- Input handling and user experience design

## Future Enhancement Possibilities

- Multiplayer support with networking
- Additional turret types and upgrade systems
- Procedural map generation
- Achievement and progression systems
- Mobile platform optimization
- Steam Workshop integration for custom content

## Opening the project

The easiest way to try the game is the [browser version on itch.io](https://trelobill.itch.io/nova-line).

To open the project in Unity, you need **Unity 6000.1.8f1**. The game uses third-party models, textures and effects whose licences allow them inside a built game but not shared as raw files, so they are **not in this repository**. The scripts, prefabs, scenes, materials, animator controllers and game data are all here, but turrets, enemies and effects will show up as missing until you add the assets yourself.

**Before you open the project in Unity**, download these and put them where they were:

| Folder | What it is |
|---|---|
| `Assets/Downloaded stuff/` | Free asset packs for the turrets, missiles, bullets, explosions, walls, skybox and props: BulletTrail, Bullets, Cyberpunk Car, DeepSpaceSkyboxPack, GabrielAguiarProductions, HQ Explosions Pack FREE, Lowylpoly, Missile, Sci Fi Assets, Sci-Fi Styled Modular Pack, Sky_Protective_suit, TL_SS_Wall_01_Damage, Turret1, Turret2, homing missile |
| `Assets/Characters/Enemy1–4/` | Four enemy characters from [Mixamo](https://www.mixamo.com), including Vanguard by T. Choonyung, with their textures |
| `Assets/Animations/` | `Running.fbx` and `Sprint.fbx` from Mixamo |

The `.meta` files of the Mixamo models are still in the repository. If you save a model under the same file name it had here (for example `Enemy1.fbx`), Unity links it back to the prefabs automatically. Open Unity only after the files are in place: Unity deletes `.meta` files whose asset is missing.

To make your own build, use **File → Build Profiles**. The Web settings used for itch.io are already saved in the project: Gzip compression with decompression fallback and a 1280 × 720 canvas.