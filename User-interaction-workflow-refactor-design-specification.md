This document describes my plan for the new division of labor between the pieces of sjb-tools. The three files, main.py, fileio.py, and classes.py will each represent a distinct area of labor in the program.

fileio.py will be renamed to storage.py

The basic division of labor is:

- main.py: user-interaction and workflows
- storage.py: object saving/loading, knowlege of directory structure, object validation
- classes.py: object manipulation methods

## Design Philosophy
### classes.py
 - low-level object representation and manipulation
 - agnostic to file system or object storage
 - however, has methods to define writable representation of objects (JSON serializations)
 - does some validation such as checking if items being added already have IDs after initial load, and checking if items being marked complete are already completed.
 - defines top-down methods to validate entire Lists that are the source of truth for when a list is "valid"

### storage.py
 - when saving files, it will create directories as needed
 - stores knowlege of where/how files are stored.
 - from external perspective, only does four things:
   - loads classes.py objects from file
   - saves classes.py objects to file
   - creates new empty classes.py object files
   - deletes classes.py object files
 - internally, it is responsible for calling the validation methods defined in *classes.py* before saves and after loads.
 - throws many exceptions that we should catch and handle (file not found, permission error, validation error, etc).

### main.py
 - here is the "meat" of the workflows.
 - handles all user interaction
 - users methods in *classes.py* operating on objects obtained via *storage.py*
 - all desired user-interaction and safeguards like prompting before removal, adding new tags, creating new files happens at this level.

## Desired Workflows

I'll write out the desired workflow for sjb-todo 'show', 'add', and 'remove' since these represent a good range of potential behaviors.

### Show
Suppose the user calls show with a specific list and search params, e.g. `sjb-todo show -l somelist --tags tag`. The desired behavior is:

- *main.py* requests the list object given by "somelist" from *storage.py*
- if the list does not exist,
  - *storage.py* raises a ListNotFoundException
  - *main.py* catches this exception and displays "no list found with that name" message.
- if the list does exist, *storage.py* returns the loaded object to *main.py*
- *main.py* requests a list of items from the list matching the search criteria using methods defined in *classes.py*
- *main.py* calls *display.py* to properly display these items to the user.

### Add
Suppose the user calls add with a specific list, e.g. `sjb-todo add -l somelist 'a new todo' --tags newtag`.
The desired behavior is:

- *main.py* requests the list object given by "somelist" from *storage.py*
- if the list does not exist,
   - *storage.py* raises a ListNotFoundException
   - *main.py* catches this exception and prompts the user if they would like to create it?
    - if yes, then *main.py* calls `create new list` from *storage.py* which creates a new empty list file and returns it. 
      - at this point, *main.py* continues with returned object as if list existed in the first place
- if the list does exist, *storage.py* returns the loaded object to *main.py*
- *main.py* checks if the tags of the object it is adding are new. If so, then it prompts the user to continue (maybe skip this step on new object via flag).
- If user says yes, then *main.py* calls on *storage.py* to save the list.

### Remove
Suppose the user calls remove with a specific list, e.g. `sjb-todo remove -l somelist ID`.
The desired behavior is:

- *main.py* requests the list object given by "somelist" from *storage.py*
- if the list does not exist,
  - *storage.py* raises a ListNotFoundException
  - *main.py* catches this exception and displays "no list found with that name" message.
- if the list does exist, *storage.py* returns the loaded object to *main.py*
- *main.py* requests object to delete using method in *classes.py*
- *main.py* displays the object and asks user if they would like to continue
- if user says yes, *main.py* removes the object using methods defined by *classes.py*
- finally, *main.py* calls on *storage.py* to save the list

## Validation
Validation is done by methods defined in *classes.py* at the `ItemList` level. These methods are called by *storage.py* immediately after loading an object or immediately before saving an object.


