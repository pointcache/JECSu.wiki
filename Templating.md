Idea:
  Have a mechanism allowing to read text files in game directory and load data from them as entities on demand.

Benefits:
* example: will allow to have composition root logic depend on dynamically loaded data/entities instead of hardcoded.
* allows for dynamic replacement of an entity/component with updated one 
* human readable format, with emphasis on editability outside of editor, modding

Proposal:

1. first step would be to have a "database" like system, that scans some root directory for all files of template format, builds a database from them. 
2. the database itself must be configurable outside of editor through yaml file.
3. templates will use yaml as its a reliable serialization.
4. we will use YamlDotNet, and not unity serialization, because YamlDotNet comes with open source.
5. When system is established, expose request calls by database id 
``` csharp
  public Entity Template.LoadByName(string name) // LoadById(string id) 
```
6. work out entity construction from template/factory
7. make sure mechanism for dynamic replacement is provided
