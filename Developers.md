How to get Advanced Team Creation Events
----
```C#
using TeamsEXILED.Events;

class PluginName
{
     public override void OnEnabled()
     {
          Events.EventArgs.SetTeam += EventHandlers.OnTeamSpawn;
     }

     // It works like how EXILED events do just using this plugins events
     public override void OnDisabled()
     {
          Events.EventArgs.SetTeam -= EventHandlers.OnTeamSpawn;
     }
}
```

now what events are there?
----
SetTeam
----

The SetTeam event gets called when a player gets their team set.

The arguments for the SetTeamEventArgs are
```C#
SetTeamEventArgs(string team, string subclass, Player player, bool isAllowed)
```

you can also set the team, subclass, and isAllowed values to fit your needs for any plugin making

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
The ReferencingTeam events gets called when a Team is about to spawn(even includes MTF and Chaos though it gives references to many stuff)

```C#
TeamReferencedEventArgs(Teams teams, bool isAllowed, bool forceTeam)
//if isAllowed is false team reference will always be null(meaning that MTF or Chaos will spawn)
//if forceTeam is true(thats if isAllowed is also true) it will allow the team to spawn under any condition
```

AddingInventoryItems
----
The AddingInventoryItems event gets called when the plugin is adding the inventory items of a subclass to a player 

```C#
AddingInventoryItemsEventArgs(Player ply, Subteams subteam, bool isAllowed, bool forceTeam)
```