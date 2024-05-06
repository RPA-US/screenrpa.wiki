# Configuring the project

1. In your `settings.py`, add the following variables
	```python
	from django.utils.translation import gettext_lazy as _
	
	USE_I18N = True
	USE_L10N = True
	LANGUAGE_CODE = 'en' # the default language of the application
	LANGUAGES = [
	    ('en', _('English')), # the available languages
	    ('es', _('Spanish'))
	]
	LOCALE_PATHS = [
	    ... # the paths to the locale folders
	]
	```
2. In the `MIDDLEWARE` variable of your `settings.py`, add `'django.middleware.locale.LocaleMiddleware'`. Make sure it is after `'django.contrib.sessions.middleware.SessionMiddleware'` and before `'django.middleware.common.CommonMiddleware'`
3. In the `TEMPLATES` variable of your `settings.py`, add `'django.template.context_processors.i18n'` in the section `['OPTIONS']['context_processors']`
5. (optional) Add a language switcher to your base template so it shows up on every page. This is an example:
	```django
	<form action="{% url 'set_language' %}" method="post">{% csrf_token %}
		<input name="next" type="hidden" value="{{ redirect_to }}">
		<select name="language" class="form-control" onchange="this.form.submit()">
			{% get_current_language as LANGUAGE_CODE %}
			{% get_available_languages as LANGUAGES %}
			{% get_language_info_list for LANGUAGES as languages %}
			{% for language in languages %}
				<option value="{{ language.code }}"{% if language.code == LANGUAGE_CODE %} selected{% endif %}>
					{{ language.name_local }} ({{ language.code }})
				</option>
			{% endfor %}
		</select>
	</form>
	```

# Internationalize code and templates

1. Write your features and test them thoroughly (obviously)
2. On code:
	1. Import the internationalization function with `from django.utils.translation import gettext_lazy as _`. The function is imported as `_` for legibility in the code.
	2. Surround all literals with the function. For example:
		```python
		if form.is_valid():
			print(_('Success!'))
		else:
			msg = _('Error validating the form')
		```
3. On templates:
	1. Import the i18n module with `{% load i18n %}` at the top of the template
	2. Surround all the text in the template with the adequate function. If the text has no variables, it can be surrounded with `{% trans "Text" %}`. If the text has variables or spans multiple lines, it must be surrounded with `{% blocktranslate %}Text{% endblocktranslate %}`. The second one can also be used without variables.
4. Once all text both on code and templates has been properly marked, run the command `python manage.py makemessages -a`. This will create all locale folders and files needed.
5. Add all newly created locale folders to the `LOCALE_PATHS` variable of `settings.py`. Locale files for code literals will be generated within a `locale` folder inside the apps folder, while template literal translation files will be generated in a `locale` folder in the root of the project.
6. On each locale folder, there will be a folder for each language, and inside a `django.po` file. This is the file that holds the translations of all literals.
7. Translate all literals in the `django.po` files
	1. Each translation is composed of the following elements
		```po
		# positions of the literals
		#: apps/templates/prefiltering/list.html:50
		#: apps/templates/processdiscovery/list.html:50
		#: apps/templates/reporting/list.html:50
		msgid "Configurations"       # original text
		msgstr "Configuraciones"     # translated text
		```
	2. To translate, fill up all `msgstr` tags with the proper translation
	3. Some tags may look like this:
		```po
		#: apps/templates/ui_elements_detection/list.html:19
		#, fuzzy
		#| msgid "Case Studies"
		msgid "Case Study"
		msgstr "Casos de estudio"
		```
		The `fuzzy` means that it has found a tag that is similar, so it suggests you that translation. The literal beneath `fuzzy` that starts with `#|` is the suggested literal, already present in the file, while the one below is the actual literal that needs to be translated. The fuzzy matching do not always work well. In the case the suggested translation is not wanted, it is enough to erase both the line with `fuzzy` and the one below, and change the translation to the one desired:
		```po
		#: apps/templates/ui_elements_detection/list.html:19
		msgid "Case Study"
		msgstr "Caso de estudio"
		```
	4. It is possible to use ChatGPT to quickly translate one of these files. A prompt that normally works is:
		```
		Please fill this .PO file with <language> translations:
		
		###

		<contents>
		```
		where `<language>` is the target language and `<content>` is the content of the file, minus the first few lines that describe its metadata. It is recommended to stage the changes of the .po file before pasting in the ChatGPT generated answer to see clearly which lines have been modified by ChatGPT, since it sometimes modifies paths or original literals. It is also recommended to revise thoroughly the output to avoid errors.
8. Once the files have been translated, run `python manage.py compilemessages` to compile the messages. They should now be visible if `python manage.py runserver` is executed and the app is set to the appropriate language.
