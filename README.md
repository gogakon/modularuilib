# UILib

OOP library for UI components so that everything can be changed from one place

Change a single value in UIConfig.lua, and all your buttons, frames, and modals will retheme instantly

## Installation

Just copy the src/ directory to ReplicatedStorage.

## Usage

```lua

local UILib = require(game.ReplicatedStorage.UILib)

local btn = UILib.Button.new(screenGui, "Play Game")

btn.Clicked:Connect(function() ... end)

```

## Theming

```lua

UIConfig.PrimaryColor = Color3.fromHex("4A90D9")

UIConfig.ApplyPreset("Military")  -- or DarkMode, Neon, Royal

``
---
LICENSE
MIT
