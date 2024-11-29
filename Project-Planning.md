<html>
<body>
<h2><strong>1. Planning and Requirements Gathering</strong> (1 Week)</h2>
<h3>Tasks:</h3>
<ul>
<li>Research and play Onet to understand its rules, mechanics, and features.</li>
<li>Define the scope of the game:
<ul>
<li>Basic features (e.g., matching tiles, clearing the board).</li>
<li>Optional features (e.g., power-ups, timer, or scoring system).</li>
</ul>
</li>
<li>Create a project plan:
<ul>
<li>List milestones.</li>
<li>Assign tasks to each team member.</li>
</ul>
</li>
</ul>
<h3>Deliverables:</h3>
<ul>
<li>A written document detailing rules, features, and the project plan.</li>
</ul>
<hr>
<h2><strong>2. Learning Basics of Godot and Game Development</strong> (2 Weeks)</h2>
<h3>Tasks:</h3>
<ul>
<li>Follow Godot’s official tutorials:
<ul>
<li><strong>Scenes and Nodes</strong>: Understand the hierarchy of objects in Godot.</li>
<li><strong>Signals</strong>: Learn how to communicate between nodes.</li>
<li><strong>2D Games</strong>: Learn about tilemaps, sprites, and collision layers.</li>
</ul>
</li>
<li>Familiarize yourselves with C# scripting in Godot:
<ul>
<li>Install and configure .NET in Godot.</li>
<li>Write simple scripts to control objects (e.g., move a sprite).</li>
</ul>
</li>
</ul>
<h3>Deliverables:</h3>
<ul>
<li>A playable demo: Move a sprite and detect mouse clicks.</li>
</ul>
<hr>
<h2><strong>3. Game Design and Architecture</strong> (1–2 Weeks)</h2>
<h3>Tasks:</h3>
<ul>
<li><strong>Game Design:</strong>
<ul>
<li>Create mockups or wireframes for the game layout.</li>
<li>Plan the gameplay flow (e.g., start screen → gameplay → game over screen).</li>
</ul>
</li>
<li><strong>Architecture Design:</strong>
<ul>
<li>Use Object-Oriented Programming (OOP) to structure the game:
<ul>
<li><strong>Tile Class</strong>: Represents a single tile (properties: type, position).</li>
<li><strong>Board Class</strong>: Manages the grid of tiles and connections.</li>
<li><strong>Game Manager</strong>: Controls the game state (e.g., win/lose conditions).</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>Deliverables:</h3>
<ul>
<li>UML diagrams or pseudocode for the core classes.</li>
</ul>
<hr>
<h2><strong>4. Implementing the Game Board and Mechanics</strong> (3–4 Weeks)</h2>
<h3>Tasks:</h3>
<ol>
<li><strong>Tile Grid:</strong>
<ul>
<li>Generate a grid of tiles.</li>
<li>Assign random types to tiles (ensure there are always matches).</li>
</ul>
</li>
<li><strong>Player Interaction:</strong>
<ul>
<li>Allow players to select tiles.</li>
<li>Check if the selected tiles are connected (straight or with up to 2 turns).</li>
<li>Use <strong>graph theory</strong> for pathfinding:
<ul>
<li><strong>Keywords to Research:</strong> "Flood Fill Algorithm," "BFS for Pathfinding in Grid Games."</li>
</ul>
</li>
</ul>
</li>
<li><strong>Clearing Mechanism:</strong>
<ul>
<li>Remove tiles when a valid match is made.</li>
<li>Shift tiles or refill the grid when tiles are cleared.</li>
</ul>
</li>
<li><strong>Basic Game Logic:</strong>
<ul>
<li>Detect win/lose conditions.</li>
<li>Add a timer or move counter if needed.</li>
</ul>
</li>
</ol>
<h3>Deliverables:</h3>
<ul>
<li>A playable prototype where tiles can be matched and cleared.</li>
</ul>
<hr>
<h2><strong>5. Visuals and User Interface</strong> (2 Weeks)</h2>
<h3>Tasks:</h3>
<ul>
<li><strong>Graphics:</strong>
<ul>
<li>Add basic tile graphics and animations (e.g., fade-out for cleared tiles).</li>
</ul>
</li>
<li><strong>UI Design:</strong>
<ul>
<li>Create start, pause, and game over screens.</li>
<li>Display score, timer, or moves left during gameplay.</li>
</ul>
</li>
<li>Use Godot’s <strong>CanvasLayer</strong> for UI elements.</li>
</ul>
<h3>Deliverables:</h3>
<ul>
<li>A polished interface with basic animations.</li>
</ul>
<hr>
<h2><strong>6. Testing and Debugging</strong> (1–2 Weeks)</h2>
<h3>Tasks:</h3>
<ul>
<li>Test the game on different devices.</li>
<li>Fix bugs in gameplay, UI, or performance.</li>
<li>Add error handling for edge cases (e.g., no possible matches left).</li>
</ul>
<h3>Deliverables:</h3>
<ul>
<li>A stable, playable version of the game.</li>
</ul>
<hr>
<h2><strong>7. Final Touches and Deployment</strong> (1 Week)</h2>
<h3>Tasks:</h3>
<ul>
<li>Add optional features (e.g., power-ups, themes).</li>
<li>Export the game to multiple platforms (Windows, Mac, Web).</li>
<li>Write a short project report/documentation.</li>
</ul>
<h3>Deliverables:</h3>
<ul>
<li>Final version of the game, ready for submission.</li>
</ul>
<hr>
<h2><strong>Estimated Timeline Overview</strong></h2>

Phase | Tasks | Estimated Time
-- | -- | --
1. Planning | Define rules and plan | 1 week
2. Learning Basics | Tutorials and experiments | 2 weeks
3. Game Design | Mockups, pseudocode, architecture | 1–2 weeks
4. Implement Mechanics | Tile grid, interactions, game logic | 3–4 weeks
5. Visuals and UI | Graphics, animations, UI design | 2 weeks
6. Testing and Debugging | Testing, fixing bugs, improving stability | 1–2 weeks
7. Final Touches | Polishing and deployment | 1 week


</body>
</html>