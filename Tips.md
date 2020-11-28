開発中に直面した問題・解決策をざっくりと


## Ubuntu 20.04にpyaudioが素直に入らない
`$ python -m pip install -r requirements.txt`とかすると、以下のようなエラーが出力
```
Building wheel for PyAudio (setup.py) ... error
  ERROR: Command errored out with exit status 1:
   command: /home/yuasabe/Developer/JPHACKS/B_2011/venv/bin/python -u -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-u1tw6m9z/PyAudio/setup.py'"'"'; __file__='"'"'/tmp/pip-install-u1tw6m9z/PyAudio/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' bdist_wheel -d /tmp/pip-wheel-zxpm4xru
       cwd: /tmp/pip-install-u1tw6m9z/PyAudio/
  Complete output (16 lines):
  running bdist_wheel
  running build
  running build_py
  creating build
  creating build/lib.linux-x86_64-3.8
  copying src/pyaudio.py -> build/lib.linux-x86_64-3.8
  running build_ext
  building '_portaudio' extension
  creating build/temp.linux-x86_64-3.8
  creating build/temp.linux-x86_64-3.8/src
  x86_64-linux-gnu-gcc -pthread -Wno-unused-result -Wsign-compare -DNDEBUG -g -fwrapv -O2 -Wall -g -fstack-protector-strong -Wformat -Werror=format-security -g -fwrapv -O2 -g -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2 -fPIC -I/home/yuasabe/Developer/JPHACKS/B_2011/venv/include -I/usr/include/python3.8 -c src/_portaudiomodule.c -o build/temp.linux-x86_64-3.8/src/_portaudiomodule.o
  src/_portaudiomodule.c:29:10: fatal error: portaudio.h: No such file or directory
     29 | #include "portaudio.h"
        |          ^~~~~~~~~~~~~
  compilation terminated.
  error: command 'x86_64-linux-gnu-gcc' failed with exit status 1
  ----------------------------------------
  ERROR: Failed building wheel for PyAudio
```
### 解決策
```
$ sudo apt-get install portaudio19-dev python3-pyaudio
$ python -m pip install -r requirements.txt
```

## voice_recognitionモジュールを動かすには

```
$ sudo apt install liblzma-dev
$ pyenv uninstall 3.8.6
$ pyenv install 3.8.6
```