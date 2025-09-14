### Forcing a Defeat Scenario
Simply call `Mods.AbsoluteDefeat.AD.OverrideDefeatScenarioForCombat(combatGuid, scenarioid)` to guarentee the scenario passed plays after the combat is concluded when the party is defeated.

An example might look like:

```lua
-- good to override right before the combat ends
Ext.Osiris.RegisterListener("CombatEnded", 1, "before", function(combatGuid)
    if Osi.PartyGetGold(Osi.GetHostCharacter()) >= 10 then
        -- you can override any combat's scenario with a specific scenario
        Mods.AbsoluteDefeat.AD.OverrideDefeatScenarioForCombat(combatGuid, "SampleForcedScenario_82e4f1ff-62b2-43f4-964b-8a7b56a43425") 
    end
end)
```