> How to compile the examples?  

The examples are contained in folder $REPO/examples.
You have to add the option -DBuild Examples=ON to the cmake command.  
For example, consider that you initially compiled with:
```bash
$ mkdirbuild; cd build
$ cmake -DIqsPython=OFF ..
$ make
```

To add the examples, from the $REPO/build/ folder just run:
```bash
$ cmake -DBuildExamples=ON ..
$ make
```

Executable files are generated in $REPO/examples/bin/ folder.