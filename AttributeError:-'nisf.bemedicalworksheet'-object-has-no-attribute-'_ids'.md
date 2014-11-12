> Traceback (most recent call last):
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/http.py", line 500, in _handle_exception
>     return super(JsonRequest, self)._handle_exception(exception)
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/http.py", line 517, in dispatch
>     result = self._call_function(**self.params)
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/http.py", line 283, in _call_function
>     return checked_call(self.db, *args, **kwargs)
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/service/model.py", line 113, in wrapper
>     return f(dbname, *args, **kwargs)
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/http.py", line 280, in checked_call
>     return self.endpoint(*a, **kw)
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/http.py", line 733, in __call__
>     return self.method(*args, **kw)
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/http.py", line 376, in response_wrap
>     response = f(*args, **kw)
>   File "/home/chanon/OPENERP/odoo-git/odoo/addons/web/controllers/main.py", line 952, in call_button
>     action = self._call_kw(model, method, args, {})
>   File "/home/chanon/OPENERP/odoo-git/odoo/addons/web/controllers/main.py", line 940, in _call_kw
>     return getattr(request.registry.get(model), method)(request.cr, request.uid, *args, **kwargs)
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/fields.py", line 757, in __get__
>     record.ensure_one()
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/models.py", line 5155, in ensure_one
>     if len(self) == 1:
>   File "/home/chanon/OPENERP/odoo-git/odoo/openerp/models.py", line 5348, in __len__
>     return len(self._ids)
> AttributeError: 'nisf.bemedicalworksheet' object has no attribute '_ids'


***
Problem was caused because the button had the same name as a field !