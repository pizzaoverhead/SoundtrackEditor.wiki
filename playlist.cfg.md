# Playlist Documentation
Soundtrack Editor keeps all information about playlists in a user-customizable 'playlist.cfg' file in the "Playlists" folder located in the KSP root directory (next to "GameData", not inside it).  
An in-game GUI allows full editing. Hand editing is also possible and can usually be effected while the game is running. However, the relevant `scene` will have to at least be exited and re-entered if current or KSP restarted.

---

## Data Format
Structure of a playlist entry. Multiple playlists appear one after the other in "/Kerbal Space Program/Playlists/playlists.cfg". Playlists earlier in the file are played before later ones that otherwise match prerequisite conditions.
<pre>playlist	// Container for each playlist
{
    name = [text]		 // ASCII characters accepted. curly braces {} ignored
    enabled = [boolean]		 // Plays if 'True' and playWhen matches (line absent equals 'True')
    loop = [boolean]		 // Repeat all tracks at least once. (line absent equals 'True')
    shuffle = [boolean]		 // Randomize track list. (line absent equals 'False')
    preloadTime = [float]	 // Load 'x' seconds before playing. (line absent equals '0')
    pauseOnGamePause = [boolean] // Pause music while game paused. Doesn't work. (line absent equals 'True')
    disableAfterPlay = [boolean] // After all tracks play once, playlist disabled. (line absent equals 'False')
    playNext = [text]		 // After all tracks play once, load named playlist. (will enable target playlist if it's disabled)
    playBefore = [text]		 // Playlist that this playlist should be played before. (none use, but works)
    playAfter = [text]		 // Playlist that this playlist should be played after. (none use, but works)
    tracks		// One to seemingly any number of tracks per playlist.
    {
        track = [text]			// name with spaces-dashes_underscores and all without.filetype
    }
    playWhen		// Set of prerequisite conditions which must all match current conditions, usually.
    {
        inAtmosphere = [ternary]	// True, False, or Either. (line absent equals 'Either')
        timeOfDay = Name1 | Name2	// Names in list separated by pipes `|`. Only the KSC scene uses
        maxVelocitySurface = [float]	// (broken)
        minVelocitySurface = [float]	// (broken)
        maxVelocityOrbital = [float]	// (can stop but not start playlist)
        minVelocityOrbital = [float]	// (can prevent playlist starting)
        maxAltitude = [float]		// (can stop but not start playlist)
        minAltitude = [float]		// (can prevent playlist starting)
        scene = Name1 | Name2		// Names in scene list separated by pipes `|`. REQUIRED or plays in all scenes.
        situation = NAME / number	// Single names in list or number codes for combinations
        cameraMode = Name1 | Name2	// Names in list separated by pipes `|`.
        bodyName = [text]		// Single name in list.
    }
}</pre>



### timeOfDay
Names in the following list, separated by pipes `|`.  
This applies only to the SpaceCentre scene and describes day/night specifically at the KSC on Kerbin.

`timeOfDay = NightAM | TwilightAM | DayAM | DayPM | TwilightPM | NightPM`


### scene
Names in the following list, separated by pipes `|`.

`scene = Loading | LoadingBuffer | MainMenu | Settings | Credits | SpaceCentre | VAB | SPH | TrackingStation | Flight | PSystem | AstronautComplex | KSPedia | MissionControl | RnDComplex | AdminFacility`

Only certain prerequisite conditions are checked in each `scene` to select a playlist.
Note, playlists have no "playWhen" conditions for "Paused: " though mod reports pause status.

Loading  
LoadingBuffer  
_(mod does not load until after KSP loading completes; cannot use)_
	
MainMenu		(F12 console "MAINMENU")
* Scene: MainMenu
Settings
* Scene: Settings
Credits
* Scene: Credits

SpaceCentre 		(F12 console "SPACECENTER")
* Scene: SpaceCentre
* Paused:  [boolean]
* Time of Day: [list]
Administration Building
* Scene: AdminFacility
Astronaut Complex
* Scene: AstronautComplex
Mission Control
* Scene: MissionControl
Research and Development
* Scene: RnDComplex

Spaceplane Hangar	(F12 console "EDITOR")
* Scene: VAB  
Vehicle Assembly Building
* Scene: VAB

Tracking Station	(F12 console "TRACKSTATION")
* Scene: TrackingStation

Flight			(F12 console "FLIGHT")
* Scene: Flight
* Camera mode: Flight, Map, External, IVA, Internal
* Paused: [boolean]
* Situation: [list]
* Orbital velocity: [float] 
* Surface Velocity: [float]
* Altitude: [float]
* In Atmosphere: [boolean]
* Nearest vessel: [named]

PSystem
_Not found_

KSPedia
_Does not register as a scene_


### situation
Name, or sum of number codes if playlist applies to multiple `situation`s.

`situation = [ LANDED, SPLASHED, PRELAUNCH, FLYING, SUB_ORBITAL, ORBITING, ESCAPING, DOCKED ]`
<pre>[  1] LANDED		-- ground contact and not PRELAUNCH
[  2] SPLASHED		-- water contact without ground contact (underwater ground contact is LANDED)
[  4] PRELAUNCH		-- only at Runway or Launchpad before moving. (Will be Kerbin InAtmosphere ~69m)
[  8] FLYING		-- no ground or water contact and in atmosphere
[ 16] SUB_ORBITAL	-- not in atmosphere and no periapsis
[ 32] ORBITING		-- have periapsis above top of atmosphere and not in atmosphere
[ 64] ESCAPING		-- no apoapsis, only periapsis, and not in atmosphere
[128] DOCKED 		-- ? docked with another craft ? (has not been found in-game)</pre>

Note that FLYING applies to any trajectory while inside an atmosphere; SUB_ORBITAL, ORBITING, and ESCAPING `situation`s only register outside of an atmosphere.


### cameraMode
Names in the following list, separated by pipes `|`.

`cameraMode = Flight | Map | External | IVA | Internal`
 * Flight	// All the various vessel camera modes in the Flight scene (Auto, Free, Locked, Orbital, Chase)
 * Map		// Used in the Map view in the Flight scene. Not used in the TrackStation scene.
 * Extermal	// UNKNOWN
 * IVA		// Used in the IVA mode in the flight scene.
 * Internal	// UNKNOWN


### bodyName
A single name from the list of celestial bodies in KSP solar system. (likely works with planet replacer mods)

`bodyName = [ Sun, Moho, Eve, Gilly, Kerbin, Mun, Minmus, Duna, Ike, Dres, Jool, Laythe, Vall, Tylo, Bop, Pol, Eeloo ]`
