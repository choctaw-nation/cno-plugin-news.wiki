# ACF

This plugin assumes the use of ACF. 

## /inc/acf/json-files
This folder stores the import-able ACF JSON for extra fields (instead of defining them in the codebase).
You will have to disable `$this->init_acf();` in `inc/plugin-logic/class-post-type-builder` constructor function.


## /inc/plugin-logic/cno-choctaw-news-custom-fields.php

Inits ACF fields and classes with php. 

## Classes (/inc/acf/objects)

The Classes escape all user-submitted input and provide a consisten, WordPress-like API (with familiar function naming conventions like `get_the_photo` and `the_photo` to `return` or `echo`, respectively).

Some of these functions are wrappers for existing WP functions: **this is by design**
