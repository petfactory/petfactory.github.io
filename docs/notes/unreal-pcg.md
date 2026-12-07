---
title: "Unreal - PCG"
date: 2026-11-27T00:00:00+01:00
description: "An overview of PCG in Unreal Engine 5.8.4+"
template: "notes.html"
tags:
    - Unreal
    - PCG
---


## Simple Landscape PCG

* *Plugins*
    * Procedural Content Generation Framewoek (PCG)
    * Procedural Content Generation Framewoek (PCG) Geometry Script Interop
        * Required if we want to sactter on meshes
* *Create a Landscape*
    * Switch to Landscape Mode (Shift 2)
    * Click create
    * Switch backto selection mode
* *Create a PCG Graph*
    * PCG Graph
        * The "Master" graph
    * PCG Graph Instance
        * An "Instance" of a PCG graph
    * Create an Empty PCG Graph
    * Drag & Drop into level
* *Setup the PCG*
    * Add a *Get Landscape Data* node
    * Add and connect a *Surface Sampler* node
        * Settings > 
            * *Points per square meter* : The denisty of the points
            * *Point Extents* : The bounds of each point
            * *Loseness* : Randomizes the position. 0 means in the center and 1 anywehere inside the full cell size 
    * Press *D* to debug the points in the level
    * Press *A* inspect the attributes in the PCG
        * It will also display the points in the viewport of the PCG
    * Add a *Transform Points* node
        * Note that be enabling *Absolute Rotation* the slope of a landscape or mesh will not affect the rotation. Useful if you want a tree to grow straight up nit on the normal of the slope.



## General tips

* *Self Pruning*
    * Removes overlapping points in the same data stream
        * The Bounds controls what is considered to overlap
* *Difference*
    * Can remove overlap from separate data streams
    * Settings > Density Function : Binary
* *Graph Parameter* to control the scale attribute
    * Add a graph parameter
        * Call it stone_scale, make it a float
    * Add a Multiply node
        * Connect a pin from the graph the *In A* input 
        * Add the stone scale parameter to the graph
            * Start typing stone_ -> Get stone_scale
        * Connect the parameter to the *In B* input
        * Set the input sources
            * Input >
                * Input source 1 -> $Scale (you can use thg + > Point > Scale)
                * Input source 2 -> stone_scale
            * Output -> $Scale
        * Connect the output of the multipler to the rest of the graph

        
### Inspect data

!!! TIP "Preview data in the PCG graph viewport"
    - Add a *Bounds Modifier*
    - Set *Settings > mode* to *Set*
    - min (-50, -50, -50) max (50, 50, 50)
    - Inspect (A) This will show the points in the viewport 

### cvar

!!! info "Useful Console Variables - cvar"
    - [ ] If meshes dissapear when you zoom out
        - r.RayTracing.Geometry.InstancedStaticMeshes.Culling 0


## Transform PCG with actor transform

!!! info "You probably want to move the PCG points with the actor transform"

* Add *Get Actor Data*
    * *Data Retrieval Settings > Mode* : Get Single Point
* Add a *Copy Points* node
    * connect the output of the *Get Actor Data* to the *Target* input of the *Copy Points* node
* Connect the output from the *Load Alembic* node to the *Source* input of the *Copy Points* node
* Connect the *Out* output of the *Cop Points* node to the "rest of the graph"
* Note!
    * If you do not want the seed to change when the actor is moved (like when you are using poisson sampling)
    * make sure to set the *Settings > seed inheritance* to *source* on the *Copy points* node


## Add blueprint variable to control pcg graph


!!! info "How to add a blueprint variable and use that in PCG"

* Open up the blueprint that holds our PDG graph.
    * Add a variable, lets call it "global_scale"
        * Set the type to float
        * Make it public
        * Set default value and slider min max (optionally value range)
    * Compile and save
* Open up the PDG graph
    * Add a *Get Actor Property* node
        * Set the *Settings > Property Name* -> "global_scale"
        * Set the *Settings > Output Attribute Name* -> "global_scale"
    * Then you can use the Output and connect to whaterver you want to control

<!-- 
* Add a *Multiply* node
    * To Input *In A* connect the points comming from the alembic point cloud 
    * To Input *In B* connect the output fromn the Get actor property node
-->


## PCG spline mesh

!!! info "How to setup a spline mesh in PCG"

* Add a blueprint and open it
    * Add a spline component
    * Add a PCG graph
    * Add a variable called "static_mesh"
        * Type: *static mesh object reference*
        * Make it public
    * Add a variable called "material"
        * Type: *material instance object reference*
        * Make it public
