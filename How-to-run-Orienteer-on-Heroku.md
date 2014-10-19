Orienteer is ready to run on [Heroku](heroku.com).

To install application in your heroku box follow [heroku instructions](https://devcenter.heroku.com/articles/getting-started-with-java#introduction). Short review:

1. Download heroku toolbelt [here](https://devcenter.heroku.com/articles/getting-started-with-java#set-up)
2. Clone Orinteer repository by ```git clone <repository URL>``` and cd to created folder
3. Login into heroku by following command ```heroku login```
4. Deploy application by ```heroku create``` and then ```git push heroku master```
5. Add web node by ```heroku ps:scale web=1```
6. Goto deloyed app ```heroku open```

Current limitations

Heroku erase all local storage during each application redeployment. That leads to requirement to use OrientDB only remotely. Heroku is based on Amazon infrastructure: so you can use AWS to host your OrientDB installation.

