To create your app, make sure you’re in the same directory as manage.py and type this command:<br/>
`$ python manage.py startapp polls`<br/>

Creating models in app<br/>
1. Edit models.py<br/>
2. Activating models<br/>
In settings.py file:<br/>
`INSTALLED_APPS = [`<br/>
    `'polls.apps.PollsConfig',`<br/>
    `'...',`<br/>
`]`<br/>

3. Run migare:<br/>
`$ python manage.py makemigrations polls`<br/>
`$ python manage.py sqlmigrate polls 0001`<br/>
`$ python manage.py migrate`<br/>
※ polls is app name

