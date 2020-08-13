### How to compile the examples?

The examples are contained in folder `$REPO/examples/`.
You have to add the option `-DBuild Examples=ON` to the cmake command.
Consider that you initially compiled with:
```bash
$ mkdirbuild; cd build
$ cmake -DIqsPython=OFF ..
$ make
```

To add the examples, from the folder `$REPO/build/` just run:
```bash
$ cmake -DBuildExamples=ON ..
$ make
```

Executable files are generated in folder `$REPO/examples/bin/`.