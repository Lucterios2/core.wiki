_Prerequisite:_ To install Lucterios V2 and have an instance created.  
In the reste of this tutorial, we call "dev" your working instance and we suppose you want to create the module "foobar"

# Create new module
We are in the Django world, so a Lucterios module is, in fact, like a Django application
So it's very simple:

`python manager_dev.py startapp foobar`

Then, you need to add and update this in your `foobar/__init__.py`:

    # -*- coding: utf-8 -*-
    __version__ = "my version number"
    __title__ = "my title"

To add this new module in your "dev" instance, use this command:

`lucterios_admin.py modif --name dev --module lucterios.contacts,foobar --appli lucterios.standard`

_note:_ If you want that foobar either in a sub package (ex `mypackage.foobar`) will require manually moved after recreating package `mypackage` and its `__init__.py`

# Create new models
In models module, adds your class data models. That remains Django models.

Small characteristic for the generation of view:  
I invite you to add to your model, the attached tables to describe the light 'view' 'edition', 'search' and the associated grid which fields you want to use.

    <classname> __ showfields = {}
    <classname> __ editfields = []
    <classname> __ SearchFields = []
    default_fields = []

I invite you to inspire you the module "lucterios.contacts.models" to understand the syntax.
The function 'edit', 'show', 'can_delete' may be added (optional) to customize specific behavior of these models.

The models of inheritance is possible in Django, also used Lucterios

# Create view
In views module (or views_xxx module, to sort your actions) 
Here we are in the customization Lucterios V2.

You're going to add much class as feasible action by the user.  
By default, you only need to specify them the title of the action, the icon, the associated model and the registration identification key

I invite you to use the dedicated classes below.

In the latter, you will add two designer:
- `ActionsManage.affect`: To assign the action to an accessible button to view other (add, modify, show, print, ...)
- `MenuManage.describ`: To set needed right to access (class 'permission' of Django).  

    Optional parameters:
    - modal: should the opened window be modal? default FORMTYPE_MODAL, other possibilities:

        FORMTYPE_NOMODAL, FORMTYPE_REFRESH

    - menu_parent: parent node of the menu item, default None
    - menu_desc: label of the menu item, default None

I invite you to inspire you the module `lucterios.contacts.views_contacts` to understand the syntax:

1. `XferListEditor`  
    To display the registration list of a model
2. `XferShowEditor`  
    To display (read-only) recording of the model
3. `XferAddEditor`  
    To edit (writing) a record of the model.
    Safeguard action is included in
4. `XferDelete`  
    To delete a record
5. `XferSearchEditor`  
    To display a record search window
6. `XferPrintAction`  
    To print a 'show' was associated
7. `XferPrintListing`  
    To make a list of print
8. `XferPrintLabel`  
    To make a label printing
9. `XferContainerCustom`, `XferSave`, `XferContainerAcknowledge` ..  
    They are more basic view to make customized screens.  
    95% of the modules do not have needs (at least, that's my goal)