* Open the PCG graph
    * Get the spline component from the blueprint
        * Add *Get Spline Data* node
    * Sample the spline and create a new spline
        * Add a *Spline Sampler* node
            * Conect the output from get spline data node to the *spline* input of the spline sampler 
            * Set the *Settings > Mode* to *Distance*
            * Set the *Settings > Distance Increment*
                * Here we can set a length
                * Note we will later drive this with the length of the current mesh
        * Add a *Create Spline* node
            * Connect the output of the spline sampler to the input
            * The reason we build a "spline again" is because the mesh will be stretched between the spline control points, and by diving the origimnal input spline we can make sure each segment is adjusted to the length of the input mesh
    * Get the "static_mesh" variable and set attribute
        * Add a *Get Actor Property* node
            * Set the *Settings > Property Name* to "static_mesh" (the same as in the BP)
            * This will get the "static_mesh" variable and will set the mesh
        * Add a *Add Attribute* node
            * Connect the *Out* from the *Create Spline* node to the *In* input of the *Add Attributes* node
            * Connect the *Out* from the *Get Actor Property* node to the *Attributes* input of the *Add Attributes* node
            * Set *Settings > Input Source* to "static_mesh"
            * Set *Settings > Output Target* to "static_mesh"
    * Get the "material" variable and set attribute
        * Add a *Get Actor Property* node
            * Set the *Settings > Property Name* to "material" (the same as in the BP)
            * This will get the "material" variable and will set the mesh
        * Add a *Add Attribute* node
            * Connect the *Out* from the "static_mesh" *Add Attribute* node to the *In* input of the *Add Attributes* node
            * Connect the *Out* from the *Get Actor Property* node to the *Attributes* input of the *Add Attributes* node
            * Set *Settings > Input Source* to "material"
            * Set *Settings > Output Target* to "material"
    * Spawn the spline mesh
        * !!! warning "warning: Failed to attach the component, check logs"
            * If you get this warning you can resolve it by:
            * Making sure that the *Spline Mesh Descriptor > Mobility* matches the mobility of the efault scene root of the containing blueprints mobility to *Static*
            * You could also set the spline component mobility to match
        * Set the static mesh and material from the attributes we added:
            * Expand the *Spline Mesh Override Descriptons*
            * Click the + to add 2 elemnents
                * Index 0 - Static Mesh
                    * *Input Source* : *static_mesh*
                        * This is the variable we used for the static mesh
                    * *Property Target* : *StaticMesh*
                        * This is the name we need to use to target the static mesh
                * Index 1 - Material
                    * *Input Source* : *material*
                        * This is the variable we used for the material
                    * *Property Target* : *OverrideMaterials*
                        * This is the name we need to use to target the static mesh
    * Set the length of the soline segmnet based on the mesh
        * Copy the *Get Actor Property* node that we use to get our mesh
        * Add an *Attribute Set To Point* node
            * Connect the output of the get actor propert to the input of the attribute set to point
        * Drag out from the output pin (of the attribute set to point) and release in the graph
            * Add a *Bounds From Mesh* node
        * Drag out from the bounds from mesh and add a *Subtract* node
            * connect the output to *InB* as well
            * As Input Source 1 : $BoundsMax.x
            * As Input Source 2 : $BoundsMin.x
            * Note that we can click the *+ > Point > Bounds Max*
                * and then add ".x" at the end to just get the x value
            * Set the *Output > Output Target* to "dist" (or name it whatever you like)
        * Now we want to get the Attribute "dist" so that we can use it to set the "Distance Incrememnt"
            * If you inspect the "Subtract node" you can see that it is of type *PCGPointArrayData* and that the attributes "lives" on the points
            * We want to extract the attributes
            * Add a *Point To Attribute Set* node
                * If you inspect you will se that the data type now is *PCGAttributeSet*
                * You will also see that we have 2 attributes, "static_mesh" and "dist"
                * We now want to extarct only the "dist" attribute
            * Add a *Delete Attributes* node
                * change the *Settings > Operations* to "Keep Only Selected Sttributes"
                * Set the *Selected Sttributes* to dist
            * Now we can connect the output of the *Delete attributes* node to the *Distance Increment* of the *Spline Sampler* node
                * You probably need to expand it to be able to do the connection

        

## Density & Noise

!!! info "Notes on how to create density"

* *Spatial Nose*
    * Set the *Transform > Scale* : to a higher value to see smaller noise patterns
    * You can also increase *Contrast* to see the values more clearly
* *Height to Density*
    * A dedicated PCG node does not yet exist for this so we use:
    * Add a *Execute Blueprint* node
        * Template > Blueprint Element Type : *Height To Density*
    * The we need to set the *Gradient offset* and *Gradient Scale* to get the interval we need
