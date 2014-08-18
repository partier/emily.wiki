* Get a [Heroku](https://www.heroku.com/) account

* Get the [Heroku Toolbelt](https://toolbelt.heroku.com/)

* Open a shell, point it at your working directory

* Run `heroku login` and get all authenticated. This should add the necessary public keys to Heroku, as well as edit the git remote list to include Heroku. You can verify this with `git remote -v` and check the `heroku` URL

* IF YOU ARE CONNECTING TO AN ALREADY EXISTING APPLICATION, FOLLOW THE INSTRUCTIONS [HERE](https://devcenter.heroku.com/articles/sharing#accessing-an-app-as-a-collaborator)

Otherwise, Run `heroku create` to create a blank app on Heroku. You can [rename](https://devcenter.heroku.com/articles/renaming-apps) it now or later.


* Use `git push heroku <branch>` to push a branch to Heroku! It should fire up immediately after the push, and be located at `http://appname.herokuapp.com/`

* To gather logs, you can use `heroku log` to view the most recent 100 lines. `heroku log --tail` will keep a running log open. More logging behavior can be specified according to the [documentation](https://devcenter.heroku.com/articles/logging)

* Heroku will automatically restart the application and all dynos every time a new push is received!