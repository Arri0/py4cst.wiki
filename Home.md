# Welcome to the py4cst wiki!

Py4CST is a small Python library that provides functions for controlling the CST Studio Suite (currently mostly just Microwave Studio), as well as some useful high-level tools for setting up projects and reading results. The current version is built on top of the official CST Studio Suite Python library, but is designed so that it can be adapted for another backend (such as Win32 COM) without much work.

## Motivation

The official Python library allows the user to manipulate projects, add VBA code to the history list, and read 1D results within Microwave Studio, but unfortunately there are no tools for creating structures and reading 2D and 3D results. Therefore, here comes a library that fills these gaps and provides some additional functionality.

## Overview

The library consists of several modules:
- **CST** - provides wrappers around the core of official Python library and VBA objects + additional features
- **results** - a set of tools for exporting 3D far fields and S-parameters
- **farfield_utils** - a tool for manipulating exported 3D far fields (it mainly provides a function to calculate the inner product, other operations are provided by the numpy package, since the far fields are stored as a _numpy.ndarray_ objects)
- **ffplot** - a tool for easy rendering of 3D far fields using the _matplotlib_ package
- **FFS** - module for parsing and dumping FFS (Far Field Source) files
- **installation_util** - this module can search for existing CST Studio Suite installations (currently implemented only for Windows)
- **material_library** - this tool can be used to load materials from the material library
- **material_utils** - a set of tools to easily create new materials
- **matrix_conversions** - S->S (arbitrary _Z_ref_), S->Z, Z->S, S->Y, Y->S, S->ABCD, ABCD->S, S->H, H->S
- **mesh_utils** - currently only one utility for switching to the Hexahedral mesh type
- **parameter_sweep** - custom parameter sweep that provides much finer control over the process