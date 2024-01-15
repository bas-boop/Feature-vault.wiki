# Overview

Universal ground checker supporting 2D and 3D environments with line and sphere casts. Supports both `offset` and `transform-based` ground checking. With a `custom editor` script for `UniversalGroundChecker` to enhance the Unity Editor interface.

# Instalation

To use `UniversalGroundchecker` in your Unity project, follow the instructions:

* Import the `UniversalGroundchecker.cs` & `UniversalGroundCheckerEditor.cs` files into your Unity project's scripts directory.
* Or download the newest release of [Feature-vault](https://github.com/bas-boop/Feature-vault/releases) package.

# Usage

<Images of settings here>

## Events
| Events| Description |
| ---------|----------|
| `OnGroundEnter` | Event triggered when the entity is entering the grounded state |
| `OnGroundLeave` | Event triggered when the entity is leaving the grounded state |

## Properties
| Properties | Type | Description |
| ---------|----------|----------|
| `IsGrounded` | `Bool` | Indicates whether the entity is grounded |

# Source

You want to see how it works [UniversalGroundChecker.cs](https://github.com/bas-boop/Feature-vault/blob/Develop/Assets/Scripts/Features/UniversalGroundChecker.cs) and its [UniversalGroundCheckerEditor.cs](https://github.com/bas-boop/Feature-vault/blob/Develop/Assets/Scripts/Tools/UniversalGroundCheckerEditor.cs).

If you find a bug or have a question or want something to change with the universal groundchecker, make a new issue [here](https://github.com/bas-boop/Feature-vault/issues/new/choose).