## Basic
- The version of the extension is correct
- The content of the `Details` page and the `Changelog` page is correct
- The extension will be activated if the user opens a `*.java` file or triggers any of the extension's command

## Set Checkstyle configuration
- Can set the Checkstyle configuration file in the file explorer by:
  - Right-click an `*.xml` file.
  - Select `Set the Checkstyle Configuration File`
  > Note: The menu item `Set the Checkstyle Configuration File` will not appear if the selected file is not an `*.xml` file

- Can set the Checkstyle configuration file through the VS Code command `Checkstyle: Set the Checkstyle Configuration File`
  - Select `Browse...` will open the file browser which can only select a single `*.xml` file.
  - Select `Google's Style` or `Sun's Style` will use the embeded [Google style](https://checkstyle.org/google_style.html) or [Sun style](https://checkstyle.org/sun_style.html)
 
- After setting the configuration file correctly, a notification will pop up saying success
- The setting will be saved to:
  - Workspace folder setting if there is(are) workspace folder(s) available
  - Global setting if there is no workspace folder available

## Check Code with Checkstyle
- By default, the setting `java.checkstyle.autocheck` is `true`, which means the currently active file (if it is a Java file) will be checked once:
  - The extension is activated
  - The file is opened in the editor
  - The file is saved in the editor
- If `java.checkstyle.autocheck` is set to `false`, only trigger the VS Code command: `Checkstyle: Check Code with Checkstyle` will let the extension to check the code.
- If the configuration file is not set, the extension will print related logs in the extension's output channel: `Checkstyle`

## Quick Fix
- The extension provides quick fixes for the following Checkstyle violations:
  - Blocks
    - [NeedBraces](https://checkstyle.org/config_blocks.html#NeedBraces)
    - [AvoidNestedBlocks](https://checkstyle.org/config_blocks.html#AvoidNestedBlocks)
  - Coding
    - [DefaultComesLast](https://checkstyle.org/config_coding.html#DefaultComesLast)
    - [FinalLocalVariable](https://checkstyle.org/config_coding.html#FinalLocalVariable)
    - [EmptyStatement](https://checkstyle.org/config_coding.html#EmptyStatement)
    - [MissingSwitchDefault](https://checkstyle.org/config_coding.html#MissingSwitchDefault)
    - [ExplicitInitialization](https://checkstyle.org/config_coding.html#ExplicitInitialization)
    - [RequireThis](https://checkstyle.org/config_coding.html#RequireThis)
    - [SimplifyBooleanReturn](https://checkstyle.org/config_coding.html#SimplifyBooleanReturn)
    - [StringLiteralEquality](https://checkstyle.org/config_coding.html#StringLiteralEquality)
  - Design
    - [DesignForExtension](https://checkstyle.org/config_design.html#DesignForExtension)
    - [FinalClass](https://checkstyle.org/config_design.html#FinalClass)
  - Modifier
    - [ModifierOrder](https://checkstyle.org/config_modifier.html#ModifierOrder)
    - [RedundantModifier](https://checkstyle.org/config_modifier.html#RedundantModifier)
  - Misc
    - [FinalParameters](https://checkstyle.org/config_misc.html#FinalParameters)
    - [UncommentedMain](https://checkstyle.org/config_misc.html#UncommentedMain)
    - [UpperEll](https://checkstyle.org/config_misc.html#UpperEll)
    - [ArrayTypeStyle](https://checkstyle.org/config_misc.html#ArrayTypeStyle)
- Can correct the code if user click the `Code Action` for the above quick fixes
- Errors should disappear after user applying the quick fixes and saving the file

## [Extension settings](https://github.com/jdneo/vscode-checkstyle#settings)
- Can expand additional properties by setting the `java.checkstyle.properties`
- `${workspaceFolder}` should be resolved correctly in:
  - `java.checkstyle.configuration`
  - `java.checkstyle.properties`

## Output Channel
- The extension's output channel should show logs if any unexpected errors happen, for example, invalid Checkstyle configuration file is set.

## BI (For Endgame)
- Telemetry goes to `Prod`