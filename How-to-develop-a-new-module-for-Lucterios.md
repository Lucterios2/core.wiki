_Prerequisite:_ To install Lucterios V2 and have an instance created.
In the reste of this tutorial, we call "dev" your working instance and we suppose you want to create the module "foobar"

# Create new module
We are in the Django world, so a Lucterios module is, in fact, like a Django application
So it's very simple:
`python manager_dev.py startapp foobar`

To add this new module in your "dev" instance, use this command:
`lucterios_admin.py modif --name dev --modules lucterios.contacts,foobar --appli lucterios.standard`

_note:_ If you want that foobar either in a sub package (ex `mypackage.foobar`) will require manually moved after recreating package `mypackage` and its `__init__.py`

# Create new models

# Create view