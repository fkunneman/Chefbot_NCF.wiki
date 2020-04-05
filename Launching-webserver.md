# Launch webserver

Use the following commands to launch the webserver for Chefbot from a terminal window:

1. ``./ngrok http 8000``

2. If you don't have a persistent subdomain, inspect the terminal from where you launched ngrok and change the variable ``ALLOWED_HOSTS`` in ``smoothbot/settings.py`` line 29 to your current ngrok forwarding url (without ``https://``)

3. ``python3 manage.py runserver``

4. goto your Dialogflow agent, and also change the random name ngrok assigned in the fullfilment webhook.