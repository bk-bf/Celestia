
## 2025-04-10
 * Initial project structure setup (bk-bf)
 * Remove .gitignore file, cleaning up project structure. (bk-bf)
 * Remove configuration and resource files, further cleaning up project structure. (bk-bf)
 * Refactor project structure by removing unused configuration files and optimizing resource organization. (bk-bf)
 * Add camera input configurations and remove empty sprites directory, made tiles and started work on a 50x50 proceedurally generated tilemap (bk-bf)
 * Update README.md to provide a comprehensive project overview, detailing core features, development goals, and technical specifications for Fantasy Colony Sim. (bk-bf)
 * Update README.md to reflect the use of Godot Engine version 4.4. (bk-bf)

## 2025-04-22
 * Update project configuration and remove unused assets. Added Gaea plugin support in project.godot, while deleting placeholder images and related import files to streamline resources. (bk-bf)
 * Update tile_map_layer.tscn to enhance resource connections and adjust node positions for improved tilemap generation. Added new resource definitions and modified existing parameters for better functionality. (bk-bf)
 * Remove unused sprite assets and their import files from the project. Update tile_map_layer.tscn to replace references to the deleted sprites with new texture resources, enhancing the tilemap's visual elements. (bk-bf)

## 2025-04-23
 * Update README.md (bk)

## 2025-04-26
 * feat: Implement terrain grid and tile system (bk-bf)

## 2025-04-27
 * refactor: Remove obsolete world data and test scripts - Enhanced grid.gd with cell size management and coordinate conversion methods. - Modified tile.gd to replace altitude with density. (bk-bf)
 * feat: Connect coordinate grid with MapData, improved coordinate number readability (bk-bf)
 * Update MVP_Task_List.md (bk)
 * Update MVP_Task_List.md (bk)
 * Update MVP_Task_List.md (bk)
 * refactor: Update terrain system and remove obsolete scripts (bk-bf)
 * Update README.md (bk)
 * Refactor map generation and statistics system (bk-bf)
 * Rename MVP_Task_List.md to TASKS.md (bk)
 * Enhance map generation and statistics features (bk-bf)

## 2025-04-28
 * refactor: - Enhance map generation and territory management systems - Fixed a pesky bug where the territory terrain would not load properly or adhere to the no water/preferred terrain rules - am ready to shoot myself (bk-bf)
 * refactor: Update task list with completed items and enhance clarity (bk-bf)
 * Update README.md (bk)
 * refactor: Revise map generation and added a prototype pathfinding system, enhance grid handling and movement costs (bk-bf)
 * refactor: Update scene and configuration for larger map dimensions, enhance pathfinding logic through adding a maximum tiles check limit, and improve movement cost display (bk-bf)
 * Update TASKS.md (bk)

## 2025-04-29
 * Update TASKS.md (bk)
 * Update TASKS.md (bk)
 * Update TASKS.md (bk)
 * Update TASKS.md (bk)
 * Update and rename TASKS.md to ROADMAP.md (bk)
 * Update ROADMAP.md (bk)
 * Update ROADMAP.md (bk)
 * Update ROADMAP.md (bk)
 * Update ROADMAP.md (bk)

## 2025-04-30
 * Restructured the repo so it is more sensibly organised (bk-bf)
 * Refactor resource paths and update identifiers in map and pathfinding scripts (bk-bf)
 * Enhance EditorConfig settings, cleaned up shadowed variables (bk-bf)
 * Add comments to clarify limitations of the pathfinding algorithm (bk-bf)
 * Add progress reports detailing core architecture, systems, and pathfinding development; enhance documentation structure for clarity and organization. (bk-bf)
 * ups (bk-bf)

## 2025-05-02
 * Refactor map rendering into dedicated renderer class (bk-bf)
 * Refactors map generation and statistics system (bk-bf)
 * Updates map rendering and font mipmap settings (bk-bf)
 * Update ROADMAP.md (bk)
 * Add files via upload (bk)
 * Update Progress_Report_#4.md (bk)

## 2025-05-03
 * Update ROADMAP.md (bk)
 * Enhances resource system with skill requirements (bk-bf)
 * Add test_map.tres to gitignore (bk-bf)
 * Update ROADMAP.md (bk)
 * Restructure game scene and add map center utilities (bk-bf)
 * Update ROADMAP.md (bk)

