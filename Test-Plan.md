## Can set checkstyle version
1. Open command palatte
2. Find and select ```Checkstyle: Set Version```
3. Verify:
    1. Can download checkstyle jar if choosing ```enter a version number```
    2. If download fails, user can click a button to open the download page
    2. Can show validation hint when entering version number
    2. Can show download progress at the left-bottom corner of the window
    3. Can show hint if the version number is invalid
    4. Can disable the invalid version number warning showing again
    5. Can set with the existing version in local if choosing the version number in the list
    6. Can set with the existing checkstyle jar in local if choosing ```browse for jar```
    7. The Checkstyle can work properly after the version is set correctly.

## Can set checkstyle configuration
1. Open command palatte
2. Find and select ```Checkstyle: Set Configuration```
3. Verify:
    1. Can work if choosing ```google_checks```
    2. Can work if choosing ```sun_checks```
    3. Can set with the existing checkstyle configuration file if choosing ```Browse```
    4. Can work if given a customized configuration file
    5. Can auto generate a property file when the configuration file contains properties, if the property has default value, skip it.

## Can turn on/off autocheck
1. Open command palatte
2. Find and select ```Checkstyle: Switch Automatic Checking```
3. Verify:
    1. Will autocheck if turning on (when save or open a java file)
    2. Won't autocheck if turnning off

## Can set Checkstyle property
1. Set the configuration file which needs property
2. (Optional) Create a property file according to the configuration file
3. Open command palatte
4. Find and select ```Checkstyle: Set Properties```
5. Verify: 
    1. If the checkstyle can work properly

## Can trigger check code with checkstyle
1. Make sure the autocheck is off
2. Open a Java file
3. Verify the Checkstyle can work properly by triggering `Check Code` through Command Palatte.
4. Verify the Checkstyle can work properly by triggering `Check Code` through File Explroer.
4. Verify the Checkstyle can work properly by triggering `Check Code` through Editor.

## Can trigger clean checkstyle violation
1. Make sure the autocheck is off
2. Open a Java file
3. Verify the Checkstyle can work properly by triggering `Clean Checkstyle Violation` through Command Palatte.
4. Verify the Checkstyle can work properly by triggering `Clean Checkstyle Violation` through File Explroer.
4. Verify the Checkstyle can work properly by triggering `Clean Checkstyle Violation` through Editor.

## Status Bar
1. Open a Java file
2. Verify:
    1. Checkstyle status icon will show at the right-bottom corner
    2. A check icon will show if no checkstyle error is found, click it will open the output channel.
    3. A bug icon will show if there is(are) checkstyle error(s), click it will open the output channel.
    4. A warning icon will show if error occurs in language server, click it will open the output channel.
    5. a pencil icon will show if the file has been edited or has not been checked, click it will trigger the command check code with Checkstyle

## Telemetry goes to prod