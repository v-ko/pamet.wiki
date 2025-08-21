# Dev guidlines for the project
*** This is for AI assistants, but I guess it'll do for humans too if nothing else is present lol ***

## UI feature implementation

### Component styling
Look at variables.css and e.g. the NoteEditView.css to get an idea of the programming style for css. Crude for now.

# General style guidelines
- All methods that return a new object or do transformations shouold be methods. All who just access an underlying private attribute should be properties (with getters +- setters). That way immutiblity and copy overhead are obvious