* *Normal to Density*
* Add multiple sources of density
    * We use an *Add* node
        * Note ste the input source 1 & 2 to $Density
        * This defines what to add
 


## Spawn static mesh on static mesh

!!! info "Spawn static mesh on static mesh"

* Create a PCG
    * Create points on mehes
        * Add a *Mesh Sampler*
            * Get the mesh shape to sample on
                * Settings > Mesh : set the mesh (from the content browser)
            * Set the sampling method
                * Settings > Sampling Method : Poisson Sampling
                * Poisson Sampling > Sampling Options
                    * Set radius
                    * Max Num Samples
                    * etc
        * Get the actor transform in the level
            * We do this to get the transform of the mesh to sample
            * Add an *Get Actor Data* node
                * Actor Selector Settings
                    * > Actor Filter : *All World Actor* 
                    * > Actor Selection : *By Tag* 
                    * > Actor Selection Tag : *my_cool_tag* 
                        * Note that the mesh we sample should exist in the level
                        * And have the tag we specified (in ths case my_cool_tag)
                    * > Select Multiple : Enabled
                        * This must be enabled if we want to spawn on multiple instances of the mesh
                        * They all need to have the tag 
                * Set the retrival mode
                    * Data Retrieval Settings > Mode : *Get Single Point*
        * Combine the mesh shape and transforms
            * Add a *Copy Points node*
                * > Connect output of Mesh Sampler > Source  
                * > Connect output of Get Actor Data > Target
    * Modify the points
        * Add a *Bounds Modifier*
            * Settings > Mode : *Set* 
                * This is important if we want to set
                * The default is *Scale* which will scale the incomming values
                * Set the bounds min and max
        * Add a *Transform Points*
            * Set rotation, scale etc
        * Add a *Self Pruning*
            * This will remove overlapping points
            * Note that this is using the bounds to detect overlap
            * So inspect the incomming bounds to debug
    * Spawn the meshes
        * Add a *Static Mesh Spawner*
            * If we want to specify directly on the node which meshes to use
                * Set the  Mesh Selector > Mesh Selector Type : *PCGMeshSelectorWeighted* (the default)
            * Add mesh
                * *Mesh Entries* click the + to add
                    * Index[0] > Descriptor > Static Mesh : set the mesh

## Spawn Megaplants on Meshes

!!! info "Spawn Megaplants on Meshes"

* Use the same setup as the *Spawn static mesh on static mesh*
    * But remove the *Static Mesh Spawner*





## PCG strategy

!!! info "How to plan a PCG environment"

* On load assets
    * Larege assets
    * We need/want to see in the distance
* Runtime assets
    * Dense
    * small rocks
    * grass


<!-- 
# Struct

* Create a struct
    * Lets call it "F_vce_mesh"
    * add 2 varaibles
        * name: mesh type: Static Mesh (object reference)
        * name: mesh_id type: Integer


# Blueprint Primary Data Asset

* Create a blueprint
* expand the all classes, start typing "prima" selct *PrimaryDataAsset*
* call it "BP_vce_data_asset"
* open the blueprint and add a variable called "mesh_data"
    * set the type to the *F_vce_mesh* we just created
    * make sure it is public
    * Set the varaible type to an array

# Data asset

* create a Data Asset
    * rmb conntent browser, start typing "data a..." select *Data Asset*
    * in the *Pick class for data asset instance* select the *BP_vce_data_asset* we just created
    * call it "DA_vce_mesh"
* open up the data asset add a few array elements
    * set the mesh id to 0, 1, 2 etc or what you need
    * select the Static meshes you want to use
    * save the data asset


# PCG & Blueprint

* Root PCG blueprint
    * First we create a blueprint that will hold our PCG graph
    * Create a Blueprint
        * Base class Actor
        * Lets call it "BP_vce_pcg_actor"
        * open the blueprint
        * in the component add a PCG component
        * select the PCG component, and in the details pane scroll to Instance
            * In the dropdown select *Create New Asset* : PCG Graph
            * save it somewhere good and give it the name *PCG_vce_graph*
        * compile and save the blueprint
        * add the blueprint to the level


* Edit the PCG
    * open up the pcg
    * add a *Load Alembic* node 
    * Set the file path on the *Alembic File Path* to point to the alembic file exported from Houdini
    * select the *Load Alembic* and press *D* you should now see some debug points in the viewport
    * To set the transform to work with Houdini coordinates in the *Setup from Standard* dropdown select "City Sample"
        * this will populate the Attribute mapping position, scale & orient
    * also set the *Debug > Scale Method* to *Absolute* to be able to set Point Scale
        * set the point sacle to 0.2


