## Intro

Sometimes it is not so easy to get started with SteerSuite on windwos. The only reason being that SteerSuite is normally executed on the command line. When there are no command line parameters specified the program terminates before simulating any frames.

The easiest thing to do is to put some command line parameters into the steersim project to use during debugging. For example:  
```
-ai sfAI -testcase ../../testcases/more/circle-15.xml -config ../config_win.xml
```

This will start up and simulate a scenario of 15 social forces agents.