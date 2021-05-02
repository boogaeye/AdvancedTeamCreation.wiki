### **Default Config:**

Port-config.yml
----
```yml

advanced_team_creation:
  is_enabled: true
  # allows friendly teams to hurt eachother no matter what hurts them
  friendly_fire: false
  # If enabled the RoleHint message will be displayed as a hint, else as a broadcast
  use_hints: true
  # Should display the description of the customitem when given?
  display_description: false
  # This plugin takes priority over UIU and SerpentHands?
  dominant_plugin: false
  debug: false
  configs_folder: Path
```

Port-translations.yml
----
```yml

advanced_team_creation:
  team_kill_broadcast: You got teamkilled report this to the admins if you dont think its an accident
  killed_by_nonfriendly_player: You didnt get team killed you where probably killed by someone who looks like you but isnt
  friendly_fire_hint: You can't hurt teams teamed with you!
  no_permissions: <color=red>You dont have permission for this command</color>
```

NormalTeams.yml
----
```yml

n_teams:
-
# Don't change the name
  name: mtf
  friendly_teams:
  - mtf
  - rsc
  requirements:
  - scp
  - chi
  - cdp
-
# Don't change the name
  name: chi
  friendly_teams:
  - chi
  - cdp
  requirements:
  - rsc
  - mtf
-
# Don't change the name
  name: cdp
  friendly_teams:
  - chi
  - cdp
  requirements:
  - scp
  - rsc
  - mtf
-
# Don't change the name
  name: rsc
  friendly_teams:
  - mtf
  - rsc
  requirements:
  - scp
  - cdp
  - chi
-
# Don't change the name
  name: scp
  friendly_teams:
  - scp
  requirements:
  - rsc
  - mtf
  - cdp
-
# Don't change the name
  name: tut
  friendly_teams: []
  requirements: []
-
# Don't change the name
  name: rip
  friendly_teams: []
  requirements: []
```

