Welcome to the AdvancedTeamSpawning wiki!

This page if for config explanations

Team Config:

null values arent defined normally and **have** to be defined by config in order for it to work correctly

Config node | Default Value | Explanation

Active: null #Sets if this team is active. people need the permission of ATS.bypassActivity to forceteam inactive teams

Name: null #this is the name of the team and this has to be set to all lowercase letters as if there are any uppercase letters it will break the respawning function and forceteam command

Subclasses: null #is a list always starting off with a - Name     we will talk about this more after talking about base teams btw if you want commanders to spawn please place the Subteam as the first Subclass then the other classes then others ect... top takes priority

Friendlys: null #Sets who this team cant hurt as they are teamed

Enemies: null #not completely implemented yet but you would define teams to stop the round from restarting if this team existed with the current team

SpawnTypes:

`-` ChaosInsurgancy

`-` NineTailedFox

#this defines where this team can spawn for example this default config allows both so this team can spawn with the MTF helicopter and the Chaos car

TeamLeaders: Anomalies #Not Fully Implemented but sets what team wins when no Enemies are left




Subteams(Subclasses) config:

Name: null #sets the Subteams name

HP: 100 #sets the starting and max HP of that Subclass

Inventory: null #Define items for this Subteam to have

Ammo:

Nato556:0

Nato762:0

Nato9:0

#sets the team ammo normally one is needed but with Subteams that need multiple ammoTypes you can add multiple


ModelRole: null #sets what the Subteam looks like if its Tutorial or Chaos Insurgency ect....

PlayerListRoleName: null #sets if config allows setting role names the role name the player has

PlayerListRoleColor: red #sets if the config allows setting role colors the role color the player has

RoleHint: null #sets the hint for the player to let them know what their goal is and what they are supposed to do

NumOfAllowedPlayers: -1 #this is for the Teams config part for teams with multiple Subteams setting -1 will make it where the rest of the team is this subteam however if this is set to -1 and there are multiple subteams for this team its best to have this in the last part of the list
#otherwise setting this number higher then 0 will allow the team resolver to figure out who is what and how many people is what