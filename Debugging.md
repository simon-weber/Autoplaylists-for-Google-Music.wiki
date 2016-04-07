# Debugging

Since this extension is an unofficial client, things can sometimes break unexpectedly. This page can help you figure out what's going wrong.

##### Viewing your logs

The extension logs all sorts of useful information while running. To check the logs:
* navigate to chrome://extensions
* check "developer mode" at the top right
* click the "inspect views: background page" link under the extension listing. This will open a new window.
* in the new window, click the "console" tab

If there were errors or warnings, the top right-hand corner will have markings like :negative_squared_cross_mark: and :warning: respectively. If you see these, you can use the funnel button in the top-left corner and click "Errors" or "Warnings" to filter them out from everything else.

If you'd like to save the logs to a file, right click anywhere in the console and click "save as".