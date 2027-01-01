Pyro is an opinionated fork of olmod.
If you run into bugs or other issues let me know in the Overload discord @luponix


VERSION HISTORY


Pyro 0.3.5
==========

New & Changed Features

  * Lower input latency
      Mouse, joystick and buttons are now read directly before the physics
      step that uses them. Input takes effect one frame earlier.

  * Lower network latency
      Client and server now send packets immediately
      and the server reads new packets directly before each physics step.

  * Lower visual latency
      New positions of other pilots' ships are drawn in the frame in which they
      arrive instead of one frame later.

  * More consistent frame pacing on clients / reduced CPU usage
      Reduces the amount of created memory garbage from 1.8 MB/s to 0.25 MB/s
      to reduce the frequency of frametime hitches caused by garbage collection.
      Fixed items that lie still keeping the physics engine busy.
      At high item counts this significantly reduces the CPU impact and improves frame pacing.

  * Reduced server CPU load
      Servers need about 58% less CPU time and ticks are spaced more evenly.

      Disables a lot of features that should not run on the server:
        UI, UI meshes, ship materials, lens flares, uconsole window
        particle systems, lights and light flashes
        renderers of ships, items and projectiles
        camera shakes and other visual effects of ships
        local input device processing, sound slots, impact marks

         [measured on an i5-3470 with 16 bots]
                                        0.3.4      0.3.5
          CPU time, % of one core:
            all threads                 66 %       28 %     -58%
            busiest thread              44 %       18 %     -59%
          memory usage                  735 MB     661 MB   -74 MB
          context switches per second   10803      3531     -67%
          packets sent per second       1528       1945     +27%
          data sent                     843 KB/s   878 KB/s +4%
          garbage                       3385 KB/s  900 KB/s -73%
          garbage collections per min   6.3        1

  * Server load indicator on clients
      The pilot HUD now shows a small server CPU load indicator in the bottom right corner
      when the server load goes above 90%.
      This can be configured to OFF, ABOVE 90% (default) or ON in the COCKPIT & HUD OPTIONS.

  * New option: PREDICT OWN ROTATION (off by default)
      New option in the multiplayer options on the LAG COMPENSATION page.
      Reduces input latency by up to 16.7 ms by extrapolating your ship's rotation one physics tick
      ahead from its current turn speed, and drawing toward that instead of interpolating one tick behind.
      Each prediction starts from the real rotation, so an error is blended out within the next tick.
      Errors above 10° snap. Only the view and your shot direction use it.
      Physics, server correction and client-side physics stay unchanged.

  * Ping-independent respawn times
      The client now tells the server early that it is ready, so the respawn is no
      longer delayed by a full round trip.

  * Postgame changes
      Ships can now be visually destroyed after the match end without affecting the score count.
      Supers now spawn in the postgame as well. No more teasing by the Siren.

  * Added UI option for the reduced HUD command
      The COCKPIT & HUD OPTIONS now have a REDUCED HUD option.
      It hides the armor, energy and ammo bars and the powerup timers.
      Before, this was only possible with the toggle_hud command.

  * German translation
      Completed and corrected the German translation of text added by olmod/Pyro.

  * Packet loss display
      The packet loss is shown next to the ping only if there is loss. -derhass

  * XP display
      The XP total is visible in multiplayer again. -derhass

  * Graphics options
      SKIP IDLE FX PASSES and COMBINE SHIP MESHES are now always on.

  * Added a small performance report to the log
      After each multiplayer match the game now writes a short report to the
      output log that shows the worst hitches, to help find issues.

  * Fixed item despawn sounds
      Item despawn sounds never worked in multiplayer and only played on the server.
      Adds a new network message to trigger the sound and the shrinking on the clients as well.

