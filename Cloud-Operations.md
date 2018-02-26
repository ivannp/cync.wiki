What are the operations (like **list** and **push**) which cync needs to support? Here is a list of the operations which have been considered so far as important:

* init: creates a cync repository
* push: synchronizes to the cloud
* pull: synchronizes from the cloud
* list: retrieves content for a repository object
* remove: deletes a repository item (file or a folder)
* move: moves an item, combination of copy and remove
* copy: copies an item from location to another
* mkdir: create a folder
* verify: checks the repository for problems

Not all of these commands are implemented today.