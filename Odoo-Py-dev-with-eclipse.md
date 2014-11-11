When starting odoo v8 in Eclipse / pydev - the server uses port 8072 and then blocks[odoo forum](https://www.odoo.com/nl_NL/forum/help-1/question/odoo-8-debug-error-64328)`

The current workaround - for debug is :

In /opernerp/__init__.py are these lines at start.

´´´ṕython
if sys.modules.get("gevent") is not None:
    evented = True
´´´

Comment these lines and will work