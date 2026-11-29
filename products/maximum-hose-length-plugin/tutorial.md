## Installing your Maximum Hose Length Plugin

Download the asset. If you purchased through Robuy, it was sent to your DMs on Discord. If you purchased with Payhip, you can retrieve it from your email.

Open a **blank** baseplate project in Roblox Studio and drop the file in.

The Maximum Hose Length Plugin adds configurable length limits to [Advanced Fire Hose](../advanced-fire-hose/). The player holding a connected hose sees its remaining length near the bottom-right corner of the screen. When the line reaches its limit, moving more than 5 studs from the final node drops the tool on the ground for pickup.

## Check your Advanced Fire Hose version

Install Advanced Fire Hose in your game before installing this add-on. Follow the [Advanced Fire Hose tutorial](../advanced-fire-hose/) if you need help with the base system.

In Explorer, select `ReplicatedStorage > FireHoseSystem > Hose > HoseInterface`. Open Properties and find its Attributes section. Confirm that `MaxHoseLengthHookVersion` is `1`.

If the attribute is missing, install the updated Advanced Fire Hose version that includes support for this add-on. Once the compatible base system is installed, all length settings are configured through the add-on's own files.

## Move the files into your game

Locate the imported `MaxHoseLengthPlugin` model. If you are using the supplied demonstration place, find it in `ServerStorage` beside the other product models.

1. Expand `MaxHoseLengthPlugin` in Explorer.
2. Move **Ungroup in ServerScriptService** into `ServerScriptService`, then ungroup it there. You should have `ServerScriptService > MaxHoseLength`, containing the `Config` and `LengthPolicy` ModuleScripts.
3. Move **Ungroup in StarterPlayerScripts** into `StarterPlayer > StarterPlayerScripts`, then ungroup it there. The `MaxHoseLengthHUD` LocalScript should be directly inside `StarterPlayerScripts`.
4. Keep one installed copy of each add-on component in your game.

## Set your hose limits

Open `ServerScriptService > MaxHoseLength > Config` while the game is stopped. Save your changes and start a new playtest to use the updated settings.

The supplied defaults cap attack hoses at **100 studs** and supply hoses at **200 studs**. Other hose types use the `Default` rule, which has its stud limit disabled.

| Setting | How to use it |
| --- | --- |
| `ByHoseType` | Set rules for categories such as `Attack` and `Supply`, using the hose's `ToolType`. |
| `ByHoseName` | Set a rule for a specific hose using its exact `Connection1ToolName`, such as `Attack Hose Connector`. |
| `Default` | Set the fallback rule for hoses with no matching name or type rule. |
| `MaxLengthStuds` | Use a positive number to cap laid length in studs. Set it to `-1` for unlimited laid length. |
| `MaxNodes` | Optionally cap the total number of nodes, including the starting node. Use a positive whole number, or `-1` to disable the node limit for that rule. Omit it to use the base hose's existing `Performance.MaximumNodes` setting. |

The add-on selects a matching `ByHoseName` rule first, then a `ByHoseType` rule, then `Default`. Each selected rule provides that hose's settings. If both a stud cap and a node cap are enabled, the first one reached stops additional hose from being laid. Both ends of the same line share the limits.

For example, this configuration gives attack hoses a 100-stud cap, supply hoses a 200-stud cap, and one named connector a 150-stud cap.

```lua
return {
    ByHoseName = {
        ["Fire Hose Connector"] = { MaxLengthStuds = 150 },
    },
    ByHoseType = {
        Attack = { MaxLengthStuds = 100 },
        Supply = { MaxLengthStuds = 200 },
    },
    Default = { MaxLengthStuds = -1 },
}
```

To use a node limit on supply hoses, change their rule to `Supply = { MaxLengthStuds = -1, MaxNodes = 50 }`. This allows up to 50 nodes, including the starting node. The display counts down the remaining nodes.

## Use the hose and read the display

Press **Play**, take a hose from a hose source, and connect it to an outlet using the normal Advanced Fire Hose controls. The remaining-length display appears for the player holding the connected tool.

The display subtracts the laid length from the configured maximum. Length follows the hose's bends, so a line laid around a corner uses length along that route. The short connections between the laid line and the equipment at either end are outside this measurement.

When the stud limit is active, the display shows the remaining studs. With only a node limit, it shows the remaining nodes. If both limits are disabled, it shows the laid length and **Unlimited**.

At the limit, the line stops adding segments and the display asks you to stay within 5 studs of the last node. This is a 3D radius measured from the final node to the held hose connection. Raising the tool or moving uphill uses some of that reach.

Move beyond that radius and the tool drops near the final node, still attached to the same line. Walk back and use its normal pickup prompt. Moving back along the laid hose collects nodes and restores available length when the base hose's `CollectUpToNearestNode` setting is enabled.

## Use Expansion Pack hoses

The [Advanced Fire Hose Expansion Pack](../advanced-fire-hose-expansion-pack/) integrated hoses work with this add-on through the same Advanced Fire Hose system.

Install the integrated connector and nozzle as a matching pair in `ServerStorage > Hoses`, preserving their supplied names. Configure a hose source to give players the matching connector. Their `ToolType` rule applies automatically, or you can add a `ByHoseName` rule using the pair's `Connection1ToolName`.

The Expansion Pack's standalone spray nozzles have no laid hose line for this add-on to measure.

## Test your setup

For a short test, temporarily set the rule for `Attack Hose Connector` to `{ MaxLengthStuds = 8.5 }` in `ByHoseName`.

1. Start a new playtest, take the attack connector, and connect it to an outlet.
2. Walk forward, turn a corner, and continue until the remaining-length display reaches zero.
3. Move a little within the 5-stud radius, then continue away until the tool drops.
4. Return to the tool and use its pickup prompt. Walk back along the line to collect hose and restore available length.
5. Stop the playtest and restore your intended limits.

## Troubleshooting

**The display does not appear.** Check that `MaxHoseLengthHUD` is directly inside `StarterPlayer > StarterPlayerScripts` and that `MaxHoseLength`, containing `Config` and `LengthPolicy`, is directly inside `ServerScriptService`. Confirm the base system has `MaxHoseLengthHookVersion` set to `1`, then start a new playtest and connect a hose to an outlet.

**A hose uses the wrong limit.** Check for a matching `ByHoseName` entry, which takes priority over its type rule. Match the exact `Connection1ToolName` from the hose's configuration, including spaces and capitalization. Restart the playtest after changing the add-on configuration.

**The hose stops before using all of its studs.** Check `MaxNodes` in the selected rule and `Performance.MaximumNodes` in the base hose configuration. Either active limit can stop the line. You can override the inherited node limit by setting `MaxNodes` in the add-on rule.

**The hose drops sooner while moving uphill.** The 5-stud allowance includes vertical distance between the final node and the held hose connection.