Fixes

  * Fixed a powerup staying invisible for a player after the server refused
    the pickup.

  * Fixed the singleplayer thunderbolt charge shake depending on the framerate.
    The shake torque and frequency now match the behaviour at 60 Hz.

  * Fixed the wrong rotation of other ships after packet loss. -derhass

  * Autoselect: Fixed the HUD still showing the name of the old missile after
    an automatic switch.

  * Autoselect: Fixed the selection jumping between empty missiles when no
    missile had ammo left.

  * Fixed a bug that could reset the audio buffer size setting in some circumstances.

  * Fixed a new pilot losing all mod settings at the next start.

  * Fixed a failed level download blocking the level load forever.

  * Only bots run by the server can now have the [n] BOT tag in their name.

  * Fixed your own ship having no hull and no colliders after a replay.

  * Autoselect: Fixed the HUD showing the name of the previous weapon or
    missile.

  * Fixed a new pilot starting with the autoselect, reduced HUD and hotkey
    settings of the pilot that was active before.

  * Fixed the camera shake in replays in free flight and third person.

  * Fixed an error when a team change arrived for a player that is not in the
    match.

  * Removed the confirmation page when leaving an active replay.

  * Changed the audio latency test to run at the set framerate and vsync choice
    instead of switching to a fixed one.

  * Fixed that short inputs could get lost at high framerates. This bug existed since the release of Overload.

  * Fixed very short network packets being able to stop the lobby, the match
    timer and the match end.

  * The server now accepts loadout changes only from the player that they
    belong to, and it rejects invalid loadout data.

  * Fixed one client with wrong input packets stopping all players on a server.


Pyro 0.3.4
==========

New & Changed Features

  * Audio buffer size
      In the SOUND OPTIONS you can now configure the AUDIO BUFFER SIZE
      (64 to 1024 samples). The smaller the buffer the lower the audio
      latency. Use a larger buffer if the sound starts crackling.

  * Audio latency test
      In the SOUND OPTIONS you can now start an AUDIO LATENCY TEST to use a
      microphone to measure the time from mouse click to audio playback.

  * Impact marks
      The scorch marks now fade after 15 seconds instead of 60.

  * Server bots
      The /KICKBOT command is removed. /KICK now also removes a bot.

  * Big Source Code restructure
      The olmod code is reorganized for easier maintaining and extending.
      This touches almost every feature so if you encounter bugs let me know.

  * Old game builds
      Support for Overload builds older than 1.1.1886 is removed.

Fixes

  * Fixed the fast game start not being as quick as it should be in all
    circumstances.
  * Fixed a regression in pyro: INDIVIDUAL PLAYER COLORS now also colors the
    player names in the kill feed.
  * Fixed an old bug with the sound occlusion: Each 3D sound now starts once
    instead of twice.
  * The bot table in MATCH SETUP now scrolls with the mouse wheel.
  * Fixed the chat key still being triggerable when interacting with the
    "Add Bots" Menu in a multiplayer lobby.


Pyro 0.3.3
==========

Fixes

  * Hotfix: Bots now resend their lobby ready in case of packet loss
  * The update screen now scrolls one line per mouse wheel notch instead of
    a full page.


Pyro 0.3.2
==========

New & Changed Features

  * Bots in the lobby
      The match creator can now add and remove bots in the lobby.
      ADD BOT opens a window to configure a new bot.
      REMOVE next to a bot kicks it.
      The chat commands /ADDBOT and /KICKBOT do the same both in the lobby
      and during the match.

  * Eight bot difficulties
      TRAINEE, ROOKIE, HOTSHOT, ACE, INSANE, BRUTAL, MERCILESS and NIGHTMARE.
      The number in front of the bots name indicates its tier.
      Example: [7] BOT KOWALSKI. Higher is better.
      From HOTSHOT onwards bots also pick up items during a fight. Higher
      tiers prioritize items more aggressively and notice further away items.

  * Bot presets
      Bot setups can now be saved as presets for quick changes between
      setups.

  * Bot matches
      A match with only bots left ends after 30 seconds.

  * Frame limiter
      Limits the framerate more precisely to the set target.
      Raises the framerate limiters limit to 999 and adds an input field to
      type the limit manually.

  * Performance
      Each additional player in a multiplayer match now costs less
      performance.
      Measured fps (olmod 0.5.14 / Pyro 0.3.1 / Pyro 0.3.2):
           2 players:   834 /  1105 /  1106
           3 players:   746 /  1077 /  1088
           5 players:   601 /   982 /  1051
           7 players:   545 /   911 /  1013
           9 players:   469 /   788 /   912
          11 players:   430 /   680 /   892
          13 players:   382 /   611 /   782
          16 players:   367 /   537 /   689

  * Update screen
      Slightly updated the formatting

  * Server browser
      The olmod version of a listed server updates on each refresh.

Fixes

  * Fixed a startup crash on pilot files that have no saved controllers.
  * Fixed sound occlusion: every sound was started twice even with
    occlusion off.
  * Bots keep their team when the lobby updates.
  * Restrict random bot weapons to only loadout available weapons.


Pyro 0.3.1
==========

