## Package

A package is a uniquely [identifiable](Package-Identity) set of [records](Record). The system maintains the set of available packages in the [repository](Repository).

Packages can be installed/updated on the [server instance](Server) independently. A necessary requirement of package independence is that record paths don't overlap.

Each package can be associated with post-install commands that are executed after the package could get installed successfully on the server instance.

A package can have a set of dependencies on other packages.

Technically, a packages is a full distribution of files (i.e. a ZIP file) with external metadata maintained by the Fuse Patch system. It is therefore possible to build a package without prior knowledge of what has already been installed on a server. 

