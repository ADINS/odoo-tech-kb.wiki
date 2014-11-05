```python
_defaults = {
                `'state': lambda *a:'draft',`
                `'author_id': lambda self, cr, uid, context: uid,`
                `'letter_lang' : lambda self, cr, uid, context : context['lang']`
                }     
´´´

***
## Default date
´´´python
'sheetdate' : fields.date.context_today,
´´´