## 2025-05-04
 * Implements pawn movement with terrain multipliers (bk-bf)
 * Removed now depricated pathfinder_tester (bk-bf)
 * Add Progress_Report_#5 (bk-bf)
 * Implements resource harvesting and refines pawn management (bk-bf)
 * docs: Update project roadmap and remove completed notes, renamed notes.md to SIDE_TASKS.md to better reflect its purpose (bk-bf)

## 2025-05-05
 * docs: Expand UI/UX development phase with detailed tasks for interface design, player interaction, and feedback systems (bk-bf)
 * Enhance resource harvesting and visualization system (bk-bf)
 * Complete resource harvesting mechanics (bk-bf)
 * Marks resource harvesting mechanics as completed (bk-bf)
 * Add terrain transformation system to roadmap (bk-bf)
 * Adjusts development timeline by marking Phase 5 (Art/Sound) and Phase 6 (UI/UX) to run concurrently (bk-bf)
 * Restructures roadmap with expanded territory and database systems (bk-bf)
 * Enhance map rendering and camera initialization (bk-bf)
 * Restructures roadmap into clearer project phases (bk-bf)
 * Implements trait system for pawn customization (bk-bf)
 * Update ROADMAP.md (bk)
 * Update ROADMAP.md (bk)

## 2025-05-06
 * Enhances pawn customization and initialization (bk-bf)
 * Expands trait system (bk-bf)
 * Revamps territory generation system and pawn management (bk-bf)
 * Adds territory coexistence and debugging features (bk-bf)
 * Adds spawn area territory clearing and walkable tile checks (bk-bf)
 * Adds toggleable territory markers (bk-bf)
 * Expands terrain system with movement and subtypes (bk-bf)

## 2025-05-07
 * Consolidates database managers into unified singleton (bk-bf)
 * Completes DatabaseManager implementation (bk-bf)
 * The database initialization may need adjustment to properly handle map data loading with @onready var (bk-bf)
 * renamed directory (bk-bf)
 * Refactor map data initialization for pawn loading safety (bk-bf)
 * Enhances pawn class with typed properties and constants (bk-bf)
 * Refactors visualization to use tilemaps instead of sprites (bk-bf)
 * Removes tile resource change handling (bk-bf)

## 2025-05-08
 * Remove entity tilemap and refactor pawn rendering (bk-bf)
 * Update ROADMAP.md (bk)
 * Update ROADMAP.md (bk)
 * Update SIDE_TASKS.md (bk)
 * Create LICENSE (bk)
 * Create LICENSE (bk)

## 2025-05-10
 * Mark TileMap tasks as done and reorder phases (bk-bf)
 * Refactor TileMap integration by removing merge conflict markers and updating tasks for z-indexing and resource visualization (bk-bf)
 * Update ROADMAP.md to enhance TileMap resource visualization and reorganize monster territory system tasks (bk-bf)

## 2025-05-11
 * removed progress bar, since its not visible either way and causes an error (bk-bf)

## 2025-05-13
 * Adds pawn needs system with hunger and rest states (bk-bf)

## 2025-05-14
 * Enhances pawn needs management and state transitions (bk-bf)
 * Enhance pawn needs and state management system (bk-bf)
 * Update ROADMAP.md (bk)
 * Update SIDE_TASKS.md (bk)
 * Update SIDE_TASKS.md (bk)
 * Adds mood system and pawn attribute display features (bk-bf)
 * Update task tracking and reorganize meal system tasks (bk-bf)
 * Adds UI roadmap section with essential displays (bk-bf)

## 2025-05-15
 * Reorganizes roadmap phases and expands item system (bk-bf)
 * Add pawn-system merge task to side tasks (bk-bf)
 * Remove outdated roadmap document to streamline project planning (bk-bf)
 * Updates task list with new mood system plans (bk-bf)

## 2025-05-16
 * Delete docs/tasks/map_statistics.md (bk)
 * implemented a DatabaseManager and started work on the designation system, which is part of a broader basic UI feature (bk-bf)

## 2025-05-17
 * Removes draw designations feature from map renderer (bk-bf)
 * Remove unused designation colors and update task list (bk-bf)
 * Adds work priority management system (bk-bf)
 * Adds HUD panel with anchor points (bk-bf)

## 2025-05-18
 * Implements HUD framework and adjusts window settings (bk-bf)

## 2025-05-19
 * Refactor UI handling and improve job signaling system (bk-bf)
 * Update SIDE_TASKS.md (bk-bf)
 * Add comprehensive progress report for UI system implementation (bk-bf)
