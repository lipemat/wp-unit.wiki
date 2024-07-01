Version 4 has diverged from the WordPress core upstream. While the majority of functionality from WP core was maintained, some rarely used functionality was removed. Going forward, updates to the WP core upstream will not be merged in unless a specific feature is desired, in which case the single feature will be manually ported into this project.

# Migrating From Version 3

## The `data` directory no longer exists.
This library no longer includes the testing data from WP core.

If you are using items from the `data` directory, you will want to copy them into your local test suite and update the paths using them. 

## Trac Functionality Has Been Removed
* The `multisite.xml` config has been removed.
* All methods related to "trac" or "tickets" have been removed from `WP_UnitTestCase_Base`.
* The `\TracTickets` class has been removed.

## PHPUnit 5 & 6 Is No longer Supported
Use PHPUnit 7 or above.

## Minimum Required WP Core Version Now 6.1
No code was changed to update the minimum so it is possible it may work on older versions. We are no longer going to actively support versions before 6.1.

## Random Utility Methods Removed from `WP_UnitTestCase_Base`

- The file related methods were moved to a new `\Lipe\WP_Unit\Utils\Files` class.
- The `remove_add_uploads` methods were moved to a new `\Lipe\WP_Unit\Traits\RemoveUploaded` trait.

#### Removed Methods
1. `prepareTemplate`
2. `temp_filename`
3. `unlink`
4. `rmdir`
5. `delete_folders`
6. `prepareTemplate`
7. `scandir`
8. `_microtime_to_float`
9. `delete_user`
10. `_make_attachment`
11. `update_post_modified`
12. `text_array_to_dataprovider`
13. `skipOnAutomatedBranches`


