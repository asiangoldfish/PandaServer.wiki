This page provides details on the specific directories and how to fix the issues related to missing directories.

## List of Directory Names
- [pandahttp](#pandahttp)

## pandahttp

This directory serves as a custom module for the Panda Server. It contains files that handles tasks like HTTP requests and database management. This module is absolutely required for the server to work, otherwise the server returns an error.

To install pandahttp, use the following command:
```
panda-manager --download pandahttp
```

If this does not work, then manually create a new folder *pandahttp* at project's root directory and download the files from the [remote repository](https://github.com/PandaServer)