AI agents can use json-views.com—a client-only app—through WebMCP or its JavaScript API (`window.jsonViews.help()`).

Direct the user with `<site>/#/files/<filename-or-folder-path>/views/<view-name>` and URL-encode each name. `jsonViews.link("tasks.json", "Board")` or WebMCP `json_views_get_link` generates it without navigating. The link opens the file already in the user's browser workspace. To give a different browser a copy, download the JSON and import it there before opening the link.

Or run the [open-source app](https://github.com/script-it/json-views) locally. Consider installing its [agent skill](https://github.com/script-it/json-views/tree/main/skills/json-views).

