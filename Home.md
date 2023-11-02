Welcome to the news-plugin wiki!

A simple, lightly opinionated WordPress Plugin for Choctaw News Post Types.

This plugin uses 2 CPTs, News and Boilerplates, to handle news posts, alongside ACF Pro and Bootstrap.

## Dependencies

This plugin assumes the following are already loaded in a theme:

-   Bootstrap
-   ACF Pro

## The Post Types

-   Inits cpts (news & boilerplates) with prefixes (i.e. `choctaw-boilerplates`).
-   Adds the News to default WordPress search query
-   Inits templates (`archive` and `single`) with a template part for the post preview.
-   Templates can be overriden in theme folder.
    -   Files must be located at `theme/templates/choctaw-file-name.php` where "file-name" matches the files in the plugin's `templates` folder