New & Changed Features

  * Smaller download size
      New Releases shrink back from 45MB to ~4MB by no longer including the
      dependencies for the olbot.
      The dependencies now get gathered from the Overload install when the
      server starts its first match with bots.


Pyro 0.3.0
==========

New & Changed Features

  * Bots
      You can now configure Bots in your Matches. They run directly on the
      server.
      To set them up turn on the BOTS option when setting up the match
      and then go into the ADVANCED SETTINGS
      and there into the BOTS tab.
      In there you can add up to 15 bots, set the difficulty, name, weapons of
      each one.
      (requires a pyro 0.3.0 or higher server with bots allowed and
      installed)

      There are two new command line arguments to regulate bot creation on
      the server side:
          -no-bots        never run bots on this server
          -max-bots N     at most N bots per match (default is 8)

  * Advanced match settings
      Restructured the Advanced match settings into a single menu with less
      sub menu depth and ordered by category tabs:
      RULES, TEAMS, POWERUPS, LOADOUTS, BOTS, SERVER.

  * Faster startup
      Improved Overload start up time by loading multiple assets per frame.

  * Faster level loading
      Faster loading of non stock levels by reading and buffering bigger
      chunks at once before reading the individual fields

  * Demos
      Demos load faster by reading and buffering bigger chunks at once before
      reading the individual fields

  * Lobby
      The countdown before the match starts is now 3 seconds instead of 5.

Fixes

  * Fixes the logged joystick curves error on startup of dedicated servers.


Pyro 0.2.4
==========

New & Changed Features

  * Impact marks
      Shots now leave scorch marks on the walls
      They can be turned off under Options/Graphics/Advanced/ on the 4th page

  * Instareap
      Instareap is no longer a matchmode but an option match setting.
      That way it can be easily combined with every actual other mode.
      (requires a pyro 0.2.4 or higher server)

  * Massdriver rapid fire
      Additional matchsetting. allows firing the massdriver without cooldown
      (requires a pyro 0.2.4 or higher server)

  * Demos
      You can now also record Challenge mode runs.
      Added compatibility for loading old demos from before pyro releases.
      Sound effects are now muted when running in slow motion.

  * Translations
      Started work on integrating olmods all english menus into overloads
      localisation handling.

Fixes

  * The demos menu now displays when and why a demo can not be played back.
  * Reduced the mouse wheel scroll rate in the update menu to 1 line per
    scroll input


Pyro 0.2.3
==========

New & Changed Features

  * Fire while boosting
      New match setting in ADVANCED SETTINGS. Allows players to fire weapons
      and missiles while boosting.
      (requires a pyro 0.2.3 or higher server)

  * Ingame updater
      Shows progress during the update.
      New console command "pyro_install <x.x.x>" installs any published release

  * Instareap
      Adjusted default spawn protection to 1 second and it also ends
      immediatly when you fire.
      Reduced Massdriver projectile size slightly.

  * Mods menu
      Finished the layout

  * Respawn
      Restored the original spawn algorithm (server side)

  * Match setup menu
      Reworked the match setup menu. ADVANCED SETTINGS now has a scrollbar so
      it can hold more options.

Fixes

  * LB/RB on a gamepad now switch the tabs in Options->Multiplayer Options as
    in other menus. -found by Shockwave_S08
  * Picking up a cryotube no longer fills the rear view with the personnel
    mugshot picture. -found by Shockwave_S08
  * Fixes the corners of the update popup frame


Pyro 0.2.2
==========

New & Changed Features

  * Instareap
      Increased the mass driver projectile size and visual appearance.
      Firing now recoils your ship and hits throw enemy ships around.


Pyro 0.2.1
==========

Test release

  No changes. This build only raises the version number, so that updating
  from 0.2.0 can be tested.


Pyro 0.2.0
==========

New & Changed Features

  * Ingame updater
      New Pyro Releases can now be installed through the UPDATE button in the
      main menu when there is a newer version

  * Instareap
      New multiplayer mode. Every ship carries a mass driver.
      One shot kills. 1 shot per 1.5 seconds.

  * Mods menu
      Added a MODS menu that allows toggling/installing/deleting mods.
      Reachable over MainMenu->MODS. Changes apply on restart.
      Removes the -modded argument

  * Audio taunts
      12 slots instead of 6.

  * Output Log
      Reduced Logsize. Gets rid of listing every map/asset/audiotaunt/fallback
      handler

