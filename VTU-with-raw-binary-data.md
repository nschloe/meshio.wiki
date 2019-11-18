The VTU format allows the specification of data as ASCII, Base64 binary and raw binary. If using raw binary, the resulting file will not be standard XML and cannot be read by meshio. [The VTU specification](https://vtk.org/wp-content/uploads/2015/04/file-formats.pdf) says:

> There is one case in which the file is not a valid XML document. When the AppendedData section is not encoded as base64, raw binary data is present that may violate the XML specification. This is not default behavior, and must be explicitly enabled by the user.

Note that meshio does support Base64-encoded binary data.