How to get Advanced Team Creation Events
----
```C#
using TeamsEXILED.API;

class PluginName
{
     public override void OnEnabled()
     {
          TeamEvents.SettingPlayerTeam += EventHandlers.OnSettingPlayerTeam;
     }

     // It works like how EXILED events do just using this plugins events
     public override void OnDisabled()
     {
          TeamEvents.SettingPlayerTeam -= EventHandlers.OnSettingPlayerTeam;
     }
}
```

now what events are there?
----
SettingPlayerTeam
----

The SettingPlayerTeam event gets called when a player is being set an advancedteam.

The arguments for the SettingPlayerTeam are
```C#
SettingPlayerTeamEventArgs(Teams team, Subteams subclass, Player player, bool isAllowed = true, bool keepItems = false)
```

you can also set the team, subclass, isAllowed and keepitems values to fit your needs for any plugin making

CreatingTeam
----

The CreatingTeam event gets called whenever a team needs to be created(which is normally in the API of the project)

Basically it only ever gets called when a Normal Team gets spawned like NTF or Chaos but using this Event Args can allow you to edit what they have.

This method has a Team value that can be editted to what ever way you plugin needs

```C#
CreatingTeamEventArgs(Teams team)
```

ReferencingTeam
----
The ReferencingTeam events gets called when a Team is about to spawn (even includes MTF and Chaos though it gives references to many stuff)

```C#
ReferencingTeamEventArgs(Teams teams, Respawning.SpawnableTeamType spawnableTeam, bool isAllowed = true, bool forceTeam = false)
// if isAllowed is false team reference will always be null (meaning that MTF, Chaos, or another plugin team, like UIU will spawn)
// if forceTeam is true (thats if isAllowed is also true) it will allow the team to spawn under any condition
```

AddingInventoryItems
----
The AddingInventoryItems event gets called when the plugin is adding the inventory items of a subclass to a player

```C#
AddingInventoryItemsEventArgs(Player ply, Subteams subteam, bool isAllowed = true, bool forceTeam = false, bool keepInv = false)
```

**There are more tools, check out the API for yourself.**
***
