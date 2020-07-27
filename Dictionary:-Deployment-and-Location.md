# deployment and location of dictionaries

Currently dictionaries are deployed in several ways, not well documented. The dictionaries are not always easily editable and may be incompatible. Here we suggest a more structured approach. Please comment.

## current structure
Currently (2020-07) dictionaries are addressable by:
* **resources** . These are accessed from within `ami` as resources in the classpath. This makes them relatively easy to locate by name, but very difficult to locate, index, search, edit, copy. This is the commonest way of current use but theye are essentially readonly except for ami developers. Their main advantage is that they can be bundled in a jar, but they take up space.
* **local files**. This is the primary way of developing personal dictionaries. It's flexible but requires the user to know absolute or relative filenames. 
* **dictionary directory**. Distribution of all "approved" dictionaries as (nested) directories. This requires the user to provide the 
address of the directory, or for the program to have a symbol (e.g. from environment variables, such as $DICTIONARY_TOP.
* **URL**. read the dictionary from a (public) URL. Only useful for single dictionaries (unless we develop an index system).

## criteria for a new system

### symbols where possible
Users are used to simple names such as `country` , `funder`. This will require an address resolver (e.g. one or more root directories or URLs).

### cascading
A symbol can be matched in more than one place. A typical priority could be:
* personal dictionary
* builtin dictionaries
* 
