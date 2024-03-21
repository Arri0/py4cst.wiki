This module provides wrappers around the core official Python library of CST Studio Suite and VBA objects documented in the CST Studio Suite Help (Automation and Scripting -> Visual Basic (VBA)) as well as some additional features.

# Interface
The root class is _Interface_. This class is used for connecting to the CST Studio Suite. After connecting to the studio, the scription (quiet) mode is activated automatically.

## Examples of usage:

### Example 1 - Simple Usage
```
from py4cst.CST import Interface

# Open or connect to the latest installed version of CST Studio Suite
ifc = Interface()
```

### Example 2 - Start Mode
```
from py4cst.CST import Interface

ifc = Interface(start_mode=Interface.StartMode.ExistingOrNew)
```
Possible start modes:
- **New** - opens a new window
- **ExistingOrNew** - connects to an existing window or opens a new one if none are already open
- **Existing** - connects to an existing window or throws an exception if none are already open

### Example 3 - Specify the version of CST Studio Suite
```
from py4cst.CST import Interface

ifc = Interface(2024)
```

### Example 4 - Specify the installation directory of CST Studio Suite
```
from py4cst.CST import Interface

ifc = Interface('C:/Program Files (x86)/CST Studio Suite 2024') # Here we can use '/' as file separator
```

### Example 5 - Putting all together
```
from py4cst.CST import Interface

ifc = Interface(2024, start_mode=Interface.StartMode.New)
```

## Quiet Mode

The interface class instance can also control and read state of the scripting (quiet) mode:

```
ifc.set_quiet_mode(True)
ifc.set_quiet_mode(False)
quiet_mode = ifc.is_in_quiet_mode()
```

## Projects

List projects:
```
proj_list = ifc.get_open_projects() # returns list[str]
print('Open projects:')
for proj in proj_list:
    print(f'- {proj}')
```

Connect to the active project:
```
proj = ifc.get_active_project()
```

Open an existing project:
```
proj = ifc.open_project('<path to the project>')
```

Open new projects:
```
proj = ifc.new_cable_studio_project()
proj = ifc.new_design_studio_project()
proj = ifc.new_em_studio_project()
proj = ifc.new_filter_designer_3d_project()
proj = ifc.new_mphysics_studio_project()
proj = ifc.new_microwave_studio_project()
proj = ifc.new_pcb_studio_project()
proj = ifc.new_particle_studio_project()
```

Close project:
```
proj.close()
```

Show current studio version:
(works after creating the project)
```
# ...
from py4cst.CST import Project
# ...

print(Project.get_version())
```

# Project
This class instance is obtained by opening/creating a project with an Interface instance.
It provides some functions for manipulating projects but also serves as a VBA Provider (interface to execute VBA code).

Activate project (for the case a different project is active in the editor, but for any VBA operations the project is activated automatically so you don't have to worry about it):
`proj.activate()`

Close project:
`proj.close()`

Get file name:
`proj.get_file_name()`

Get folder:
`proj.get_folder()`

Save project:
```
proj.save('<path of the project>.cst')
proj.save('<path of the project>.cst', include_results=False) # default True
```

Parameters:
_See examples directory in the repo._

Solver:
_See examples directory in the repo._

Editor tree items:
```
proj.select_tree_item('Farfields/ff [1]')
num_items = proj.get_number_of_selected_tree_items()
selected_item_name = proj.get_selected_tree_item()
next_item = proj.get_next_selected_tree_item()
```