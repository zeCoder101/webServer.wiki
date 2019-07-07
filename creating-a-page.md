# creating a page

* create a html file in templates copying original.html
* make your web page
* go to app.py
* add the @app.route('/{pageName}') decorator
* add the @login_required decorator to make sure user is logged in to use the page
* create a new function
* add the code you wish 
* at the end of the function add return render_template('yourHtmlFileName.html')