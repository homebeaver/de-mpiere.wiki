# ... the developer way

- Clone the adempiere git like in ...
- in one big eclipse project
- there is an ant `build.xml` adempiere dir

![grafik](https://user-images.githubusercontent.com/3493126/216851467-f3cf124b-32b8-4305-821c-e35b88446522.png)

- start it
- you will trap in an ant definition problem:

```
...
     [echo] =========== Build Base
    [mkdir] Created dir: C:\Users\homeb\git\adempiere\base\build
makedir:
compile:
    [javac] Compiling 3429 source files to C:\Users\homeb\git\adempiere\base\build
    [javac] warning: target release 11 conflicts with default source release 17

BUILD FAILED
C:\Users\homeb\git\adempiere\build.xml:29: The following error occurred while executing this line:
C:\Users\homeb\git\adempiere\utils_dev\build.xml:21: The following error occurred while executing this line:
C:\Users\homeb\git\adempiere\base\build.xml:69: Compile failed; see the compiler error output for details.
```

