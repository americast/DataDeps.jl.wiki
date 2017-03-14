# **Documentation**

This project involves building a “BinDeps.jl for data” which would make the creation of data-providing packages easier. The package would make it easy to download / unzip large files and check their integrity them in a cross-platform way. Facilities for downloading specific datasets can then be built on top of this. It has been developed in Julia Version 0.5.1-pre+55 (2017-02-13 09:11 UTC) Commit 8d4ef37

## Installation
```julia
julia> Pkg.clone("https://github.com/americast/DataDeps.jl.git")
```
## Using the package
```julia
julia> using DataDeps
```
The default directory for storing datasets is `DataDeps/datasets`
## Features:-
*    ### Add dataset  
Use "DataDeps.add(`<url>`, `<name>`)" to download and unpack the dataset available at `<url>` as `<name>`. This will be saved into datasets/`<name>` inside the DataDeps package directory.  
Example usage:
```julia
julia> DataDeps.add("https://www.cs.toronto.edu/~kriz/cifar-10-binary.tar.gz", "test")
```
Alternately, "DataDeps.add(`<url>`, `<name>`,`<dir>`)" may be used where `<dir>` specifies the directory where the dataset is to be saved.
*    ### List downloaded datasets  
```julia
julia> DataDeps.list()
```
Alternately, "DataDeps.list(`<dir>`)" may be used where `<dir>` is the directory where datasets are to be looked for.
*    ### Segregate data from a dataset  
> WORK IN PROGRESS  

Separate data into input and output and store them in two arrays which may be used for training, validation or testing.
```julia
julia> x,y = DataDeps.traindata("test")
```
Alternately, "DataDeps.traindata(`<name>`,`<type>`,`<dir>`)" may be used where `<type>` is the type of input data (by default "matrix") and `<dir>` is the directory where datasets are to be looked for.