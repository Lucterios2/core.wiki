_Prerequisite:_ To install Lucterios V2 and have an instance created.  
In the reste of this tutorial, we call "dev" your working instance and we suppose you want to create the module "foobar"

# Create new module
We are in the Django's world, so a Lucterios module is, in fact, a Django application using Lucterios capabilities  
So it's very simple:

`python manager_dev.py startapp foobar`

Then, you need to add and update this in your `foobar/__init__.py`:

    # -*- coding: utf-8 -*-
    from __future__ import unicode_literals
    __version__ = "my version number"
    __title__ = "my title"

To add this new module in your "dev" instance, use this command:

`lucterios_admin.py modif --name dev --module lucterios.contacts,foobar`

_note:_ If you want that foobar either in a sub package (ex `mypackage.foobar`) will require manually moved after recreating package `mypackage` and its `__init__.py`

_note:_ To be compatible to Python 2.x and Python 3.x, we recommend to add in top of each module:

    # -*- coding: utf-8 -*-
    from __future__ import unicode_literals

and to use the module `django.utils.six` to convert string value.  

# Create models
Models are mainly Django's models with some little differences.

First, in lucterios, you need to inherit of lucterios.framework.models.LucteriosModel and not Django's original inheritance

Then, to use default form generation, you need to add a few tables:

    <classname> __ showfields = {} # fields present in auto generated show form
    <classname> __ editfields = {} # fields present in auto generated edit form
    <classname> __ SearchFields = {} # fields present in auto generated search form
    default_fields = {}

You should look at "lucterios.contacts.models" to understand the syntax.

Finaly, some additionnal functions 'edit', 'show', 'can_delete', 'saving' may be added to customize specific behavior of these models.

# Create view
Here is one of the powerfull adds of Lucterios

You will have to add 1 class by action but, as long as you keep using default forms, you just need a few lines per class. example:

    @ActionsManage.affect('CustomField', 'add', 'edit')
    @MenuManage.describ('CORE.add_parameter')
    class CustomFieldAddModify(XferAddEditor):
        icon = "fields.png"
        model = CustomField
        field_id = 'custom_field'
        caption_add = _("Add custom field")
        caption_modify = _("Modify custom field")

This class and it's decorators is sufficient to add or edit a custom field in an Individual of the contact module.

- `ActionsManage.affect`: To assign the action to an accessible button to view other  
=> generic tag used: add, modify, show, edit, del, print, listing, label
- `MenuManage.describ`: To set needed right to access (class 'permission' of Django).  
    Optional parameters using to define this action like menu item (not a menu item if not define):
    - modal: FORMTYPE_MODAL or FORMTYPE_NOMODAL
    - menu_parent: parent's name of the menu item
    - menu_desc: test description of the menu item
You should check `lucterios.contacts.views_contacts` to understand the full syntax.

In those classes, inheritance is the main aspect:  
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