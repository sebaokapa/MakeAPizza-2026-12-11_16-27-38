# Make a Pizza! (Unity)

A simple 2D pizza-making game inspired by Good Pizza, Great Pizza. The player selects ingredients, places them on a pizza, completes an order and receives a completion screen.

## Project Context

- Game: Make a Pizza!
- Engine: Unity 6 (6000.6.7f1).
- Language: C#.
- Type: 2D game using URP.
- Input: Unity Input System.
- Namespace: `LanternHollow`.

## Game Structure

### Main Menu
- Displays the game title: Make a Pizza!
- Play button loads the `Gameplay` scene.
- Quit button closes the application.

### Gameplay
- The player starts with a plain pizza dough.
- Five available ingredients:
  - Tomato Sauce
  - Cheese
  - Olives
  - Mushrooms
  - Pepperoni
- The player selects an ingredient using its UI button.
- The selected ingredient is highlighted with a black outline.
- Clicking the pizza places the selected ingredient onto it.
- Ingredients are displayed as separate UI Image objects.

### Task System
- The required ingredients are Tomato Sauce, Cheese and Olives.
- Each required ingredient has its own checkmark in the Task Area Panel.
- A checkmark appears when at least one instance of its ingredient is placed on the pizza.
- Checkmarks update immediately after ingredient placement and Undo.
- A checkmark disappears only when no instances of that ingredient remain.
- The Done button becomes available when all required ingredients are present.

### Undo System
- The Undo button removes the most recently placed ingredient objects according to the existing Undo implementation.
- Task checkmarks must update immediately after Undo.
- Do not change the existing Undo behaviour unless explicitly requested.

### Completion
- Clicking Done starts the pizza peel animation.
- The pizza and its placed ingredients move together with the peel.
- After the animation, the Well Done screen appears.
- The Retry button loads the `MainMenu` scene.

## Project Structure

- `Assets/Scripts/` — C# game scripts.
- `Assets/Scenes/MainMenu.unity` — Main menu scene.
- `Assets/Scenes/Gameplay.unity` — Main gameplay scene.
- `Assets/` — UI, images, sprites and other game assets.

Always inspect the actual project structure before assuming a file or scene exists.

## Rules for the Coding Agent

- Understand the existing project before making changes.
- Keep the implementation simple and beginner-friendly.
- Make small, focused changes.
- Only modify files directly related to the requested task.
- Do not rewrite working systems unnecessarily.
- Do not change the existing gameplay mechanics without permission.
- Preserve the current Unity hierarchy and Inspector references unless a change is required and approved.
- Do not rename existing GameObjects, scripts, scenes or assets without permission.
- Do not create duplicate scripts or classes.
- Use block namespaces, for example:

  `namespace LanternHollow { }`

- Follow the existing coding style.
- Use clear and consistent GameObject names.
- Ensure placed ingredient objects receive the correct names, regardless of whether a prefab is used.
- Keep Inspector references working.
- Do not add packages or external dependencies without asking first.
- Do not delete assets, scenes or `.meta` files.
- Do not assume a change worked without checking it in Unity.

## Testing and Verification

After every code change:

1. Check the Unity Console for compilation errors.
2. Run relevant EditMode tests if available.
3. Inspect the affected GameObjects and Inspector references.
4. Verify the requested behaviour in Play Mode when necessary.

Never modify or remove tests just to make them pass.

If the same error remains after two attempted fixes, stop and report the problem instead of repeatedly changing code.

Do not run Unity from the command line or use `-batchmode` or `dotnet`.

The Unity Editor is already open. A human must press Play to test the game.

## Git Rules

- Do not run `git commit`.
- A human handles commits.
- Keep changes organised and limited to the requested task.

## Not Now

Unless explicitly requested, do not add:

- Customer dialogue or customer ordering systems.
- Multiplayer.
- Save systems.
- New levels.
- Audio systems.
- Unrequested gameplay mechanics.

The priority is to maintain the existing Make a Pizza! gameplay, keep the code understandable and make sure every requested change works correctly.