Team Cfg Example
----
```yml
# sets if the teams active
active: true
# Sets the team name MUST be lowercase
name: aes
# Defines subclasses of this team such as commander and rookie(tip: define commander first then Officer then rookie then ect...)
subclasses:
-
# Sets the Subclasses name
  name: commander
  # sets the subclasses HP
  h_p: 100
  # sets what this class has
  inventory:
  - GunProject90
  - KeycardO5
  - Medkit
  - Medkit
  - WeaponManagerTablet
  - Radio
  - 6
  # If you have advancedsubclassing and you want to give a specific subclass to this team, put here the name of the advancedsubclass
  advanced_subclass: ''
  # Define ammo so that this class has this ammo
  ammo:
    Nato9: 450
    Nato762: 450
  # Sets what this role is supposed to look like
  model_role: ChaosInsurgency
  # sets the role name on the player to easily define who you are
  role_name: AES Commander
  # What message is displayed for the role itself
  role_message: You are to eliminate all scp subjects
  # the amount of players that can be changed to this role when spawning setting this to -1 will make the rest of the players this Subteam
  num_of_allowed_players: 1
-
# Sets the Subclasses name
  name: firstofficer
  # sets the subclasses HP
  h_p: 100
  # sets what this class has
  inventory:
  - GunProject90
  - KeycardChaosInsurgency
  - Medkit
  - Medkit
  - WeaponManagerTablet
  - Radio
  # If you have advancedsubclassing and you want to give a specific subclass to this team, put here the name of the advancedsubclass
  advanced_subclass: ''
  # Define ammo so that this class has this ammo
  ammo:
    Nato9: 450
    Nato762: 450
  # Sets what this role is supposed to look like
  model_role: ChaosInsurgency
  # sets the role name on the player to easily define who you are
  role_name: AES First Officer
  # What message is displayed for the role itself
  role_message: You are to eliminate all scp subjects
  # the amount of players that can be changed to this role when spawning setting this to -1 will make the rest of the players this Subteam
  num_of_allowed_players: 1
-
# Sets the Subclasses name
  name: spy
  # sets the subclasses HP
  h_p: 100
  # sets what this class has
  inventory:
  - GunMP7
  - KeycardZoneManager
  - Medkit
  - Medkit
  - WeaponManagerTablet
  # If you have advancedsubclassing and you want to give a specific subclass to this team, put here the name of the advancedsubclass
  advanced_subclass: spy
  # Define ammo so that this class has this ammo
  ammo:
    Nato9: 450
    Nato762: 450
  # Sets what this role is supposed to look like
  model_role: ChaosInsurgency
  # sets the role name on the player to easily define who you are
  role_name: AES Officer
  # What message is displayed for the role itself
  role_message: You are to eliminate all scp subjects
  # the amount of players that can be changed to this role when spawning setting this to -1 will make the rest of the players this Subteam
  num_of_allowed_players: 2
-
# Sets the Subclasses name
  name: rookie
  # sets the subclasses HP
  h_p: 100
  # sets what this class has
  inventory:
  - GunMP7
  - KeycardZoneManager
  - Medkit
  - WeaponManagerTablet
  - WeaponManagerTablet
  # If you have advancedsubclassing and you want to give a specific subclass to this team, put here the name of the advancedsubclass
  advanced_subclass: ''
  # Define ammo so that this class has this ammo
  ammo:
    Nato9: 450
    Nato762: 450
  # Sets what this role is supposed to look like
  model_role: ChaosInsurgency
  # sets the role name on the player to easily define who you are
  role_name: AES rookie
  # What message is displayed for the role itself
  role_message: You are to eliminate all scp subjects
  # the amount of players that can be changed to this role when spawning setting this to -1 will make the rest of the players this Subteam
  num_of_allowed_players: -1
# String values of teams MUST be lowercase to define correctly. you can define Exiled teams too! this defines who cant hurt this team
friendlys:
- aes
# String values MUST be lowercase to define correctly. this defines teams that if alive when this team wins will make the round a draw
neutral:
- mtf
- opcf
- goc
- gru
- chi
- rsc
- cdp
# String values of teams MUST be lowercase to define correctly and you can use Exiled teams too. this ends the round when none of these teams are in the round when this team is active(This is requirements due to the fact that You wouldnt want Scientist to win when MTF is here to try helping them escape. plus requirements are also for which teams are enemies and cant allow them to win)
requirements:
- scp
- tta
# Defines where this team can spawn by default it can spawn as both Chaos and NineTailedFox spawn locations
spawn_types:
- NineTailedFox
# Makes MTF cassie messages when this team spawns set it to nothing if you dont want an MTF cassie message
cassie_message_m_t_f_spawn: cassie pitch_0.6 .g3 .g3 pitch_1 the arrival of the anomaly emergency squad {nato} {unit} has entered the facility. pitch_0.96 please escort2 all scpsubjects to surface zone. pitch_1 all scpsubjects need to be secured. please wait inside of your designated evacuation shelters until this emergency has been completed. there are {SCP} scpsubjects remaining.
# Makes a Chaos cassie message when the team spawns
cassie_message_chaos_message: ''
# set this to 0 to prevent the cassie announcement for chaos
cassie_message_chaos_announce_chance: 0
# Sets where this team spawns
spawn_location: SCP106
# makes it where if this team is the latest spawn it will spawn the assigned escapees to this team if they are defined in this config
escape_change: 
- Scientist
- ClassD
color: red
# the chance this team will spawn if its been selected
chance: 50
```

Resources
----

**RoleType List**:

```cs
## SCPs
Scp173
Scp106
Scp049
Scp079
Scp096
Scp0492
Scp93953
Scp93989
## Humans
NtfScientist
ChaosInsurgency
NtfLieutenant
NtfCommander
NtfCadet
FacilityGuard
Scientist
ClassD
## Misc Roles
Spectator
Tutorial
```
**Advanced Team Creation Plugin Team Conversions**:

```
UIU Name: uiu
Serpents Hands Name: serpentshand
```


**ItemType List**:

```cs
## Keycard Names:
KeycardJanitor
KeycardScientist
KeycardScientistMajor
KeycardZoneManager
KeycardGuard
KeycardSeniorGuard # NtfCadet
KeycardContainmentEngineer
KeycardNTFLieutenant
KeycardNTFCommander
KeycardFacilityManager
KeycardChaosInsurgency
KeycardO5
## Guns/Item SCPs
GunCOM15
MicroHID
SCP207
WeaponManagerTablet
GunE11SR
GunProject90
GunMP7
GunLogicer
GrenadeFrag
GrenadeFlash
GunUSP
SCP018
SCP268
Ammo556
Ammo762
Ammo9mm
## Health Items
Medkit
Adrenaline
Painkillers
SCP500
## Misc Items
Coin
Flashlight
Radio
Disarmer
```

**SpawnLocation List:**
```cs
Normal
Escape
SCP106
SurfaceNuke
SCP012
SCP079
SCP096
SCP173
Shelter
```

[**CustomItems int List**](https://github.com/Exiled-Team/CustomItems#item-list)