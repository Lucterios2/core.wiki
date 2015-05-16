# Download Lucterios

# Instance creation
In order to create a new instance, you need to use lucterios_admin.py. This tool should be in your path after having the core and first dependencies installed.

## minimal instance creation:
`lucterios_admin.py add -n myInstance -i /path/to/my/new/instance`

this will create an instance named "myInstance" on directory "/path/to/my/new/instance" using "standard" application configuration base and sqlite as datastore.

## available options:
    parser.add_option("-n", "--name",
                      dest="name",
                      default='',
                      help="Instance name")
    parser.add_option("-p", "--appli",
                      dest="appli",
                      default="lucterios.standard",
                      help="Instance application",)
    parser.add_option("-d", "--database",
                      dest="database",
                      default='sqlite',
                      help="Database configuration 'sqlite', 'MySQL:...' or 'PostGreSQL:...'")
    parser.add_option("-m", "--module",
                      dest="module",
                      default="",
                      help="Modules to add (comma separator)",)
    parser.add_option("-e", "--extra",
                      dest="extra",
                      default="",
                      help="extra parameters (<name>=value,...)",)
    parser.add_option("-f", "--file",
                      dest="filename",
                      default="",
                      help="file name for restor or archive")
    parser.add_option("-i", "--instance_path",
                      dest="instance_path",
                      default=INSTANCE_PATH,
                      help="Directory of instance storage",)