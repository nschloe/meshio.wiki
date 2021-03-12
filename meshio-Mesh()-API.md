# meshio's Mesh API

## Nomenclature

- *Point*: a 2D planar (x,y) OR  3D volumetric (x,y,z) coordinate.  
   Also known as a *vertex* or *node*.

- *Cell*: a

   1D line segment, or

   2D planar polygon, e.g. *triangle* or *quad*rilateral (also known as a *face*), or

   3D volumetric element, e.g. *tetra*hedron or *hexahedron*

(relative to a point, a cell is a hypervolume element).  
A cell is specified by a 1D list of *indices* of its points (or corners), i.e. integer
indices into some list of points.  

## The Mesh object

A ```mesh = meshio.read(...)``` statement will return a meshio Mesh object.  
The user is free to examine, extract, and modify the contents of this object's data members (structures).   

Likewise, a user may create a Mesh object from her own data structures, using the Mesh()   
constructor, then assigning or appending further data to the Mesh *data members*.    

The Mesh object (class) has the following **data members**:

### Mesh.points

```Mesh.points``` - A NumPy 2D ndarray of point (a.k.a. vertex) coordinates.  
This is a *global* array common to all mesh entities within the Mesh object 
```
np.shape(mesh.points)
=> (npts, 2) - 2D planar (x,y) coordinates 
OR
=> (npts, 3) - 3D volumetric (x,y,z) coordinates
```
There is **no** mixing of 2D and 3D points! 


The ```Mesh(points,...)``` constructor will convert any array-like argument for
```points```, e.g.:
```
points = [
    [0.0, 0.0, 0.0],
    [0.0, 1.0, 0.0],
    [0.0, 0.0, 1.0],
]
```
into its internal ndarray type.  

### Mesh.cells 

```Mesh.cells``` - A **list []** of ```CellBlock```s.  

#### CellBlock (a meshio class)

```CellBlock``` is a ```collections.namedtuple```-type 2-tuple: ```(type, data)```
with named fields:

 -  ```CellBlock.type``` a string denoting the cell type, e.g. 'triangle', according to pre-determined strings:  
   'line', 'triangle', 'quad', 'tetra', 'pyramid', 'wedge', 'hexahedron'

-   ```CellBlock.data``` a NumPy 2D ndarray(,dtype=int) of integer indices into the ```Mesh.points``` array.   
```
   np.shape(cellBlock.data)
   => (ncells, points_per_cell)  
```
where ```ncells``` is the number of cells in the particular CellBlock,
 and ```points_per_cell``` is the number (cardinality) of point indices needed
 to specify the (Cellblock).type of cell, e.g. 3 points for a "triangle". 

The ```Mesh(points, cells...)``` constructor will convert any array-like argument for
each CellBlock's ```data```, e.g.:
```
cells = [("triangle", [[0, 1, 2]])]
```
into its internal ndarray type.  

#### Multiple ```CellBlock```s in Mesh.cells

Typically there is only one CellBlock in the list Mesh.cells, i.e.:  
```(type, indices_array) = mesh.cells[0]```

However, certain applications may find it useful to employ several ```CellBlock```s.  Also,  
a number of file formats support some sort of 'block' format.  Depending on a file_format's  
meshio.read() implementation, one might see e.g. triangle faces distributed over several  
(possibly non-contiguous) ```CellBlock```s.  (Each of their ```CellBlock.data``` arrays will/must  
share the same global index base into the common ```Mesh.points``` array).  

A convenience function to (non-destructively) merge all cells of a particular type, distributed    
across any/all ```CellBlock```s into one returned indices array or ```CellBlock``` is:
```
data = mesh.get_cells_type("triangle")
OR
cellblock = meshio.CellBlock("triangle", mesh.get_cells_type("triangle"))
```

(there is a similar function for retrieving ```cell_data```, as discussed later below)

### Mesh.point_data

```Mesh.point_data``` is a dictionary {} of key: value, i.e. the dict:  
- *keys* are the variable names (arbitrary strings), e.g. "T", "Temperature", "P", "Pressure", and
- a *value* is a NumPy 1D ndarray of corresponding (scalar) values across (assigned to each of the) ```Mesh.points```  
   (a meshio.read() for some file_format, e.g. 'Tecplot', may coerce these values to dtype=float).  

To retrieve, for example, the "temperature" of the 3rd point (of ```mesh.points```):
```
mesh.point_data["temperature"][2]
=> 273.2
```

### Mesh.cell_data

```Mesh.cell_data``` is a dictionary {} of key: value, i.e. the dict:  
- *keys* are the variable names (arbitrary strings), e.g. "T", "Temperature", "P", "Pressure"  
   (these needn't be the same variable names as for any ```Mesh.point_data```), and  
- a *value* is a **list** [] of NumPy 1D ndarray, each being  
   the corresponding (scalar) values across (assigned to each of) a ```Mesh.cells```'s ```CellBlock```.  

   The ```Mesh.cell_data['varname']``` value **list** should be the same length as the number of ```CellBlock```s  
   in the ```Mesh.cells``` list. (This is enforced by the Mesh() constructor, if used).  
   A ndarray of values (```Mesh.cell_data['varname'][i]```) for the *i-th* **list** entry should be the same length as  
   the number of cells in the corresponding *i-th* ```CellBlock``` (```Mesh.cells[i].data```).  

To retrieve, for example, the "temperature" of the 4th cell of the 1st ```CellBlock```:
```
mesh.cell_data["temperature"][0][3]
=> 300.2
```

A convenience function to (non-destructively) merge all cell_data value arrays for a particular cell type,  
and variable name, into one returned values array is:
```
values = mesh.get_cell_data("temperature", "triangle") 
```


### Mesh.point_sets

Docs coming soon...

### Mesh.cell_sets

Docs coming soon...
