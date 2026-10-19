# GitHub Copilot Instructions for "Run and Hide (Continued)"

## Mod Overview and Purpose

**Run and Hide (Continued)** is a mod for RimWorld that enhances the survival instincts of colonists by giving them designated "bunker spots" to flee to when threatened by danger. This mod addresses the issue where colonists often flee into unsafe areas, potentially leading to their demise. By allowing players to set safe points, colonists will prioritize fleeing to these spots, reducing casualties and enhancing the strategic depth of managing emergencies.

## Key Features and Systems

- **Designated Bunker Spots**: Allows players to place markers on the map to designate safe zones for colonists to flee to.
- **Multi-language Support**: Includes translations in Russian, French, and German, providing wider accessibility.
- **Animal Support**: Introduces the capability for animals to also utilize bunker spots when threatened.
- **Compatibility**: Fully compatible with other mods and can be added to an ongoing game without issues.
- **HugsLib Independence**: The mod no longer relies on the legacy HugsLib library, simplifying installation requirements.

## Coding Patterns and Conventions

- **C# Structure**: Three main C# files structure the project, each serving distinct purposes:
  - `CellFinderLoose_GetFleeDest.cs`: Contains logic for identifying appropriate flee destinations using a prefix method.
  - `ThingDefOfRunandHide.cs`: Holds definitions for custom mod-related objects.
  - `RunandHideBase.cs`: Provides baseline functionalities and may house common utility functions.
- **Naming Conventions**: Generally adheres to the CamelCase and PascalCase conventions typical of C# programming.
- **File Organization**: Files are well-organized into source and definition directories, maintaining clear separation between code and data.

## XML Integration

- **ThingDef Documentation**: XML definitions, located in the `Defs` folder, define the parameters for buildings and other objects integral to the mod. The file `Buildings_Misc.xml` showcases definitions for the bunker spot buildings.
- **Translation Templates**: Separate XML templates facilitate the incorporation of language translations, ensuring that non-English speakers can also enjoy seamless gameplay.

## Harmony Patching

- Implements Harmony patches via the `brrainz.harmony` dependency. The focus is on safely modifying game behaviors without altering the core source code directly. The `CellFinderLoose_GetFleeDest.cs` file utilizes Harmony to intercept and adjust the fleeing behavior of colonists.

## Suggestions for Copilot

1. **Auto-Completion for Translations**: Suggest translation strings and formats while adding new language support.
2. **Predictive Code Fixes**: Offer potential fixes or improvements for Harmony patches, especially when changes occur in the game's core mechanics.
3. **Code Documentation**: Automatically generate XML documentation for methods and classes to enhance code readability and maintenance.
4. **Naming Suggestions**: Propose class and method names following RimWorld's existing conventions to ensure consistency.
5. **Integration Checks**: Evaluate Copilot's ability to suggest integration or compatibility checks when new mods are added to a player's setup.

By aligning Copilot's suggestions and assistance with the outlined patterns, the mod development can be more efficient, organized, and aligned with best practices.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

