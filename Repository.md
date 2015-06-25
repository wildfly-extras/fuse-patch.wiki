## Repository

The repository maintains the set of available [packages](Package) that can be installed on the target server.

The repository applies a set of consistency policies every time a package is being added. This guarantees that packages which are naturally unaware of other available packages are still valid in the context of all other available packages in the repository.

Adding a package can be as simple as adding a full distribution ZIP file to the repository.