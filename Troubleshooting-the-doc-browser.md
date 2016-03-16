This page collects some common errors you may get when trying to run `bundle exec rake praxis:docs:preview` or `bundle exec rake praxis:docs:build`. Remember that we only currently support Node v0.10.

## Reset the dependencies cache

The doc browser automatically installs a number of dependencies that are used to build the doc browser. If you have multiple apps running with the doc browser, this can sometimes get corrupted. You can fix it with:

```bash
cd "$(bundle show praxis)"
rm -rf lib/api_browser/node_modules/
rm -rf lib/api_browser/app/bower_components/
rm -rf lib/api_browser/.tmp/
rm -rf lib/api_browser/bower.json
```

Next time you run the doc browser, the task will take longer as it will download and rebuild these files.

