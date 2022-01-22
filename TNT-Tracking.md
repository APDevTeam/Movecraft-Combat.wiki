Due to the fact that the Spigot API has no built in event or method to track when TNT is spawned, this plugin cancels the dispense event and substitutes its own.  TNT tracking does not work if the TNT was not dispensed by a dispenser.

This *could* have unintended effects on cannon behavior, but in our testing (on 1.10.2) it has not changed anything from vanilla 1.10.2.  The plugin comes with this feature DISABLED.

This will most likely cause TNT mechanics to be different than vanilla if you are not using a Minecraft version with the same dispense mechanics as 1.10.2, you have been warned.  Also check out this issue for details on some rare anti-duplication: https://github.com/TylerS1066/Movecraft-Combat/issues/17