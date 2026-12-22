# Unreal Engine C++ Gameplay

Adapted for Muse on 2026-12-20 from unreal-cpp-gameplay in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Write Unreal gameplay C++ that compiles first time, survives garbage collection and is testable from a terminal. Baseline: Unreal Engine 5.9 for new work — but always read the project's pinned engine version first and keep it unless migration is requested. Never invent offsets, signatures, vtable indices or layouts; values come from the project's own source, headers or dumps, validated before use.

## When to use

- Creating or fixing C++ gameplay classes (`AActor`, `APawn`, `ACharacter`, `AGameModeBase`, `UActorComponent`), reflection macros, or a module's `*.Build.cs`.
- Diagnosing compile, UHT, linker or Live Coding problems, and crashes from freed `UObject`s.
- Writing C++ automation tests and running them headless.
- Not for designer-facing Blueprint logic, Enhanced Input assets, Behavior Trees/EQS, or cooking and packaging — neighbouring Unreal skills own those (fetch on demand if not installed). Building the engine itself from source is out of scope.

## Workflow

1. Read the project first: `EngineAssociation` in the `.uproject` gives the engine version, the `Modules` list and `Source/<Module>/<Module>.Build.cs` give modules and dependencies, existing classes in `Source/` show what to extend. Match the existing API macro (for example `MYGAME_API`) and `Public/`/`Private/` layout.
2. Declare reflected types correctly: prefix matches the base (`A` actors, `U` other `UObject`s and components, `F` structs, `E` enums, `I` interfaces), `GENERATED_BODY()` is the first line in the class body, and `#include "Name.generated.h"` is the last include.
3. Make every `UObject` pointer GC-visible: owning members are `UPROPERTY()` with `TObjectPtr<T>`; non-owning references are `TWeakObjectPtr<T>`. A raw pointer member without `UPROPERTY` is the classic random-crash source, and `IsValid()` on a dangling raw pointer does not save it.
4. Create default components in the constructor with `CreateDefaultSubobject`, attach with `SetupAttachment`, set `RootComponent`. Runtime components use `NewObject` plus `RegisterComponent`; `CreateDefaultSubobject` outside a constructor asserts.
5. Put logic where the framework expects it: rules and default classes in GameMode (server only), per-player state in PlayerState, input and UI ownership in PlayerController, the body in Pawn/Character, reusable behaviour in components. Data clients must see belongs in GameState or PlayerState, never GameMode.
6. Add module dependencies to `PublicDependencyModuleNames`, or `Private...` when only `.cpp` files use them, whenever including another module's headers (for example `EnhancedInput`, `AIModule`, `Niagara`, `UMG`). An unresolved external symbol usually means the defining module is missing from `Build.cs`; find it from the header's path under `Engine/Source/` or `Engine/Plugins/`.
7. Expose tunables with `UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = ...)` and callable functions with `UFUNCTION(BlueprintCallable, ...)`; keep caps, costs and actions visible to designers and players, with Vietnamese UI text never cut or covered.
8. Use Live Coding only for function-body edits while the editor is open. After header changes, new properties or functions rely on object reinstancing and cached pointers go stale — close the editor and do a full build if anything misbehaves. Never build from IDE or command line against a running editor with Live Coding active.
9. Keep testable rules in plain structs or functions so most automation tests need no world; use functional tests in a test map for behaviour that needs actors. Always call `Super::` in overrides such as `BeginPlay`, `Tick`, `EndPlay` and `GetLifetimeReplicatedProps`.

## Gotchas

- "Cannot open include file ...generated.h" or UHT errors: generated include not last, `GENERATED_BODY()` missing, or files added while the editor ran without regenerating project files.
- Random crash on a pointer that "was valid": GC freed an object held only by a raw pointer or a container of raw pointers.
- Runtime component never ticks or renders: created without `RegisterComponent`.
- Overrides skipping `Super::` silently skip engine setup.
- GameMode logic read on a client: GameMode exists only on the server.

## Verification

- Compile the editor target from the command line with the editor closed (Build.bat on Windows, Build.sh on Linux/macOS, `-WaitMutex`); fix every error and every warning in touched files. "It should compile" is not a check.
- Run automation tests headless with `UnrealEditor-Cmd`, `-unattended -nullrhi -nosplash`, and read the JSON report or test-completed log lines; confirm the expected tests actually ran, since a wrong filter runs nothing and still looks clean.
- Inspect reflected classes and properties in a connected editor or PIE/test map where available, matching log categories to expected transitions. State plainly what was not run in-editor or on the target platform.

## Related skills

- `input_systems` for binding design, `game_ai` for behaviour logic behind C++ tasks, `save_systems` for persisted state, `performance_optimization` for frame cost, `platformer` or `rpg` for genre rules implemented in C++.
