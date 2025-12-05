This page gather recorded questions and issues. It will be updated accordingly.

## How to list post-processor arguments?
In the *Job Edit* pane, in the *Output* tab, move your mouse over the *Arguments* field. A tooltip will appear with the allowed arguments.

## I use FreeCAD < 1.0, is this postprocessor working?
Probably not as the API has changed a lot with FreeCAD 1.0. You can use the old version of this postprocessor from [old branch](https://github.com/clsergent/Snapmaker2Postprocessor/tree/old).

## I want to use the 200W module
Add argument `--toolhead=200W_CNC` for this module. The 50W toolhead can be used with `--toolhead=50W_CNC`.

## How to add a post-processor argument?
In the *Job Edit* pane, edit the *Arguments* field of the *Output* tab to add arguments, separated by a space:

<img width="600" alt="job-edit-pane" src="https://user-images.githubusercontent.com/26023096/231083378-75093fa7-08b5-4770-97c0-6988ab3bf79b.png">


Alternativly, argument list can be modified using the *Post Processor Args* field of the Job interface:

<img width="500" alt="property-list" src="https://user-images.githubusercontent.com/26023096/221168150-579a71b9-66ad-4874-93a8-b3a07882ff05.png">


## I encountered this warning: `G0: negative or null speed provided (0.0)`
No valid (ie. positive float) rapid speed was provided. Rapid speeds are used to quickly move the toolhead in air.

Vertical and horizontal speed can be set up for each job in the sub-tab **Default values** of the **Tools** tab:

  <img width="400" alt="tools-tab" src="https://user-images.githubusercontent.com/26023096/210830134-4ecbf6f0-dd8b-464e-b7b6-b1b93955928e.png">

## I encountered this warning: `G1: negative or null speed provided (0.0)`
No valid (ie. positive float) feed speed was provided. Feed speeds are used while the toolhead is working.

Vertical and horizontal feed speed (and spindle speed) can be set up for each tool in the sub-tab **Tools** of the **Tools** tab:

  <img width="500" alt="tools-tab" src="https://user-images.githubusercontent.com/26023096/213749983-3b8927ae-22a5-4a54-bf82-fba72424b8c7.png">

## How to use the post processor without requiring FreeCAD GUI?
Add `--no-gui` argument to use the post processor without any call to the FreeCAD GUI. It will however disable thumbnail generation (equivalent to `--no-thumbnail`), and jobs referencing may fail.

## The generated `.nc` file is not recognized by my Snapmaker machine
Change the extension to `.cnc`.