* Make use of the Data asset
    * Open up the PCG graph
    * make sure *Graph Settings* is selected in the top bar
    * in the details pane go to instance > Parameters and click the + to add a new property
        * Change the name of the parameter to "DA_vce_mesh"
        * Set the type to *BP_vce_data_asset* and make it an object reference
        * Click the dropdown (that should say None) and select the *DA_vce_meshes* (which is based on the BP_vce_data_asset blueprint)
    * Then we can get the data asset parameter
        * in the pcg graph, RMB click > Graph Parameters: select *Get DA_vce_meshes*
    * Add a *Get Property From Object Path*
        * Connect the output of the *Get DA_vce_meshes* to the input of the input of the *Get Property From Object Path* node.
        * Set the *Property Name* to "mesh_data" -> the name of the variable we created in the *BP_vce_data_asset* blueprint (that we used as a base for our Data Asset)
        This varaible has the data type of the *F_vce_mesh* struct that has mesh_id and mesh variables.
        * To inspect the data asset we can select the *Get Property From Object Path* and press A
            * If you do not see anything in the inspection (geometry spreadsheet) make sure you select the PCG graph in the bottom left side (and the the BP parent is not selected)

* Spawn static mesh by mesh ID
    * To be able to use the mesh_id stored on the alembic points we need to add a *Match and Set Attributes* node
        * In the pcg graph RMB > and start typing "matc..." select *Match And Set Attributes*
        * Then we need to select which attribute to match and set
            * Settings > Match Attributes : Enable it
            * *Input Attribute* : "mesh_id"
            * *Match Attribute* : "mesh_id"
        * Connect the output of the *Load Alembic* node to the *in* input of the Match And Set Attributes node
        * Connect the *Out* output from the *Get Property From Object Path* node to the *Match Data* input of the Match And Set Attributes node.
* Staic Mesh Spawner (by attribute)
    * In the PCG graph create a *Static Mesh Spawner*
        * Set the Mesh Selector > Mesh Selector Type : *PCGMeshSelectorByAttribute*
        * Set the *Attribute Name* : *mesh* (as it is called in the Data Asset, named in the Struct)
        * Connect the output of the *Match And Set Attributes* node to the *In* input of the *Static Mesh Spawner* node.


# override materials

* With the static mesh spwaner selected, in the details pane
    * Mesh Selector > By Attribute Material Overrides
        * Add an item to the array, in our stuct that we based our data asset on we callled the variable "material"
        * through the attribute "material" we can get the path to the material (as set in the data asset)
        * in our case we called it "material"


# per instance data

* With the static mesh spwaner selected, in the details pane:
    * Instance Data Packer -> Instance Data Packer Type -> *PCGInstanceDataPackerByAttribute*
    * Add item to the array, then select the name of the attribute to use as value
        * to do, add more attributres an test to load them
    * Then we can use the *Per Instance Custom Data* node in the Material to access the data.
        * note that we access the data with the index in the array






# set alembic path on the root BP actor node

* Open up the "BP_vce_pcg_actor" blueprint
    * add a variable to the "BP_vce_pcg_actor"
    * call it "alembic_filepath"
    * set the data type to *File Path*
    * make sure it is public
    * Set the category to something that makes sense (this is optional, but nice to organize)
* open up the PCG graph "PCG_vce_graph"
    * add a *Get Actor Property* node
    * set the Settings > Property Name : alembic_filepath
        * this will get the alembic_filepath varaible from the BP actor
*  On the load alembic node expand the inputs by clicking on the downwards arrow at the bottom
    * connect the output from the *Get Actor Property* to the *FGile Path* in put on the Load Alembic node

# add a button to regenerate the PCG graph on the root BP actor node

* Open up the "BP_vce_pcg_actor" blueprint
    * add a function, call it "Regenerate PCG"
    * with the finction selected, enable Graph > Call in Editor
    * drag in the *PCG* component to the newly createed function
    * drag out from the PCG output pin and release in the graph
        * add a generate function
        * start tyoeing "gen..." sekect PCG > Generate
        * enable *Force*
    * Connect the pitput pin from the custom function "regenerate_pcg" to the inpout exec pin on the "Generate" node





# still todo!!!!

* open up the blueprint
    * Add a variable, call it "global_scale"
    * set the type to *Float* and make it public
    * with the variable selected, in the details pane set TheVariable > Category : "VCE" (or whatever makes sense to you)

https://www.youtube.com/watch?v=tmGduvvj03g



-->