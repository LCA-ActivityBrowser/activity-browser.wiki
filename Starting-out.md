When starting out with the Activity Browser without first having worked with brightway2, there are likely to be a few gotcha's in relation to how Life Cycle Assessment calculations are constructed and performed.

This page aims to explain how to get started using the Activity Browser to import and organise your data, construct and run simple LCA calculations, make changes to datasets and create simple parameterized systems.

## Contents

* [Importing data](#importing-data)
* [Creating a calculation setup](#creating-a-calculation-setup)
* [Editing processes](#editing-processes)
* [Creating parameters](#creating-parameters)

## Importing data

When starting in a new project the first thing to import is the 'default data',
this data consists of the `biosphere3` database which contains a number of
 standardized biosphere flows and a large amount of pre-made
`Impact Categories` (Viewable in the 'Impact Categories' tab on the left).
The button `Add default data (biosphere flows and impact categories)` will add
these to the project.

After this is done it becomes possible to create and import databases through the `New`
and `Import` buttons next to the 'Databases:' header.

With 'New' you can create a completely empty database with any given name and
enter your own data as desired.

Clicking 'Import' will open a new window that will allow you to select how you
want to import data into brightway (and by extension, the Activity Browser).
There are three main options: 'Ecoinvent', 'Forwast' and 'Local', see below for
an in-depth explanation of these options.

1. [Ecoinvent](https://www.ecoinvent.org/), a well-known and expansive life cycle inventory database.
    * Download by login: This option will ask for a username and password and
    will use these to attempt to login to the ecoinvent website. If this
    succeeds you will be able to download the versions and kinds that are
    available to the licence the username and password has.
    * Local 7z-archive: This option expects that you have downloaded a version
    of ecoinvent from their website before and will attempt to extract the
    selected archive and import the data from there.
    * Local directory: This option will directly read `ecospold2`
    [format](https://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html)
    type files from the given directory and will attempt to import the data.
      * Do note that this option will actually work with any other kind of dataset,
      as long as it is using the ecospold2 format.
2. [Forwast](https://lca-net.com/projects/show/forwast/), a publicly available
dataset focussing on material stocks and waste amounts for the EU. Selecting
this option will download the FORWAST dataset and import it into the project.
3. Local brightway file ([BW2Package](https://2.docs.brightway.dev/technical/bw2io.html#bw2package)).
This option allows for the import of databases previously exported from
brightway, allowing for a straightforward way of sharing datasets between
users.
    * There are some validation steps when attempting to import data this way
    and in the future these will be extended in an attempt to make this method
    of database importing a lot more flexible to use.

## Creating a calculation setup

A calculation setup is the base of most of the features and functionality of
the Activity Browser, creating one is likely the second step to take after
importing or preparing some data.

You can find the `LCA Setup` tab on the right side of the window, opening it will
show a number of buttons and a drop-down menu at the top. A new calculation setup
can be created by clicking the `New` button. 

After creating a new calculation setup you can drag-and-drop activities
(technosphere processes) from their database list (Accessed by double-clicking
on any database name) into the 'Functional units' table. Impact categories can
be dragged-and-dropped from their list under the 'Impact Categories' tab into
the 'Impact categories' table for the setup.

Once a calculation setup contains at **least** one functional unit and one impact
category, it can be used to run calculations.

## Editing processes

Sometimes you want to quickly change a process to see what kind of influence some
exchange has on the impact assessment of that functional unit, or to see if
this change has some effect on the impact assessments of other downstream processes.

Editing an activity can be done **only** when the database it belongs to is
not in `read-only` mode, this mode is individually toggleable by clicking on
the check-mark for the database in the databases table on the left side.
**Take note however:** making an edit to any activity in a database will
mark that database as 'dirty', but it won't keep track of the changes themselves.
Keep this in mind when working with datasets such as Ecoinvent.

Editing an activity inside the activity browser is possible when viewing its
details. Activity details can be seen by double-clicking on any _technosphere_
activity (ie. process) in a database, this will open the `Activity Details` tab
on the right side of the window. After opening the details view of an activity,
actually editing it requires checking the `Edit Activity` check-box inside the
tab.

It is possible to change a number of things about an activity: the `location`
an activity occurs in, the `unit` of measurement for the product it produces,
even the `product name` can be altered.

Note that for the technosphere inputs and biosphere flows only the `amount` and
`formula` fields can be edited, this is because only these fields have an
actual effect on the assessment calculation.

## Creating parameters

TODO
