This wiki aims to provide an overview of all features and how to use them. However, if you are just trying out this tool, or you need to put together a test very quickly, or you simply don't want to read through all the details first, this section gives you the bare necessities to put together a simple listening test very quickly:

* [Download the tool](https://github.com/BrechtDeMan/WebAudioEvaluationTool/archive/master.zip)
* Copy the tool to a PHP-enabled web server if you have access to one. 
* Go to _[web server address]/test_create.html_ and configure your test.
* Save your test file in the folder _/tests/_.
* Your test will be live at _[web server address]/test.html?url=tests/[testname].xml_. 
If you are not using a web server, you can simulate one locally by running _python/pythonServer.py_ (requires Python), after which you can access the test at _http://localhost:8000/test.html?url=tests/[testname].xml_. 

The video below takes you through a complete, real time test setup in under five minutes. 
[![Web Audio Evaluation Tool test setup](https://img.youtube.com/vi/T_rwE6Gt9sI/0.jpg)](https://www.youtube.com/watch?v=T_rwE6Gt9sI)