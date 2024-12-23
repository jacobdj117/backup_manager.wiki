Welcome to the backup_manager wiki!

TODO:
* Add error checking for file paths existing and for file permissions
  * If output path does not exist, prompt user to either cancel the run or create the directory
* Make more resilient to other files/directories existing in the target directories
* Add help command
* Add printout of contents of target directories after copy (provide user feedback)
* Add in progress message to notify user of progress through large copies
* Add ability to list and edit configs
* Make config location be the same directory as the script
* Add support for individual files
* Refactor to use struct for sources and outputs