Fixes

  * Fixes the Audio taunt RELOAD button clearing and not restoring the pilots
    set taunt selection -found by Insaner
  * Fixes the console being able to open while typing in the chat window or
    entering a pilotname.
  * Fixes the console commands not accepting decimal values on non-English
    keyboard layouts
  * The Serverbrowser now falls back to "https://tracker.otl.gg/" when no
    olmodsettings.json is provided
  * Fixes Slider handler to not trigger a page flash when controlling it using
    scroll wheel input
  * Fixes custom hotkeys being able to transfer when changing the pilot
  * Fixes that opening demos with an invalid format could freeze the game
  * Sanitize spawn health message handling on the Server


Pyro 0.1.1
==========

Fixes

  * Fixes Pyro 0.1.0 servers erroring out every frame due to Server-Client
    confusion about each others capabilities.
    Caused by the name change and fatal due to Clients not sending vanilla
    server friendly packets. -found by dreawus


Pyro 0.1.0
==========

New & Changed Features

  * Replay / demo system
      Multiplayer Matches can be recorded by toggling on "Record Matches" in
      MainMenu->Demos
      Recorded Matches can be played back from every perspective or in free
      flight and at variable playback speeds.

      Keybinds:
        K             pause/play
        +             increase playback speed
        -             reduce playback speed
        Left-Arrow    go backward 5 seconds
        Right-Arrow   go forward 5 seconds
        ,             go back by one frame (16ms)
        .             go forward by one frame
        G             next player
        Shift         previous player
        M             cycle mode (first person/third person/free flight)
        H             toggle healthbars
        N             toggle control bar
        Tab           show current scoreboard

  * CPU optimization
      Worker thread clamp: Unity instantiates one worker thread per logical
      cpu core to perform engine tasks.
      In Overload on modern non laptop processors the work being done by
      those parallel threads is vastly outscaled by the amount of
      Synchronization needed between them
      (at high core counts or with high single core performance)

      Samplesize of just 8 machines:
      if you are cpu bound and if you are running a modern high core count cpu
      then limiting the amount of threads to 4 or less can yield up to a 30%
      increase in average fps and a at most 80% increase in 1% lows

      Commandline argument: -worker-cpus <n>
        default is 4, 0 restores vanilla behaviour

  * GPU optimizations
      Three new options on the 4th page of the 'Advanced Graphics Settings'
        - Disabling Cameras that exist only to display Effects or project the
          mouse cursor onto the menu curvature.
        - Combining the 40 Ship parts into a single mesh.
        - Disabling Reflections

  * Unity Qualitysettings
      Added a new third 'Advanced Graphics Settings' page that allows
      configuring the Unity Qualitysettings for latency/throughput or visual
      fidelity.
      https://docs.unity3d.com/2017.4/Documentation/ScriptReference/QualitySettings.html

  * New lag compensation mode: adaptive
      Added a new experimental lag compensation mode that is an attempt of
      blending a ballistical motion and a curved motion and the change between
      them smoothly. If you run into issues especially desync let me know.

  * Menu music
      A revival of an old mod that replaces the default menu music with
      Overloads ingame soundtracks. If you want you can also run this instead
      of the Ingame level music.
      Includes some fun non standard soundtracks like the briefing or the exit
      tracks

  * Spawn health self-handicap
      Lets you spawn with less than 100 health. Requires an updated Server.
      You can configure the health amount while playing when pressing ESC
      or outside of a match in the multiplayer options.

  * New Option for a visual Super spawn countdown
      Blends in a 10 second countdown when the first super siren sounds. This
      is opt in and can be enabled in the Multiplayer options

  * New match option: Destructible missiles
      When set allows shooting down missiles with other projectiles. The
      amount of damage needed roughly corresponds to a percentage of the
      missiles damage

  * Configurable console key
      The console key is remappable and no longer depends on the OS keyboard
      language
      Commandline argument: -console_key <chars>
      Example:  -console_key ö
      or multiple comma seperated ones:  -console_key ^,ö,c,d,e,f

  * Fullscreen toggle hotkey
      Alt+F toggles fullscreen

Fixes

  * Joining mid-match no longer wipes the death HUD of players who are
    currently dead.
  * A creeper despawn no longer drops the other projectiles in the same update
    message.
  * Overload Axis calibration no longer resets rewireds deadzone to default
    (40)
  * Joystick curves no longer bleed over from the previously selected pilot
    when creating a fresh one.
