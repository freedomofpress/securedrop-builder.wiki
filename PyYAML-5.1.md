-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

## PyYAML 5.1  diff review

3ef3092145e9b70e3ddd2c7ad59bdd0252a94dfe3949721633e41344de00a6bf PyYAML-3.13.tar.gz
436bc774ecf7c103814098159fbb84c2715d25980175292c648f2da143909f95  PyYAML-5.1.tar.gz

```
$ diffoscope ~/code/securedrop-debian-packaging/localwheels/PyYAML-3.13.tar.gz ./PyYAML-5.1.tar.gz 
- --- /home/kdas/code/securedrop-debian-packaging/localwheels/PyYAML-3.13.tar.gz
+++ ./PyYAML-5.1.tar.gz
├── filetype from file(1)
│ @@ -1 +1 @@
│ -gzip compressed data, was "dist/PyYAML-3.13.tar", last modified: Thu Jul  5 22:39:29 2018, max compression
│ +gzip compressed data, was "dist/PyYAML-5.1.tar", last modified: Wed Mar 13 16:14:09 2019, max compression
│   --- PyYAML-3.13.tar
├── +++ PyYAML-5.1.tar
│ ├── file list
│ │ @@ -1,664 +1,669 @@
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1101 2018-07-03 01:04:58.000000 PyYAML-3.13/LICENSE
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5750 2018-07-05 22:35:20.000000 PyYAML-3.13/CHANGES
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    11647 2018-07-05 22:34:07.000000 PyYAML-3.13/setup.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1515 2018-07-05 22:39:29.000000 PyYAML-3.13/PKG-INFO
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/lib3/
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/lib3/yaml/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    51695 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/scanner.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6854 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/reader.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    25495 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/parser.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3294 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/cyaml.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9607 2018-07-03 01:04:58.000000 PyYAML-3.13/lib3/yaml/__init__.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    14097 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/representer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     8970 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/resolver.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1440 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/nodes.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    25554 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/constructor.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4881 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/composer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    42954 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/emitter.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2533 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/error.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4165 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/serializer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1138 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/loader.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2723 2018-07-02 19:04:01.000000 PyYAML-3.13/lib3/yaml/dumper.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2573 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/tokens.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2445 2018-06-28 16:29:28.000000 PyYAML-3.13/lib3/yaml/events.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1030 2018-07-02 19:04:01.000000 PyYAML-3.13/setup.cfg
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/lib/
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/lib/yaml/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    52446 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/scanner.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6746 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/reader.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    25542 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/parser.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3290 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/cyaml.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9776 2018-07-03 01:04:58.000000 PyYAML-3.13/lib/yaml/__init__.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    17711 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/representer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9122 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/resolver.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1440 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/nodes.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    25145 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/constructor.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4921 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/composer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    43298 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/emitter.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2559 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/error.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4171 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/serializer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1132 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/loader.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2719 2018-07-02 19:04:01.000000 PyYAML-3.13/lib/yaml/dumper.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2573 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/tokens.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2445 2018-06-28 16:29:28.000000 PyYAML-3.13/lib/yaml/events.py
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/examples/
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/examples/pygments-lexer/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5052 2018-06-28 16:29:28.000000 PyYAML-3.13/examples/pygments-lexer/example.yaml
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    15617 2018-07-02 19:04:01.000000 PyYAML-3.13/examples/pygments-lexer/yaml.py
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/examples/yaml-highlight/
│ │ --rwxrwxr-x   0 mdavis    (1000) mdavis    (1000)     4429 2018-06-28 16:29:28.000000 PyYAML-3.13/examples/yaml-highlight/yaml_hl.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4485 2018-06-28 16:29:28.000000 PyYAML-3.13/examples/yaml-highlight/yaml_hl.cfg
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1337 2018-07-02 19:04:01.000000 PyYAML-3.13/README
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/tests/
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/tests/lib3/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      428 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_yaml.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1315 2018-07-02 19:04:01.000000 PyYAML-3.13/tests/lib3/test_recursive.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3298 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_resolver.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      957 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_reader.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      342 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_build.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      322 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_all.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4305 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_emitter.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1570 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_representer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    12371 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/canonical.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6817 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_structure.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2257 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_tokens.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5182 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_appliance.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      971 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_mark.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2004 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_errors.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1140 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_canonical.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    10496 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_yaml_ext.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6057 2018-07-02 19:04:01.000000 PyYAML-3.13/tests/lib3/test_input_output.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      351 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib3/test_build_ext.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     8744 2018-07-02 19:04:01.000000 PyYAML-3.13/tests/lib3/test_constructor.py
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/tests/lib/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      428 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_yaml.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1259 2018-07-02 19:04:01.000000 PyYAML-3.13/tests/lib/test_recursive.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3300 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_resolver.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      978 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_reader.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      342 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_build.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      322 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_all.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4297 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_emitter.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1562 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_representer.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    12374 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/canonical.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6768 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_structure.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2256 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_tokens.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5312 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_appliance.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      980 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_mark.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1994 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_errors.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1135 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_canonical.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    10646 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_yaml_ext.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6210 2018-07-02 19:04:01.000000 PyYAML-3.13/tests/lib/test_input_output.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      351 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/lib/test_build_ext.py
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9214 2018-07-02 19:04:01.000000 PyYAML-3.13/tests/lib/test_constructor.py
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/tests/data/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      177 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-17.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-25.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-16.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-bytes-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-escape-numbers.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-handle-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-handle-2.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/recursive-state.recursive
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-escape-character.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      309 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-merge.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1319 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-binary-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-omap-3.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       12 2018-07-02 19:04:01.000000 PyYAML-3.13/tests/data/colon-in-flow-context.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-05.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-str-utf8-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-06.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      218 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-15.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-01-utf16be.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      116 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/remove-possible-simple-key-bug.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-omap-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       74 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-anchor-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-17.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      149 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-12.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       86 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-14.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-01.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-mapping-key.former-loader-error.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-32.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-merge-key.former-loader-error.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      155 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-06.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-05.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-02.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-bytes-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-09.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-01-utf16be.empty
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-20.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/scan-line-break-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1464 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/mappings.events
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-12.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      178 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-map.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-name-value.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-documents.single-loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str-utf8-py2.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       75 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-05.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       37 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-12b.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        9 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emitting-unacceptable-unicode-character-bug-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-05.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       64 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-11.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-13.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-name-kind.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/forbidden-key.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/value.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      138 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-16.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/float.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      125 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-14.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-20.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      530 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-10.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      141 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-25.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-03.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      139 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-14.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        2 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-15.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/bool.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       63 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-15.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       99 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-anchor.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/forbidden-entry.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-07.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-16.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       39 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/yaml.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-08.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      159 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-26.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-bool.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-05.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      346 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-11.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-name-module.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-27.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      120 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-15.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      127 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-anchor-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-block-scalar-indicator.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      129 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-01.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/float-representer-2.3-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      113 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-utf8-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/bool.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-04.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       63 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-bytes-2-py3.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       94 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-12.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-04.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      189 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/run-parser-crash-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-06.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-10.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-25.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-11.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-02.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      116 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-08.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-name-module.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-utf8-py2.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-mapping-key.former-loader-error.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       12 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf16be.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf8.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/str.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/recursive-tuple.recursive
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       92 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-08.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       10 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emitting-unacceptable-unicode-character-bug-py2.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-03.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-long-short-py2.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-10.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      275 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-01.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      109 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-11.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      161 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-10.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/timestamp.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-yaml-directive-version-6.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      395 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-merge.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      187 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/aliases.events
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      135 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-12.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-module-value.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       71 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-12b.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-13.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-02.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      130 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-str-utf8-py2.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      213 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-06.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       80 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-06.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emitting-unacceptable-unicode-character-bug-py3.skip-ext
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       64 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-03.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-utf8-py2.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       49 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-merge-key.former-loader-error.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-10.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/serializer-is-closed-1.dumper-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-10.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    59968 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/latin.unicode
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-06.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-single-quote-bug.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-08.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       14 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-yaml-directive-version-5.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-01.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4193 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-character.stream-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-uri-escapes-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-yaml-directive-version-4.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/unknown.dumper-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       84 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-02.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      214 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-value.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       84 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-05.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-13.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-27.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       27 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-09.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      792 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/resolver.path
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-base64-data-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-sequence.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/null.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-long-short-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      644 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-27.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-01-utf16le.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-26.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      119 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-13.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      105 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-anchor.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-01-utf8.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-directive-line.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-uri.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-02.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       60 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-26.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-06.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      115 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-13.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        8 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-float.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       39 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-04.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str-utf8-py2.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-15.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      197 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-08.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/value.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      111 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-04.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-31.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      115 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-handle-1.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      113 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str-utf8-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-15.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-key.former-loader-error.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4189 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-utf8-byte.stream-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       74 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/recursive-dict.recursive
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-32.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      123 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-20.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-28.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-14.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-indentation-indicator-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-value-key.former-loader-error.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-06.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      104 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-18.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      129 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-20.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-str-ascii.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-02-utf16be.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-29.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       14 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-none.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       21 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       11 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-flow-sequence-end.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      202 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-pairs.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-14.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-alias-anchor.skip-ext
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       83 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-03.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-07.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-03.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emit-block-scalar-in-simple-key-context-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-09.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-yaml-directive.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-int.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-05.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      119 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-14.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      117 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-node-2.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      256 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-03.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-01.skip-ext
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-simple-key.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/negative-float-bug.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-26.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-name-object.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-10.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       40 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-23.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf16le.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-07.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       36 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-ascii-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      275 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-omap.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/timestamp.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      477 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-09.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      262 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-27.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      359 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-27.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-08.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-directive-prefix.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-11.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      365 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/documents.events
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-yaml-directive-version-3.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-09.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-03.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-02.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       12 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf16le.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      380 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/timestamp-bugs.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      125 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-12.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/serializer-is-closed-2.dumper-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      109 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-tag-prefix.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-value-key.former-loader-error.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       73 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-complex.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1694 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/sequences.events
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-bytes-py3.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      127 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-13.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       10 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/unclosed-quoted-scalar.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      125 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-08.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      215 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/unclosed-bracket.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      193 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-15.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      149 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-int.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-document-bug.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      196 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-04.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/yaml.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-07.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      144 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-bool.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-starting-character.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str-ascii.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      382 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/tags.events
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-20.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      294 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-10.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-21.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      298 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-24.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      105 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-05.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      104 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/unsupported-version.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       71 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-07b.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       75 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-14.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      135 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-int.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-19.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-11.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/fetch-complex-value-bug.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-uri-escapes-3.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       55 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-07.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-10.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-15.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-block-mapping-end.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-document-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-21.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      411 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-28.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-ascii-py2.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-03.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        6 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-13.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-03.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       72 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-06.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-float.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-document-start.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       83 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-19.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-02.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-04.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-01-utf16le.empty
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      124 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-name-module.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-yaml-directive-version-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-04.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str-ascii.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-module-kind.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-20.skip-ext
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      184 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-12.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      120 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-document-end.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      250 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-28.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-12a.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-ascii-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-str-ascii.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       94 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-04.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      127 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-10.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      180 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-11.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       72 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-03.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      185 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-02.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/more-floats.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       93 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-18.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-uri-escapes-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       71 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-19.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      116 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-05.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-03.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      189 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-map.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-stream-start.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       82 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-12.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-11.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/int.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-30.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      133 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-03.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      264 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-23.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-merge-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-12a.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       98 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-08.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/scan-document-end-bug.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       60 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-08.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      176 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-21.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2118 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-08.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-str-utf8-py2.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      134 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-14.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      140 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-float.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      633 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/resolver.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-22.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      112 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-02.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-23.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        7 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/str.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-07b.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-17.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      148 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-08.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-04.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-01.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-07.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-22.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/null.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-set.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-08.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-tag.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      233 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-custom.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-02-utf16be.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-tag-directive.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       60 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-node-1.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       64 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-08.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      636 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-binary-py2.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       83 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-09.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-01-utf8.empty
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-anchor-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      169 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-12.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      221 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-seq.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-02-utf8.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-05.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/forbidden-value.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-block-mapping-end-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      636 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-binary-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        9 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emitting-unacceptable-unicode-character-bug-py2.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      157 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-07.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       27 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-15.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-22.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      120 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-24.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-nothing.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-indentation-indicator-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-29.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-01.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/negative-float-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      239 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-null.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       21 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-python-module.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-02.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      112 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-tag.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-merge-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-28.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-15.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      133 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-18.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4189 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-utf8-byte.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-02-utf16le.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-pairs-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      138 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-13.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-13.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-python-module.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-13.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      359 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-01.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/scan-document-end-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-09.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      241 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-null.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-single-quote-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      134 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-22.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      242 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-pairs.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      275 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-custom.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf16be.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-flow-mapping-end.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       74 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-13.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      194 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-24.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        2 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/single-dot-is-not-float-bug.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       63 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-base64-data.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-05.empty
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-01.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      103 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-07.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      151 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-12.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-30.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      105 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-06.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-utf8-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-02.empty
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      104 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-tuple-list-dict.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       80 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-02.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-long-short-py2.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       88 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-06.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      154 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-24.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      350 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-timestamp.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      161 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-05.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-21.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-25.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-01.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       40 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-25.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-08.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      100 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-16.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-02.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-04.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       31 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/recursive-list.recursive
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      184 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-set.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-13.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      117 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/document-separator-in-quoted-scalar.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-item-without-trailing-break.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-handle-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      201 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-timestamp.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-18.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-directive-name-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/explicit-document.single-loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-pairs-3.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/undefined-anchor.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      340 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/sloppy-indentation.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-01.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      202 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-28.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        6 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-14.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-33.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-17.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       61 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/serializer-is-already-opened.dumper-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-09.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      210 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-05.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-11.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-26.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      290 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-10.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      115 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-09.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       78 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-14.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-33.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-07a.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-21.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-06.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-long-short-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      170 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/timestamp-bugs.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-08.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      113 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-str-utf8-py3.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-07.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-04.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/recursive-set.recursive
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       78 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-09.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2209 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-character.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      208 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-09.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        8 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf8.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-str-utf8-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       86 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-06.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      212 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-10.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-anchor-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-02.skip-ext
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-mapping.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       36 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-unicode-ascii-py2.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       86 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/int.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/scan-line-break-bug.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-bool.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-document-bug.empty
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       36 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-07.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/single-dot-is-not-float-bug.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-13.skip-ext
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      100 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-04.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      138 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-11.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      112 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-11.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-05.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-07a.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      144 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-04.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/merge.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       89 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-01.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      129 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/more-floats.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-alias-anchor.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      286 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-omap.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-01.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/duplicate-key.former-loader-error.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      130 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-07.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      164 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-23.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-11.empty
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-31.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-19.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-11.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-directive-handle.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-directive-name-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1187 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-object.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-09.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1317 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-binary-py2.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-07-05.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/float-representer-2.3-bug.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emitting-unacceptable-unicode-character-bug-py2.skip-ext
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf8-implicit.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-19.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-13.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      160 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-12.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-tag-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-int.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      174 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-value.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       31 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-yaml-directive-version-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       21 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-block-collection-end.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-document-start.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-yaml-version.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-01.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/undefined-constructor.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      417 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-object.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/unacceptable-key.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-24.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       80 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-06.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-16.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      111 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-tag-handle.emitter-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      135 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-03.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      523 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/sloppy-indentation.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-bool.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      216 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-tuple-list-dict.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-node-2.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-09-17.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/merge.detect
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-02-utf8.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-03.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        9 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/no-node-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-04.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      191 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-float.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1298 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/scalars.events
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/empty-python-name.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-10.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1311 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/odd-utf16.stream-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      106 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-07.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/serializer-is-not-opened-1.dumper-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      237 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-07.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      216 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-complex.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/utf8-implicit.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       39 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/recursive.former-dumper-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-23.structure
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       70 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-06-06.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      542 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/test_mark.marks
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       92 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-09.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/recursive-anchor.former-loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/implicit-document.single-loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       92 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/serializer-is-not-opened-2.dumper-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       70 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-04.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-pairs-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-10-12.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      532 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-seq.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       78 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-15.error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/invalid-omap-1.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        9 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emitting-unacceptable-unicode-character-bug-py3.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/emit-block-scalar-in-simple-key-context-bug.canonical
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/expected-scalar.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-05-02-utf16le.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       75 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/float.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/aliases-cdumper-bug.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      123 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-22.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-18.tokens
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/undefined-tag-handle.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       61 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-02-14.data
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        3 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/a-nasty-libyaml-bug.loader-error
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/construct-python-none.code
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 16:29:28.000000 PyYAML-3.13/tests/data/spec-08-03.data
│ │ -drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2018-07-05 22:39:29.000000 PyYAML-3.13/ext/
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      476 2018-06-28 16:29:28.000000 PyYAML-3.13/ext/_yaml.h
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    64746 2018-07-02 19:04:01.000000 PyYAML-3.13/ext/_yaml.pyx
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)  1217908 2018-07-04 00:47:52.000000 PyYAML-3.13/ext/_yaml.c
│ │ --rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9160 2018-06-28 16:29:28.000000 PyYAML-3.13/ext/_yaml.pxd
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1462 2019-02-28 02:17:00.000000 PyYAML-5.1/README
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/ext/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      476 2018-06-28 23:00:20.000000 PyYAML-5.1/ext/_yaml.h
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)  1185357 2019-03-13 16:13:57.000000 PyYAML-5.1/ext/_yaml.c
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9160 2018-06-28 23:00:20.000000 PyYAML-5.1/ext/_yaml.pxd
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    64750 2019-02-28 02:17:00.000000 PyYAML-5.1/ext/_yaml.pyx
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    10159 2019-03-12 23:45:05.000000 PyYAML-5.1/setup.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1101 2019-03-12 23:45:05.000000 PyYAML-5.1/LICENSE
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/lib3/
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/lib3/yaml/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    51277 2019-02-28 02:17:00.000000 PyYAML-5.1/lib3/yaml/scanner.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1440 2018-06-28 23:00:20.000000 PyYAML-5.1/lib3/yaml/nodes.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     8970 2018-06-28 23:00:20.000000 PyYAML-5.1/lib3/yaml/resolver.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    12012 2019-03-12 23:45:05.000000 PyYAML-5.1/lib3/yaml/__init__.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2061 2019-03-12 23:45:05.000000 PyYAML-5.1/lib3/yaml/loader.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    43006 2019-03-12 23:45:05.000000 PyYAML-5.1/lib3/yaml/emitter.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    27187 2019-03-12 23:45:05.000000 PyYAML-5.1/lib3/yaml/constructor.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2445 2018-06-28 23:00:20.000000 PyYAML-5.1/lib3/yaml/events.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2533 2018-06-28 23:00:20.000000 PyYAML-5.1/lib3/yaml/error.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4883 2019-02-28 02:17:00.000000 PyYAML-5.1/lib3/yaml/composer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6794 2019-02-28 02:17:00.000000 PyYAML-5.1/lib3/yaml/reader.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2573 2018-06-28 23:00:20.000000 PyYAML-5.1/lib3/yaml/tokens.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    25495 2018-06-28 23:00:20.000000 PyYAML-5.1/lib3/yaml/parser.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2837 2019-03-12 23:45:05.000000 PyYAML-5.1/lib3/yaml/dumper.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3846 2019-03-12 23:45:05.000000 PyYAML-5.1/lib3/yaml/cyaml.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    14189 2019-03-12 23:45:05.000000 PyYAML-5.1/lib3/yaml/representer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4165 2018-06-28 23:00:20.000000 PyYAML-5.1/lib3/yaml/serializer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      793 2019-03-12 23:45:05.000000 PyYAML-5.1/setup.cfg
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     7733 2019-03-13 16:13:47.000000 PyYAML-5.1/CHANGES
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/tests/
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/tests/data/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-07.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      241 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-null.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-tag-directive.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-03.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-omap-3.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/null.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      159 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-26.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      138 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-11.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf16be.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/emit-block-scalar-in-simple-key-context-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-18.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4189 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-utf8-byte.stream-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/scan-line-break-bug.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-05.structure
│ │ +-rw-r--r--   0 mdavis    (1000) mdavis    (1000)        9 2019-03-12 17:46:17.000000 PyYAML-5.1/tests/data/emitting-unacceptable-unicode-character-bug-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf16le.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-03.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-07a.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       39 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-04.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      298 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-24.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-str-ascii.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      115 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-09.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      644 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-27.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-merge-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-node-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       71 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-07b.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/single-dot-is-not-float-bug.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-ascii-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       93 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-18.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      157 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-07.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      212 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-10.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-base64-data-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-02.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       21 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-block-collection-end.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-bytes-py3.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-mapping-key.former-loader-error.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        8 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf8.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/data/mapping.sorted
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/scan-line-break-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      177 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-17.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-handle-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-32.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-11.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      542 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/test_mark.marks
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-25.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      130 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-str-utf8-py2.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       61 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-14.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-15.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      119 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-14.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-11.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-uri.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      189 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-map.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      194 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-24.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      346 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-11.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-12a.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-19.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-26.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-key.former-loader-error.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-02-utf8.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      262 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-27.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/forbidden-key.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-name-module.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-10.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-30.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      104 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-18.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-10.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       31 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/recursive-list.recursive
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf8.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-10.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/null.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1311 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/odd-utf16.stream-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-02.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str-ascii.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-02.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      113 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-str-utf8-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-05.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      139 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-14.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      290 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-10.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-27.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      138 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-13.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-pairs-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-simple-key.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-20.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      144 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-04.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      104 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-tuple-list-dict.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/negative-float-bug.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-04.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str-utf8-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/timestamp.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      135 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-int.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-13.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-01.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-indentation-indicator-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-19.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       63 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-bytes-2-py3.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/explicit-document.single-loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-value-key.former-loader-error.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-10.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-bool.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      148 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-08.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       94 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-04.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-utf8-py2.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-documents.single-loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        3 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/a-nasty-libyaml-bug.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-05.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-name-value.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       60 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-26.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       75 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-05.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      125 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-14.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-21.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-07.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       12 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf16le.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-02-utf8.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-int.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       61 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/serializer-is-already-opened.dumper-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       71 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-12b.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      214 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-value.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       27 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-15.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-09.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf8-implicit.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       88 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-06.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-04.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-stream-start.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/unknown.dumper-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-06.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        8 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-float.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-02.skip-ext
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       78 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-15.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      134 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-14.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       39 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/recursive.former-dumper-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       92 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-08.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-document-start.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-12a.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-29.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-yaml-directive-version-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-utf8-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-13.skip-ext
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      170 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/timestamp-bugs.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-09.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       83 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-03.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      184 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-12.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-module-kind.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-block-mapping-end-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      187 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/aliases.events
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       74 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-anchor-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       10 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/unclosed-quoted-scalar.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-03.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      380 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/timestamp-bugs.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-10.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf8-implicit.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-26.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      202 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-pairs.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-06.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       82 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-12.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       39 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/yaml.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      210 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-05.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-str-ascii.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      138 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-16.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       12 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/utf16be.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-directive-name-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      116 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-08.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-document-bug.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      411 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-28.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-document-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-01-utf16be.empty
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-02.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      395 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-merge.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-ascii-py2.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       72 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-06.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      189 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/run-parser-crash-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-handle-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      169 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-12.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      193 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-15.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      111 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-tag-handle.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/serializer-is-not-opened-1.dumper-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-single-quote-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-31.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    59968 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/latin.unicode
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-utf8-py2.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      275 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-custom.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       92 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/serializer-is-not-opened-2.dumper-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        6 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-14.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      792 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/resolver.path
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/recursive-tuple.recursive
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      120 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-document-end.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-name-module.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      185 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-02.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/recursive-set.recursive
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-13.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2118 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-08.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      144 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-bool.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       75 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-14.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-alias-anchor.skip-ext
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-directive-name-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-13.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-11.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       63 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-base64-data.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      155 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-06.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-01-utf16le.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       71 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-19.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-08.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-07.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-02.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      164 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-23.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-01-utf8.empty
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-17.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       37 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-12b.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      111 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-04.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      115 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-13.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      242 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-pairs.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       72 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-03.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-21.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-07.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-uri-escapes-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-directive-prefix.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      125 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-08.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-18.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-04.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-16.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-str-utf8-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      127 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-10.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-02-utf16le.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       80 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-02.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        7 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/str.data
│ │ +-rw-r--r--   0 mdavis    (1000) mdavis    (1000)        0 2019-03-12 17:46:04.000000 PyYAML-5.1/tests/data/emitting-unacceptable-unicode-character-bug-py3.skip-ext
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-directive-handle.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-13.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-04.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/undefined-constructor.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       31 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-yaml-directive-version-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/forbidden-value.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      196 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-04.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/data/emitting-unacceptable-unicode-character-bug-ucs4-py2.skip-ext
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-block-scalar-indicator.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/float-representer-2.3-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-24.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      197 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-08.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-17.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-starting-character.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-01-utf8.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      116 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/remove-possible-simple-key-bug.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      309 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-merge.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-17.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-15.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      523 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/sloppy-indentation.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       70 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-06.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      359 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-27.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-08.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       65 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-11.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-27.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-03.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-01.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-13.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-11.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-12.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       64 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-11.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      636 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-binary-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-04.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-21.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-yaml-directive.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      184 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-set.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-merge-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-11.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-06.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-33.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-05.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-mapping-key.former-loader-error.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       49 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-merge-key.former-loader-error.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       83 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-09.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      180 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-11.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       80 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-06.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1319 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-binary-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       64 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-08.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/aliases-cdumper-bug.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-02-utf16be.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-bool.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-14.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/value.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       27 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-09.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-09.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/scan-document-end-bug.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/negative-float-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      118 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-30.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        6 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-13.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/scan-document-end-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-02.empty
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      129 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/more-floats.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      213 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-06.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      530 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-10.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       73 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-complex.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       60 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-node-1.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      127 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-13.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-yaml-directive-version-4.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      417 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-object.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-01.skip-ext
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        2 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/single-dot-is-not-float-bug.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       86 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-06.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       19 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-01.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       89 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-01.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-python-name.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      633 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/resolver.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       52 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-17.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       85 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-01.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      113 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str-utf8-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      130 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-07.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-float.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-long-short-py2.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      275 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-omap.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/emit-block-scalar-in-simple-key-context-bug.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/timestamp.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       48 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-25.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       69 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-20.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      124 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-name-module.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/data/emoticons2-ucs4-.unicode
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-handle-2.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       40 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-25.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       75 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/float.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      117 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-node-2.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-29.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-07a.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-12.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-19.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       78 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-14.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      233 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-custom.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      191 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-float.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-03.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      105 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-06.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      286 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-omap.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       99 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-anchor.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-str-utf8-py2.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-28.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      105 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-anchor.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       94 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-12.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      250 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-28.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-name-kind.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       78 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-09.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-09.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      133 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-18.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      178 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-map.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      221 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-seq.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-01-utf16be.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      113 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-utf8-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-05.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-pairs-3.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-10.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      149 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-int.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       62 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-06.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      135 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-12.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-sequence.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      123 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-22.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       70 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-04.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       21 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-python-module.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-02-utf16be.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-28.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      134 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-22.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/merge.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       14 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-yaml-directive-version-5.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       86 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-14.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      340 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/sloppy-indentation.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-long-short-py2.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      100 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-16.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        9 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-node-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-20.skip-ext
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str-utf8-py2.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1298 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/scalars.events
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-pairs-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      125 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-12.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      123 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-20.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-merge-key.former-loader-error.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1317 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-binary-py2.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      115 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-tag-handle-1.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       66 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-escape-character.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      114 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-08.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/fetch-complex-value-bug.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      201 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-timestamp.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      165 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-set.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/implicit-document.single-loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      106 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-07.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      116 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-05.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-none.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       74 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-13.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-03.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/float.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       51 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str-utf8-py2.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       36 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-ascii-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       47 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-08.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-04.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-01.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       64 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-03.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/merge.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-directive-line.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-flow-mapping-end.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-02.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/str.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      215 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/unclosed-bracket.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       92 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-09.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-block-mapping-end.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2209 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-character.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-10.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      239 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-null.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-yaml-directive-version-6.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       83 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-19.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-06.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        9 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/data/emitting-unacceptable-unicode-character-bug-ucs4-py2.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-item-without-trailing-break.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-escape-numbers.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-yaml-directive-version-3.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-anchor-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1694 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/sequences.events
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       90 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-02-utf16le.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-anchor-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/float-representer-2.3-bug.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        5 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-14.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-01.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-mapping.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       13 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1464 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/mappings.events
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/bool.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-03.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       63 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-15.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       84 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-05.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      477 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-09.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      218 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-15.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      161 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-05.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-tag.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-08.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/bool.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      202 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-28.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-07b.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/more-floats.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-long-short-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/recursive-state.recursive
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       74 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/recursive-dict.recursive
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        0 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-document-bug.empty
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      140 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-float.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      359 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-01.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      154 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-24.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        2 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-15.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      636 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-binary-py2.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-scalar.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      129 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-01.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      141 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-25.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       32 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-name-object.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-single-quote-bug.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      237 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-07.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-15.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      151 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-12.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/yaml.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      133 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-03.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      275 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-01.canonical
│ │ +-rw-r--r--   0 mdavis    (1000) mdavis    (1000)        9 2019-03-12 17:45:36.000000 PyYAML-5.1/tests/data/emitting-unacceptable-unicode-character-bug-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      330 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/data/emoticons-ucs4-.unicode
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       55 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-07.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/value.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-07.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-05.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-bytes-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1187 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-object.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       45 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-03.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       96 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-06.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-03.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/serializer-is-closed-2.dumper-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      112 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-11.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      176 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-21.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       57 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-22.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       56 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-nothing.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-module.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      382 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/tags.events
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      127 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-anchor-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      112 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-tag.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4189 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-utf8-byte.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       86 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/int.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      350 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-timestamp.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      216 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-tuple-list-dict.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-11.empty
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      161 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-10.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/forbidden-entry.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       21 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       84 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-02.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       53 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-22.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-16.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      112 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-02.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-int.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      117 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/document-separator-in-quoted-scalar.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       10 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/data/emitting-unacceptable-unicode-character-bug-ucs4-py2.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       29 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-omap-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       23 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-value-key.former-loader-error.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      109 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-11.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-16.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      120 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-15.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      294 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-10.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/unacceptable-key.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-02.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/data/mapping.sort
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-25.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-01-utf16le.empty
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       60 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-08.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       46 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-bytes-py3.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       16 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-bool.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-09.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       44 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-13.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       18 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-01.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       17 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/duplicate-key.former-loader-error.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-python-module-value.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4193 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-character.stream-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-32.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      104 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/unsupported-version.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       30 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-08.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)        4 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-long-short-py3.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      149 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-12.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-05.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       15 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-str-ascii.code
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       77 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-13.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       14 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-none.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       40 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-23.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       50 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-09.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       97 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-05.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       58 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/expected-document-start.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/undefined-anchor.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-uri-escapes-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      103 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-07.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       36 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-06-07.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      532 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-seq.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       11 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-flow-sequence-end.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       22 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/int.detect
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       80 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-06.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-20.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       24 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-04.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/undefined-tag-handle.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-21.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      121 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-15.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      100 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-04.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      119 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-13.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      174 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-value.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      216 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-complex.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       59 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-02.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      105 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-05.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       36 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/construct-python-unicode-ascii-py2.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-33.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       20 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-yaml-version.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      264 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-23.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       34 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/recursive-anchor.former-loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       98 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-08.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       54 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-05.empty
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-26.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       38 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-22.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       43 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-23.structure
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      109 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/empty-tag-prefix.emitter-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      208 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-08-09.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       42 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-01.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      129 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-20.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      120 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-24.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      135 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-03.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-31.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      365 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/documents.events
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       41 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-02-07.tokens
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-09-23.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       35 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-10-01.data
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      256 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-03.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       76 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/serializer-is-closed-1.dumper-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       25 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-indentation-indicator-1.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       26 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-07-04.canonical
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      160 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/spec-05-12.error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       33 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-uri-escapes-3.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)       28 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/invalid-omap-2.loader-error
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      142 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/data/no-alias-anchor.emitter-error
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/tests/lib3/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5399 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib3/test_input_output.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1140 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_canonical.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     8744 2018-07-06 21:25:07.000000 PyYAML-5.1/tests/lib3/test_constructor.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2055 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib3/test_errors.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2257 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_tokens.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      342 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_build.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1570 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_representer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      971 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_mark.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    12371 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/canonical.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    10496 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_yaml_ext.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      957 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_reader.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5182 2019-03-12 18:08:01.000000 PyYAML-5.1/tests/lib3/test_appliance.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      351 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_build_ext.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      457 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib3/test_yaml.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3298 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_resolver.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4305 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_emitter.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6817 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_structure.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      322 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib3/test_all.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1320 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib3/test_recursive.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      936 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib3/test_sort_keys.py
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/tests/lib/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5636 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib/test_input_output.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1135 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_canonical.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9214 2018-07-06 21:25:07.000000 PyYAML-5.1/tests/lib/test_constructor.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2045 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib/test_errors.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2256 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_tokens.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      342 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_build.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1562 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_representer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      980 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_mark.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    12374 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/canonical.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    10646 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_yaml_ext.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      978 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_reader.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5431 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib/test_appliance.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      351 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_build_ext.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      457 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib/test_yaml.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3300 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_resolver.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4297 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_emitter.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6768 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_structure.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      322 2018-06-28 23:00:20.000000 PyYAML-5.1/tests/lib/test_all.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1276 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib/test_recursive.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)      820 2019-03-12 23:45:05.000000 PyYAML-5.1/tests/lib/test_sort_keys.py
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/examples/
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/examples/pygments-lexer/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     5052 2018-06-28 23:00:20.000000 PyYAML-5.1/examples/pygments-lexer/example.yaml
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    15616 2019-02-28 02:17:00.000000 PyYAML-5.1/examples/pygments-lexer/yaml.py
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/examples/yaml-highlight/
│ │ +-rwxrwxr-x   0 mdavis    (1000) mdavis    (1000)     4429 2018-06-28 23:00:20.000000 PyYAML-5.1/examples/yaml-highlight/yaml_hl.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4485 2018-06-28 23:00:20.000000 PyYAML-5.1/examples/yaml-highlight/yaml_hl.cfg
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/lib/
│ │ +drwxrwsr-x   0 mdavis    (1000) mdavis    (1000)        0 2019-03-13 16:14:09.000000 PyYAML-5.1/lib/yaml/
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    52027 2019-02-28 02:17:00.000000 PyYAML-5.1/lib/yaml/scanner.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1440 2018-06-28 23:00:20.000000 PyYAML-5.1/lib/yaml/nodes.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     9122 2018-06-28 23:00:20.000000 PyYAML-5.1/lib/yaml/resolver.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    12182 2019-03-12 23:45:05.000000 PyYAML-5.1/lib/yaml/__init__.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2055 2019-03-12 23:45:05.000000 PyYAML-5.1/lib/yaml/loader.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    43427 2019-03-07 00:58:19.000000 PyYAML-5.1/lib/yaml/emitter.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    26834 2019-03-12 23:45:05.000000 PyYAML-5.1/lib/yaml/constructor.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2445 2018-06-28 23:00:20.000000 PyYAML-5.1/lib/yaml/events.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2559 2018-06-28 23:00:20.000000 PyYAML-5.1/lib/yaml/error.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4923 2019-02-28 02:17:00.000000 PyYAML-5.1/lib/yaml/composer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     6850 2019-03-07 00:32:02.000000 PyYAML-5.1/lib/yaml/reader.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2573 2018-06-28 23:00:20.000000 PyYAML-5.1/lib/yaml/tokens.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    25542 2018-06-28 23:00:20.000000 PyYAML-5.1/lib/yaml/parser.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     2833 2019-03-12 23:45:05.000000 PyYAML-5.1/lib/yaml/dumper.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     3842 2019-03-12 23:45:05.000000 PyYAML-5.1/lib/yaml/cyaml.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)    17791 2019-03-12 23:45:05.000000 PyYAML-5.1/lib/yaml/representer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     4171 2018-06-28 23:00:20.000000 PyYAML-5.1/lib/yaml/serializer.py
│ │ +-rw-rw-r--   0 mdavis    (1000) mdavis    (1000)     1736 2019-03-13 16:14:09.000000 PyYAML-5.1/PKG-INFO
│ │   --- PyYAML-3.13/tests/lib/test_representer.py
│ ├── +++ PyYAML-5.1/tests/lib/test_representer.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/scalars.events
│ ├── +++ PyYAML-5.1/tests/data/scalars.events
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/invalid-character.stream-error
│ ├── +++ PyYAML-5.1/tests/data/invalid-character.stream-error
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/construct-binary-py3.data
│ ├── +++ PyYAML-5.1/tests/data/construct-binary-py3.data
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_errors.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_errors.py
│ │┄ Files similar despite different names (score: 16, lower is more similar)
│ │ @@ -1,35 +1,35 @@
│ │  
│ │  import yaml, test_emitter
│ │  
│ │  def test_loader_error(error_filename, verbose=False):
│ │      try:
│ │ -        list(yaml.load_all(open(error_filename, 'rb')))
│ │ +        list(yaml.load_all(open(error_filename, 'rb'), yaml.FullLoader))
│ │      except yaml.YAMLError as exc:
│ │          if verbose:
│ │              print("%s:" % exc.__class__.__name__, exc)
│ │      else:
│ │          raise AssertionError("expected an exception")
│ │  
│ │  test_loader_error.unittest = ['.loader-error']
│ │  
│ │  def test_loader_error_string(error_filename, verbose=False):
│ │      try:
│ │ -        list(yaml.load_all(open(error_filename, 'rb').read()))
│ │ +        list(yaml.load_all(open(error_filename, 'rb').read(), yaml.FullLoader))
│ │      except yaml.YAMLError as exc:
│ │          if verbose:
│ │              print("%s:" % exc.__class__.__name__, exc)
│ │      else:
│ │          raise AssertionError("expected an exception")
│ │  
│ │  test_loader_error_string.unittest = ['.loader-error']
│ │  
│ │  def test_loader_error_single(error_filename, verbose=False):
│ │      try:
│ │ -        yaml.load(open(error_filename, 'rb').read())
│ │ +        yaml.load(open(error_filename, 'rb').read(), yaml.FullLoader)
│ │      except yaml.YAMLError as exc:
│ │          if verbose:
│ │              print("%s:" % exc.__class__.__name__, exc)
│ │      else:
│ │          raise AssertionError("expected an exception")
│ │  
│ │  test_loader_error_single.unittest = ['.single-loader-error']
│ │   --- PyYAML-3.13/lib3/yaml/serializer.py
│ ├── +++ PyYAML-5.1/lib3/yaml/serializer.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/construct-python-object.data
│ ├── +++ PyYAML-5.1/tests/data/construct-python-object.data
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/sloppy-indentation.canonical
│ ├── +++ PyYAML-5.1/tests/data/sloppy-indentation.canonical
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/mappings.events
│ ├── +++ PyYAML-5.1/tests/data/mappings.events
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/construct-seq.data
│ ├── +++ PyYAML-5.1/tests/data/construct-seq.data
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/resolver.py
│ ├── +++ PyYAML-5.1/lib/yaml/resolver.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/representer.py
│ ├── +++ PyYAML-5.1/lib/yaml/representer.py
│ │┄ Files similar despite different names (score: 1, lower is more similar)
│ │ @@ -13,17 +13,18 @@
│ │      pass
│ │  
│ │  class BaseRepresenter(object):
│ │  
│ │      yaml_representers = {}
│ │      yaml_multi_representers = {}
│ │  
│ │ -    def __init__(self, default_style=None, default_flow_style=None):
│ │ +    def __init__(self, default_style=None, default_flow_style=False, sort_keys=True):
│ │          self.default_style = default_style
│ │          self.default_flow_style = default_flow_style
│ │ +        self.sort_keys = sort_keys
│ │          self.represented_objects = {}
│ │          self.object_keeper = []
│ │          self.alias_key = None
│ │  
│ │      def represent(self, data):
│ │          node = self.represent_data(data)
│ │          self.serialize(node)
│ │ @@ -113,15 +114,16 @@
│ │          value = []
│ │          node = MappingNode(tag, value, flow_style=flow_style)
│ │          if self.alias_key is not None:
│ │              self.represented_objects[self.alias_key] = node
│ │          best_style = True
│ │          if hasattr(mapping, 'items'):
│ │              mapping = mapping.items()
│ │ -            mapping.sort()
│ │ +            if self.sort_keys:
│ │ +                mapping.sort()
│ │          for item_key, item_value in mapping:
│ │              node_key = self.represent_data(item_key)
│ │              node_value = self.represent_data(item_value)
│ │              if not (isinstance(node_key, ScalarNode) and not node_key.style):
│ │                  best_style = False
│ │              if not (isinstance(node_value, ScalarNode) and not node_value.style):
│ │                  best_style = False
│ │ @@ -242,15 +244,15 @@
│ │          if hasattr(data, '__getstate__'):
│ │              state = data.__getstate__()
│ │          else:
│ │              state = data.__dict__.copy()
│ │          return self.represent_mapping(tag, state, flow_style=flow_style)
│ │  
│ │      def represent_undefined(self, data):
│ │ -        raise RepresenterError("cannot represent an object: %s" % data)
│ │ +        raise RepresenterError("cannot represent an object", data)
│ │  
│ │  SafeRepresenter.add_representer(type(None),
│ │          SafeRepresenter.represent_none)
│ │  
│ │  SafeRepresenter.add_representer(str,
│ │          SafeRepresenter.represent_str)
│ │  
│ │ @@ -407,15 +409,15 @@
│ │          if cls in copy_reg.dispatch_table:
│ │              reduce = copy_reg.dispatch_table[cls](data)
│ │          elif hasattr(data, '__reduce_ex__'):
│ │              reduce = data.__reduce_ex__(2)
│ │          elif hasattr(data, '__reduce__'):
│ │              reduce = data.__reduce__()
│ │          else:
│ │ -            raise RepresenterError("cannot represent object: %r" % data)
│ │ +            raise RepresenterError("cannot represent an object", data)
│ │          reduce = (list(reduce)+[None]*5)[:5]
│ │          function, args, state, listitems, dictitems = reduce
│ │          args = list(args)
│ │          if state is None:
│ │              state = {}
│ │          if listitems is not None:
│ │              listitems = list(listitems)
│ │   --- PyYAML-3.13/lib3/yaml/nodes.py
│ ├── +++ PyYAML-5.1/lib3/yaml/nodes.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/test_mark.marks
│ ├── +++ PyYAML-5.1/tests/data/test_mark.marks
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib3/yaml/reader.py
│ ├── +++ PyYAML-5.1/lib3/yaml/reader.py
│ │┄ Files similar despite different names (score: 5, lower is more similar)
│ │ @@ -130,15 +130,15 @@
│ │                  self.raw_decode = codecs.utf_16_be_decode
│ │                  self.encoding = 'utf-16-be'
│ │              else:
│ │                  self.raw_decode = codecs.utf_8_decode
│ │                  self.encoding = 'utf-8'
│ │          self.update(1)
│ │  
│ │ -    NON_PRINTABLE = re.compile('[^\x09\x0A\x0D\x20-\x7E\x85\xA0-\uD7FF\uE000-\uFFFD]')
│ │ +    NON_PRINTABLE = re.compile('[^\x09\x0A\x0D\x20-\x7E\x85\xA0-\uD7FF\uE000-\uFFFD\U00010000-\U0010ffff]')
│ │      def check_printable(self, data):
│ │          match = self.NON_PRINTABLE.search(data)
│ │          if match:
│ │              character = match.group()
│ │              position = self.index+(len(self.buffer)-self.pointer)+match.start()
│ │              raise ReaderError(self.name, position, ord(character),
│ │                      'unicode', "special characters are not allowed")
│ │ @@ -179,14 +179,7 @@
│ │          if self.raw_buffer is None:
│ │              self.raw_buffer = data
│ │          else:
│ │              self.raw_buffer += data
│ │          self.stream_pointer += len(data)
│ │          if not data:
│ │              self.eof = True
│ │ -
│ │ -#try:
│ │ -#    import psyco
│ │ -#    psyco.bind(Reader)
│ │ -#except ImportError:
│ │ -#    pass
│ │ -
│ │   --- PyYAML-3.13/lib/yaml/parser.py
│ ├── +++ PyYAML-5.1/lib/yaml/parser.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/serializer.py
│ ├── +++ PyYAML-5.1/lib/yaml/serializer.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_resolver.py
│ ├── +++ PyYAML-5.1/tests/lib/test_resolver.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/latin.unicode
│ ├── +++ PyYAML-5.1/tests/data/latin.unicode
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/construct-binary-py2.data
│ ├── +++ PyYAML-5.1/tests/data/construct-binary-py2.data
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib3/yaml/constructor.py
│ ├── +++ PyYAML-5.1/lib/yaml/constructor.py
│ │┄ Files similar despite different names (score: 26, lower is more similar)
│ │ @@ -1,20 +1,28 @@
│ │  
│ │ -__all__ = ['BaseConstructor', 'SafeConstructor', 'Constructor',
│ │ -    'ConstructorError']
│ │ +__all__ = [
│ │ +    'BaseConstructor',
│ │ +    'SafeConstructor',
│ │ +    'FullConstructor',
│ │ +    'UnsafeConstructor',
│ │ +    'Constructor',
│ │ +    'ConstructorError'
│ │ +]
│ │  
│ │ -from .error import *
│ │ -from .nodes import *
│ │ +from error import *
│ │ +from nodes import *
│ │  
│ │ -import collections, datetime, base64, binascii, re, sys, types
│ │ +import datetime
│ │ +
│ │ +import binascii, re, sys, types
│ │  
│ │  class ConstructorError(MarkedYAMLError):
│ │      pass
│ │  
│ │ -class BaseConstructor:
│ │ +class BaseConstructor(object):
│ │  
│ │      yaml_constructors = {}
│ │      yaml_multi_constructors = {}
│ │  
│ │      def __init__(self):
│ │          self.constructed_objects = {}
│ │          self.recursive_objects = {}
│ │ @@ -84,15 +92,15 @@
│ │                      constructor = self.__class__.construct_mapping
│ │          if tag_suffix is None:
│ │              data = constructor(self, node)
│ │          else:
│ │              data = constructor(self, tag_suffix, node)
│ │          if isinstance(data, types.GeneratorType):
│ │              generator = data
│ │ -            data = next(generator)
│ │ +            data = generator.next()
│ │              if self.deep_construct:
│ │                  for dummy in generator:
│ │                      pass
│ │              else:
│ │                  self.state_generators.append(generator)
│ │          self.constructed_objects[node] = data
│ │          del self.recursive_objects[node]
│ │ @@ -119,17 +127,19 @@
│ │          if not isinstance(node, MappingNode):
│ │              raise ConstructorError(None, None,
│ │                      "expected a mapping node, but found %s" % node.id,
│ │                      node.start_mark)
│ │          mapping = {}
│ │          for key_node, value_node in node.value:
│ │              key = self.construct_object(key_node, deep=deep)
│ │ -            if not isinstance(key, collections.Hashable):
│ │ +            try:
│ │ +                hash(key)
│ │ +            except TypeError, exc:
│ │                  raise ConstructorError("while constructing a mapping", node.start_mark,
│ │ -                        "found unhashable key", key_node.start_mark)
│ │ +                        "found unacceptable key (%s)" % exc, key_node.start_mark)
│ │              value = self.construct_object(value_node, deep=deep)
│ │              mapping[key] = value
│ │          return mapping
│ │  
│ │      def construct_pairs(self, node, deep=False):
│ │          if not isinstance(node, MappingNode):
│ │              raise ConstructorError(None, None,
│ │ @@ -138,41 +148,41 @@
│ │          pairs = []
│ │          for key_node, value_node in node.value:
│ │              key = self.construct_object(key_node, deep=deep)
│ │              value = self.construct_object(value_node, deep=deep)
│ │              pairs.append((key, value))
│ │          return pairs
│ │  
│ │ -    @classmethod
│ │      def add_constructor(cls, tag, constructor):
│ │          if not 'yaml_constructors' in cls.__dict__:
│ │              cls.yaml_constructors = cls.yaml_constructors.copy()
│ │          cls.yaml_constructors[tag] = constructor
│ │ +    add_constructor = classmethod(add_constructor)
│ │  
│ │ -    @classmethod
│ │      def add_multi_constructor(cls, tag_prefix, multi_constructor):
│ │          if not 'yaml_multi_constructors' in cls.__dict__:
│ │              cls.yaml_multi_constructors = cls.yaml_multi_constructors.copy()
│ │          cls.yaml_multi_constructors[tag_prefix] = multi_constructor
│ │ +    add_multi_constructor = classmethod(add_multi_constructor)
│ │  
│ │  class SafeConstructor(BaseConstructor):
│ │  
│ │      def construct_scalar(self, node):
│ │          if isinstance(node, MappingNode):
│ │              for key_node, value_node in node.value:
│ │ -                if key_node.tag == 'tag:yaml.org,2002:value':
│ │ +                if key_node.tag == u'tag:yaml.org,2002:value':
│ │                      return self.construct_scalar(value_node)
│ │ -        return super().construct_scalar(node)
│ │ +        return BaseConstructor.construct_scalar(self, node)
│ │  
│ │      def flatten_mapping(self, node):
│ │          merge = []
│ │          index = 0
│ │          while index < len(node.value):
│ │              key_node, value_node = node.value[index]
│ │ -            if key_node.tag == 'tag:yaml.org,2002:merge':
│ │ +            if key_node.tag == u'tag:yaml.org,2002:merge':
│ │                  del node.value[index]
│ │                  if isinstance(value_node, MappingNode):
│ │                      self.flatten_mapping(value_node)
│ │                      merge.extend(value_node.value)
│ │                  elif isinstance(value_node, SequenceNode):
│ │                      submerge = []
│ │                      for subnode in value_node.value:
│ │ @@ -186,46 +196,46 @@
│ │                      submerge.reverse()
│ │                      for value in submerge:
│ │                          merge.extend(value)
│ │                  else:
│ │                      raise ConstructorError("while constructing a mapping", node.start_mark,
│ │                              "expected a mapping or list of mappings for merging, but found %s"
│ │                              % value_node.id, value_node.start_mark)
│ │ -            elif key_node.tag == 'tag:yaml.org,2002:value':
│ │ -                key_node.tag = 'tag:yaml.org,2002:str'
│ │ +            elif key_node.tag == u'tag:yaml.org,2002:value':
│ │ +                key_node.tag = u'tag:yaml.org,2002:str'
│ │                  index += 1
│ │              else:
│ │                  index += 1
│ │          if merge:
│ │              node.value = merge + node.value
│ │  
│ │      def construct_mapping(self, node, deep=False):
│ │          if isinstance(node, MappingNode):
│ │              self.flatten_mapping(node)
│ │ -        return super().construct_mapping(node, deep=deep)
│ │ +        return BaseConstructor.construct_mapping(self, node, deep=deep)
│ │  
│ │      def construct_yaml_null(self, node):
│ │          self.construct_scalar(node)
│ │          return None
│ │  
│ │      bool_values = {
│ │ -        'yes':      True,
│ │ -        'no':       False,
│ │ -        'true':     True,
│ │ -        'false':    False,
│ │ -        'on':       True,
│ │ -        'off':      False,
│ │ +        u'yes':     True,
│ │ +        u'no':      False,
│ │ +        u'true':    True,
│ │ +        u'false':   False,
│ │ +        u'on':      True,
│ │ +        u'off':     False,
│ │      }
│ │  
│ │      def construct_yaml_bool(self, node):
│ │          value = self.construct_scalar(node)
│ │          return self.bool_values[value.lower()]
│ │  
│ │      def construct_yaml_int(self, node):
│ │ -        value = self.construct_scalar(node)
│ │ +        value = str(self.construct_scalar(node))
│ │          value = value.replace('_', '')
│ │          sign = +1
│ │          if value[0] == '-':
│ │              sign = -1
│ │          if value[0] in '+-':
│ │              value = value[1:]
│ │          if value == '0':
│ │ @@ -250,15 +260,15 @@
│ │  
│ │      inf_value = 1e300
│ │      while inf_value != inf_value*inf_value:
│ │          inf_value *= inf_value
│ │      nan_value = -inf_value/inf_value   # Trying to make a quiet NaN (like C99).
│ │  
│ │      def construct_yaml_float(self, node):
│ │ -        value = self.construct_scalar(node)
│ │ +        value = str(self.construct_scalar(node))
│ │          value = value.replace('_', '').lower()
│ │          sign = +1
│ │          if value[0] == '-':
│ │              sign = -1
│ │          if value[0] in '+-':
│ │              value = value[1:]
│ │          if value == '.inf':
│ │ @@ -274,31 +284,23 @@
│ │                  value += digit*base
│ │                  base *= 60
│ │              return sign*value
│ │          else:
│ │              return sign*float(value)
│ │  
│ │      def construct_yaml_binary(self, node):
│ │ +        value = self.construct_scalar(node)
│ │          try:
│ │ -            value = self.construct_scalar(node).encode('ascii')
│ │ -        except UnicodeEncodeError as exc:
│ │ -            raise ConstructorError(None, None,
│ │ -                    "failed to convert base64 data into ascii: %s" % exc,
│ │ -                    node.start_mark)
│ │ -        try:
│ │ -            if hasattr(base64, 'decodebytes'):
│ │ -                return base64.decodebytes(value)
│ │ -            else:
│ │ -                return base64.decodestring(value)
│ │ -        except binascii.Error as exc:
│ │ +            return str(value).decode('base64')
│ │ +        except (binascii.Error, UnicodeEncodeError), exc:
│ │              raise ConstructorError(None, None,
│ │ -                    "failed to decode base64 data: %s" % exc, node.start_mark)
│ │ +                    "failed to decode base64 data: %s" % exc, node.start_mark) 
│ │  
│ │      timestamp_regexp = re.compile(
│ │ -            r'''^(?P<year>[0-9][0-9][0-9][0-9])
│ │ +            ur'''^(?P<year>[0-9][0-9][0-9][0-9])
│ │                  -(?P<month>[0-9][0-9]?)
│ │                  -(?P<day>[0-9][0-9]?)
│ │                  (?:(?:[Tt]|[ \t]+)
│ │                  (?P<hour>[0-9][0-9]?)
│ │                  :(?P<minute>[0-9][0-9])
│ │                  :(?P<second>[0-9][0-9])
│ │                  (?:\.(?P<fraction>[0-9]*))?
│ │ @@ -381,15 +383,19 @@
│ │      def construct_yaml_set(self, node):
│ │          data = set()
│ │          yield data
│ │          value = self.construct_mapping(node)
│ │          data.update(value)
│ │  
│ │      def construct_yaml_str(self, node):
│ │ -        return self.construct_scalar(node)
│ │ +        value = self.construct_scalar(node)
│ │ +        try:
│ │ +            return value.encode('ascii')
│ │ +        except UnicodeEncodeError:
│ │ +            return value
│ │  
│ │      def construct_yaml_seq(self, node):
│ │          data = []
│ │          yield data
│ │          data.extend(self.construct_sequence(node))
│ │  
│ │      def construct_yaml_map(self, node):
│ │ @@ -406,155 +412,160 @@
│ │              data.__setstate__(state)
│ │          else:
│ │              state = self.construct_mapping(node)
│ │              data.__dict__.update(state)
│ │  
│ │      def construct_undefined(self, node):
│ │          raise ConstructorError(None, None,
│ │ -                "could not determine a constructor for the tag %r" % node.tag,
│ │ +                "could not determine a constructor for the tag %r" % node.tag.encode('utf-8'),
│ │                  node.start_mark)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:null',
│ │ +        u'tag:yaml.org,2002:null',
│ │          SafeConstructor.construct_yaml_null)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:bool',
│ │ +        u'tag:yaml.org,2002:bool',
│ │          SafeConstructor.construct_yaml_bool)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:int',
│ │ +        u'tag:yaml.org,2002:int',
│ │          SafeConstructor.construct_yaml_int)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:float',
│ │ +        u'tag:yaml.org,2002:float',
│ │          SafeConstructor.construct_yaml_float)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:binary',
│ │ +        u'tag:yaml.org,2002:binary',
│ │          SafeConstructor.construct_yaml_binary)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:timestamp',
│ │ +        u'tag:yaml.org,2002:timestamp',
│ │          SafeConstructor.construct_yaml_timestamp)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:omap',
│ │ +        u'tag:yaml.org,2002:omap',
│ │          SafeConstructor.construct_yaml_omap)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:pairs',
│ │ +        u'tag:yaml.org,2002:pairs',
│ │          SafeConstructor.construct_yaml_pairs)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:set',
│ │ +        u'tag:yaml.org,2002:set',
│ │          SafeConstructor.construct_yaml_set)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:str',
│ │ +        u'tag:yaml.org,2002:str',
│ │          SafeConstructor.construct_yaml_str)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:seq',
│ │ +        u'tag:yaml.org,2002:seq',
│ │          SafeConstructor.construct_yaml_seq)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        'tag:yaml.org,2002:map',
│ │ +        u'tag:yaml.org,2002:map',
│ │          SafeConstructor.construct_yaml_map)
│ │  
│ │  SafeConstructor.add_constructor(None,
│ │          SafeConstructor.construct_undefined)
│ │  
│ │ -class Constructor(SafeConstructor):
│ │ +class FullConstructor(SafeConstructor):
│ │  
│ │      def construct_python_str(self, node):
│ │ -        return self.construct_scalar(node)
│ │ +        return self.construct_scalar(node).encode('utf-8')
│ │  
│ │      def construct_python_unicode(self, node):
│ │          return self.construct_scalar(node)
│ │  
│ │ -    def construct_python_bytes(self, node):
│ │ -        try:
│ │ -            value = self.construct_scalar(node).encode('ascii')
│ │ -        except UnicodeEncodeError as exc:
│ │ -            raise ConstructorError(None, None,
│ │ -                    "failed to convert base64 data into ascii: %s" % exc,
│ │ -                    node.start_mark)
│ │ -        try:
│ │ -            if hasattr(base64, 'decodebytes'):
│ │ -                return base64.decodebytes(value)
│ │ -            else:
│ │ -                return base64.decodestring(value)
│ │ -        except binascii.Error as exc:
│ │ -            raise ConstructorError(None, None,
│ │ -                    "failed to decode base64 data: %s" % exc, node.start_mark)
│ │ -
│ │      def construct_python_long(self, node):
│ │ -        return self.construct_yaml_int(node)
│ │ +        return long(self.construct_yaml_int(node))
│ │  
│ │      def construct_python_complex(self, node):
│ │         return complex(self.construct_scalar(node))
│ │  
│ │      def construct_python_tuple(self, node):
│ │          return tuple(self.construct_sequence(node))
│ │  
│ │ -    def find_python_module(self, name, mark):
│ │ +    def find_python_module(self, name, mark, unsafe=False):
│ │          if not name:
│ │              raise ConstructorError("while constructing a Python module", mark,
│ │                      "expected non-empty name appended to the tag", mark)
│ │ -        try:
│ │ -            __import__(name)
│ │ -        except ImportError as exc:
│ │ +        if unsafe:
│ │ +            try:
│ │ +                __import__(name)
│ │ +            except ImportError, exc:
│ │ +                raise ConstructorError("while constructing a Python module", mark,
│ │ +                        "cannot find module %r (%s)" % (name.encode('utf-8'), exc), mark)
│ │ +        if not name in sys.modules:
│ │              raise ConstructorError("while constructing a Python module", mark,
│ │ -                    "cannot find module %r (%s)" % (name, exc), mark)
│ │ +                    "module %r is not imported" % name.encode('utf-8'), mark)
│ │          return sys.modules[name]
│ │  
│ │ -    def find_python_name(self, name, mark):
│ │ +    def find_python_name(self, name, mark, unsafe=False):
│ │          if not name:
│ │              raise ConstructorError("while constructing a Python object", mark,
│ │                      "expected non-empty name appended to the tag", mark)
│ │ -        if '.' in name:
│ │ +        if u'.' in name:
│ │              module_name, object_name = name.rsplit('.', 1)
│ │          else:
│ │ -            module_name = 'builtins'
│ │ +            module_name = '__builtin__'
│ │              object_name = name
│ │ -        try:
│ │ -            __import__(module_name)
│ │ -        except ImportError as exc:
│ │ +        if unsafe:
│ │ +            try:
│ │ +                __import__(module_name)
│ │ +            except ImportError, exc:
│ │ +                raise ConstructorError("while constructing a Python object", mark,
│ │ +                        "cannot find module %r (%s)" % (module_name.encode('utf-8'), exc), mark)
│ │ +        if not module_name in sys.modules:
│ │              raise ConstructorError("while constructing a Python object", mark,
│ │ -                    "cannot find module %r (%s)" % (module_name, exc), mark)
│ │ +                    "module %r is not imported" % module_name.encode('utf-8'), mark)
│ │          module = sys.modules[module_name]
│ │          if not hasattr(module, object_name):
│ │              raise ConstructorError("while constructing a Python object", mark,
│ │ -                    "cannot find %r in the module %r"
│ │ -                    % (object_name, module.__name__), mark)
│ │ +                    "cannot find %r in the module %r" % (object_name.encode('utf-8'),
│ │ +                        module.__name__), mark)
│ │          return getattr(module, object_name)
│ │  
│ │      def construct_python_name(self, suffix, node):
│ │          value = self.construct_scalar(node)
│ │          if value:
│ │              raise ConstructorError("while constructing a Python name", node.start_mark,
│ │ -                    "expected the empty value, but found %r" % value, node.start_mark)
│ │ +                    "expected the empty value, but found %r" % value.encode('utf-8'),
│ │ +                    node.start_mark)
│ │          return self.find_python_name(suffix, node.start_mark)
│ │  
│ │      def construct_python_module(self, suffix, node):
│ │          value = self.construct_scalar(node)
│ │          if value:
│ │              raise ConstructorError("while constructing a Python module", node.start_mark,
│ │ -                    "expected the empty value, but found %r" % value, node.start_mark)
│ │ +                    "expected the empty value, but found %r" % value.encode('utf-8'),
│ │ +                    node.start_mark)
│ │          return self.find_python_module(suffix, node.start_mark)
│ │  
│ │ +    class classobj: pass
│ │ +
│ │      def make_python_instance(self, suffix, node,
│ │ -            args=None, kwds=None, newobj=False):
│ │ +            args=None, kwds=None, newobj=False, unsafe=False):
│ │          if not args:
│ │              args = []
│ │          if not kwds:
│ │              kwds = {}
│ │          cls = self.find_python_name(suffix, node.start_mark)
│ │ -        if newobj and isinstance(cls, type):
│ │ +        if not (unsafe or isinstance(cls, type) or isinstance(cls, type(self.classobj))):
│ │ +            raise ConstructorError("while constructing a Python instance", node.start_mark,
│ │ +                    "expected a class, but found %r" % type(cls),
│ │ +                    node.start_mark)
│ │ +        if newobj and isinstance(cls, type(self.classobj))  \
│ │ +                and not args and not kwds:
│ │ +            instance = self.classobj()
│ │ +            instance.__class__ = cls
│ │ +            return instance
│ │ +        elif newobj and isinstance(cls, type):
│ │              return cls.__new__(cls, *args, **kwds)
│ │          else:
│ │              return cls(*args, **kwds)
│ │  
│ │      def set_python_instance_state(self, instance, state):
│ │          if hasattr(instance, '__setstate__'):
│ │              instance.__setstate__(state)
│ │ @@ -612,75 +623,87 @@
│ │              for key in dictitems:
│ │                  instance[key] = dictitems[key]
│ │          return instance
│ │  
│ │      def construct_python_object_new(self, suffix, node):
│ │          return self.construct_python_object_apply(suffix, node, newobj=True)
│ │  
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/none',
│ │ -    Constructor.construct_yaml_null)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/bool',
│ │ -    Constructor.construct_yaml_bool)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/str',
│ │ -    Constructor.construct_python_str)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/unicode',
│ │ -    Constructor.construct_python_unicode)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/bytes',
│ │ -    Constructor.construct_python_bytes)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/int',
│ │ -    Constructor.construct_yaml_int)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/long',
│ │ -    Constructor.construct_python_long)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/float',
│ │ -    Constructor.construct_yaml_float)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/complex',
│ │ -    Constructor.construct_python_complex)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/list',
│ │ -    Constructor.construct_yaml_seq)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/tuple',
│ │ -    Constructor.construct_python_tuple)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    'tag:yaml.org,2002:python/dict',
│ │ -    Constructor.construct_yaml_map)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    'tag:yaml.org,2002:python/name:',
│ │ -    Constructor.construct_python_name)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    'tag:yaml.org,2002:python/module:',
│ │ -    Constructor.construct_python_module)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    'tag:yaml.org,2002:python/object:',
│ │ -    Constructor.construct_python_object)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    'tag:yaml.org,2002:python/object/apply:',
│ │ -    Constructor.construct_python_object_apply)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    'tag:yaml.org,2002:python/object/new:',
│ │ -    Constructor.construct_python_object_new)
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/none',
│ │ +    FullConstructor.construct_yaml_null)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/bool',
│ │ +    FullConstructor.construct_yaml_bool)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/str',
│ │ +    FullConstructor.construct_python_str)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/unicode',
│ │ +    FullConstructor.construct_python_unicode)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/int',
│ │ +    FullConstructor.construct_yaml_int)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/long',
│ │ +    FullConstructor.construct_python_long)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/float',
│ │ +    FullConstructor.construct_yaml_float)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/complex',
│ │ +    FullConstructor.construct_python_complex)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/list',
│ │ +    FullConstructor.construct_yaml_seq)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/tuple',
│ │ +    FullConstructor.construct_python_tuple)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    u'tag:yaml.org,2002:python/dict',
│ │ +    FullConstructor.construct_yaml_map)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    u'tag:yaml.org,2002:python/name:',
│ │ +    FullConstructor.construct_python_name)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    u'tag:yaml.org,2002:python/module:',
│ │ +    FullConstructor.construct_python_module)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    u'tag:yaml.org,2002:python/object:',
│ │ +    FullConstructor.construct_python_object)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    u'tag:yaml.org,2002:python/object/apply:',
│ │ +    FullConstructor.construct_python_object_apply)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    u'tag:yaml.org,2002:python/object/new:',
│ │ +    FullConstructor.construct_python_object_new)
│ │ +
│ │ +class UnsafeConstructor(FullConstructor):
│ │ +
│ │ +    def find_python_module(self, name, mark):
│ │ +        return super(UnsafeConstructor, self).find_python_module(name, mark, unsafe=True)
│ │ +
│ │ +    def find_python_name(self, name, mark):
│ │ +        return super(UnsafeConstructor, self).find_python_name(name, mark, unsafe=True)
│ │  
│ │ +    def make_python_instance(self, suffix, node, args=None, kwds=None, newobj=False):
│ │ +        return super(UnsafeConstructor, self).make_python_instance(
│ │ +            suffix, node, args, kwds, newobj, unsafe=True)
│ │ +
│ │ +# Constructor is same as UnsafeConstructor. Need to leave this in place in case
│ │ +# people have extended it directly.
│ │ +class Constructor(UnsafeConstructor):
│ │ +    pass
│ │   --- PyYAML-3.13/tests/lib/test_appliance.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_appliance.py
│ │┄ Files similar despite different names (score: 6, lower is more similar)
│ │ @@ -6,32 +6,29 @@
│ │  def find_test_functions(collections):
│ │      if not isinstance(collections, list):
│ │          collections = [collections]
│ │      functions = []
│ │      for collection in collections:
│ │          if not isinstance(collection, dict):
│ │              collection = vars(collection)
│ │ -        keys = collection.keys()
│ │ -        keys.sort()
│ │ -        for key in keys:
│ │ +        for key in sorted(collection):
│ │              value = collection[key]
│ │              if isinstance(value, types.FunctionType) and hasattr(value, 'unittest'):
│ │                  functions.append(value)
│ │      return functions
│ │  
│ │  def find_test_filenames(directory):
│ │      filenames = {}
│ │      for filename in os.listdir(directory):
│ │          if os.path.isfile(os.path.join(directory, filename)):
│ │              base, ext = os.path.splitext(filename)
│ │ -            if base.endswith('-py3'):
│ │ +            if base.endswith('-py2'):
│ │                  continue
│ │              filenames.setdefault(base, []).append(ext)
│ │ -    filenames = filenames.items()
│ │ -    filenames.sort()
│ │ +    filenames = sorted(filenames.items())
│ │      return filenames
│ │  
│ │  def parse_arguments(args):
│ │      if args is None:
│ │          args = sys.argv[1:]
│ │      verbose = False
│ │      if '-v' in args:
│ │ @@ -50,24 +47,21 @@
│ │      include_filenames = []
│ │      include_filenames.extend(args)
│ │      if 'YAML_TEST_FILENAMES' in os.environ:
│ │          include_filenames.extend(os.environ['YAML_TEST_FILENAMES'].split())
│ │      return include_functions, include_filenames, verbose
│ │  
│ │  def execute(function, filenames, verbose):
│ │ -    if hasattr(function, 'unittest_name'):
│ │ -        name = function.unittest_name
│ │ -    else:
│ │ -        name = function.func_name
│ │ +    name = function.__name__
│ │      if verbose:
│ │          sys.stdout.write('='*75+'\n')
│ │          sys.stdout.write('%s(%s)...\n' % (name, ', '.join(filenames)))
│ │      try:
│ │          function(verbose=verbose, *filenames)
│ │ -    except Exception, exc:
│ │ +    except Exception as exc:
│ │          info = sys.exc_info()
│ │          if isinstance(exc, AssertionError):
│ │              kind = 'FAILURE'
│ │          else:
│ │              kind = 'ERROR'
│ │          if verbose:
│ │              traceback.print_exc(limit=1, file=sys.stdout)
│ │ @@ -105,15 +99,15 @@
│ │              sys.stdout.write('%s: see below\n' % info[0].__name__)
│ │              sys.stdout.write('~'*75+'\n')
│ │              for arg in info[1].args:
│ │                  pprint.pprint(arg, stream=sys.stdout)
│ │          for filename in filenames:
│ │              sys.stdout.write('-'*75+'\n')
│ │              sys.stdout.write('%s:\n' % filename)
│ │ -            data = open(filename, 'rb').read()
│ │ +            data = open(filename, 'r', errors='replace').read()
│ │              sys.stdout.write(data)
│ │              if data and data[-1] != '\n':
│ │                  sys.stdout.write('\n')
│ │      sys.stdout.write('='*75+'\n')
│ │      sys.stdout.write('TESTS: %s\n' % total)
│ │      if failures:
│ │          sys.stdout.write('FAILURES: %s\n' % failures)
│ │ @@ -123,15 +117,15 @@
│ │  
│ │  def run(collections, args=None):
│ │      test_functions = find_test_functions(collections)
│ │      test_filenames = find_test_filenames(DATA)
│ │      include_functions, include_filenames, verbose = parse_arguments(args)
│ │      results = []
│ │      for function in test_functions:
│ │ -        if include_functions and function.func_name not in include_functions:
│ │ +        if include_functions and function.__name__ not in include_functions:
│ │              continue
│ │          if function.unittest:
│ │              for base, exts in test_filenames:
│ │                  if include_filenames and base not in include_filenames:
│ │                      continue
│ │                  filenames = []
│ │                  for ext in function.unittest:
│ │   --- PyYAML-3.13/lib3/yaml/events.py
│ ├── +++ PyYAML-5.1/lib3/yaml/events.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/ext/_yaml.pxd
│ ├── +++ PyYAML-5.1/ext/_yaml.pxd
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/cyaml.py
│ ├── +++ PyYAML-5.1/lib/yaml/cyaml.py
│ │┄ Files similar despite different names (score: 47, lower is more similar)
│ │ @@ -1,10 +1,12 @@
│ │  
│ │ -__all__ = ['CBaseLoader', 'CSafeLoader', 'CLoader',
│ │ -        'CBaseDumper', 'CSafeDumper', 'CDumper']
│ │ +__all__ = [
│ │ +    'CBaseLoader', 'CSafeLoader', 'CFullLoader', 'CUnsafeLoader', 'CLoader',
│ │ +    'CBaseDumper', 'CSafeDumper', 'CDumper'
│ │ +]
│ │  
│ │  from _yaml import CParser, CEmitter
│ │  
│ │  from constructor import *
│ │  
│ │  from serializer import *
│ │  from representer import *
│ │ @@ -21,65 +23,79 @@
│ │  class CSafeLoader(CParser, SafeConstructor, Resolver):
│ │  
│ │      def __init__(self, stream):
│ │          CParser.__init__(self, stream)
│ │          SafeConstructor.__init__(self)
│ │          Resolver.__init__(self)
│ │  
│ │ +class CFullLoader(CParser, FullConstructor, Resolver):
│ │ +
│ │ +    def __init__(self, stream):
│ │ +        CParser.__init__(self, stream)
│ │ +        FullConstructor.__init__(self)
│ │ +        Resolver.__init__(self)
│ │ +
│ │ +class CUnsafeLoader(CParser, UnsafeConstructor, Resolver):
│ │ +
│ │ +    def __init__(self, stream):
│ │ +        CParser.__init__(self, stream)
│ │ +        UnsafeConstructor.__init__(self)
│ │ +        Resolver.__init__(self)
│ │ +
│ │  class CLoader(CParser, Constructor, Resolver):
│ │  
│ │      def __init__(self, stream):
│ │          CParser.__init__(self, stream)
│ │          Constructor.__init__(self)
│ │          Resolver.__init__(self)
│ │  
│ │  class CBaseDumper(CEmitter, BaseRepresenter, BaseResolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ +            version=None, tags=None, sort_keys=True):
│ │          CEmitter.__init__(self, stream, canonical=canonical,
│ │                  indent=indent, width=width, encoding=encoding,
│ │                  allow_unicode=allow_unicode, line_break=line_break,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          Representer.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │  
│ │  class CSafeDumper(CEmitter, SafeRepresenter, Resolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ +            version=None, tags=None, sort_keys=True):
│ │          CEmitter.__init__(self, stream, canonical=canonical,
│ │                  indent=indent, width=width, encoding=encoding,
│ │                  allow_unicode=allow_unicode, line_break=line_break,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          SafeRepresenter.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │  
│ │  class CDumper(CEmitter, Serializer, Representer, Resolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ +            version=None, tags=None, sort_keys=True):
│ │          CEmitter.__init__(self, stream, canonical=canonical,
│ │                  indent=indent, width=width, encoding=encoding,
│ │                  allow_unicode=allow_unicode, line_break=line_break,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          Representer.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │   --- PyYAML-3.13/tests/lib/test_reader.py
│ ├── +++ PyYAML-5.1/tests/lib/test_reader.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/dumper.py
│ ├── +++ PyYAML-5.1/lib3/yaml/dumper.py
│ │┄ Files similar despite different names (score: 19, lower is more similar)
│ │ @@ -1,62 +1,62 @@
│ │  
│ │  __all__ = ['BaseDumper', 'SafeDumper', 'Dumper']
│ │  
│ │ -from emitter import *
│ │ -from serializer import *
│ │ -from representer import *
│ │ -from resolver import *
│ │ +from .emitter import *
│ │ +from .serializer import *
│ │ +from .representer import *
│ │ +from .resolver import *
│ │  
│ │  class BaseDumper(Emitter, Serializer, BaseRepresenter, BaseResolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ +            version=None, tags=None, sort_keys=True):
│ │          Emitter.__init__(self, stream, canonical=canonical,
│ │                  indent=indent, width=width,
│ │                  allow_unicode=allow_unicode, line_break=line_break)
│ │          Serializer.__init__(self, encoding=encoding,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          Representer.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │  
│ │  class SafeDumper(Emitter, Serializer, SafeRepresenter, Resolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ +            version=None, tags=None, sort_keys=True):
│ │          Emitter.__init__(self, stream, canonical=canonical,
│ │                  indent=indent, width=width,
│ │                  allow_unicode=allow_unicode, line_break=line_break)
│ │          Serializer.__init__(self, encoding=encoding,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          SafeRepresenter.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │  
│ │  class Dumper(Emitter, Serializer, Representer, Resolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ +            version=None, tags=None, sort_keys=True):
│ │          Emitter.__init__(self, stream, canonical=canonical,
│ │                  indent=indent, width=width,
│ │                  allow_unicode=allow_unicode, line_break=line_break)
│ │          Serializer.__init__(self, encoding=encoding,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          Representer.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │   --- PyYAML-3.13/lib/yaml/error.py
│ ├── +++ PyYAML-5.1/lib/yaml/error.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_yaml_ext.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_yaml_ext.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib3/yaml/composer.py
│ ├── +++ PyYAML-5.1/lib3/yaml/composer.py
│ │┄ Files similar despite different names (score: 4, lower is more similar)
│ │ @@ -68,17 +68,17 @@
│ │                  raise ComposerError(None, None, "found undefined alias %r"
│ │                          % anchor, event.start_mark)
│ │              return self.anchors[anchor]
│ │          event = self.peek_event()
│ │          anchor = event.anchor
│ │          if anchor is not None:
│ │              if anchor in self.anchors:
│ │ -                raise ComposerError("found duplicate anchor %r; first occurence"
│ │ +                raise ComposerError("found duplicate anchor %r; first occurrence"
│ │                          % anchor, self.anchors[anchor].start_mark,
│ │ -                        "second occurence", event.start_mark)
│ │ +                        "second occurrence", event.start_mark)
│ │          self.descend_resolver(parent, index)
│ │          if self.check_event(ScalarEvent):
│ │              node = self.compose_scalar_node(anchor)
│ │          elif self.check_event(SequenceStartEvent):
│ │              node = self.compose_sequence_node(anchor)
│ │          elif self.check_event(MappingStartEvent):
│ │              node = self.compose_mapping_node(anchor)
│ │   --- PyYAML-3.13/tests/lib3/test_recursive.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_recursive.py
│ │┄ Files similar despite different names (score: 2, lower is more similar)
│ │ @@ -27,15 +27,15 @@
│ │      exec(open(recursive_filename, 'rb').read(), context)
│ │      value1 = context['value']
│ │      output1 = None
│ │      value2 = None
│ │      output2 = None
│ │      try:
│ │          output1 = yaml.dump(value1)
│ │ -        value2 = yaml.load(output1)
│ │ +        value2 = yaml.full_load(output1)
│ │          output2 = yaml.dump(value2)
│ │          assert output1 == output2, (output1, output2)
│ │      finally:
│ │          if verbose:
│ │              print("VALUE1:", value1)
│ │              print("VALUE2:", value2)
│ │              print("OUTPUT1:")
│ │   --- PyYAML-3.13/tests/lib3/test_mark.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_mark.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib3/yaml/tokens.py
│ ├── +++ PyYAML-5.1/lib/yaml/tokens.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_tokens.py
│ ├── +++ PyYAML-5.1/tests/lib/test_tokens.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib3/yaml/parser.py
│ ├── +++ PyYAML-5.1/lib3/yaml/parser.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/spec-02-27.data
│ ├── +++ PyYAML-5.1/tests/data/spec-02-27.data
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/spec-10-08.data
│ ├── +++ PyYAML-5.1/tests/data/spec-10-08.data
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/spec-08-10.canonical
│ ├── +++ PyYAML-5.1/tests/data/spec-08-10.canonical
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/construct-binary-py2.code
│ ├── +++ PyYAML-5.1/tests/data/construct-binary-py2.code
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/invalid-utf8-byte.loader-error
│ ├── +++ PyYAML-5.1/tests/data/invalid-utf8-byte.loader-error
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/construct-binary-py3.code
│ ├── +++ PyYAML-5.1/tests/data/construct-binary-py3.code
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_emitter.py
│ ├── +++ PyYAML-5.1/tests/lib/test_emitter.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_canonical.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_canonical.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_yaml_ext.py
│ ├── +++ PyYAML-5.1/tests/lib/test_yaml_ext.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/tokens.py
│ ├── +++ PyYAML-5.1/lib3/yaml/tokens.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/LICENSE
│ ├── +++ PyYAML-5.1/LICENSE
│ │┄ Files similar despite different names (score: 47, lower is more similar)
│ │ @@ -1,8 +1,8 @@
│ │ -Copyright (c) 2017-2018 Ingy döt Net
│ │ +Copyright (c) 2017-2019 Ingy döt Net
│ │  Copyright (c) 2006-2016 Kirill Simonov
│ │  
│ │  Permission is hereby granted, free of charge, to any person obtaining a copy of
│ │  this software and associated documentation files (the "Software"), to deal in
│ │  the Software without restriction, including without limitation the rights to
│ │  use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
│ │  of the Software, and to permit persons to whom the Software is furnished to do
│ │   --- PyYAML-3.13/lib/yaml/events.py
│ ├── +++ PyYAML-5.1/lib/yaml/events.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/nodes.py
│ ├── +++ PyYAML-5.1/lib/yaml/nodes.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_structure.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_structure.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_input_output.py
│ ├── +++ PyYAML-5.1/tests/lib/test_input_output.py
│ │┄ Files similar despite different names (score: 16, lower is more similar)
│ │ @@ -13,45 +13,45 @@
│ │      srw = codecs.StreamReaderWriter(file, reader, writer, errors)
│ │      srw.encoding = encoding
│ │      return srw
│ │  
│ │  def test_unicode_input(unicode_filename, verbose=False):
│ │      data = open(unicode_filename, 'rb').read().decode('utf-8')
│ │      value = ' '.join(data.split())
│ │ -    output = yaml.load(_unicode_open(StringIO.StringIO(data.encode('utf-8')), 'utf-8'))
│ │ +    output = yaml.full_load(_unicode_open(StringIO.StringIO(data.encode('utf-8')), 'utf-8'))
│ │      assert output == value, (output, value)
│ │      for input in [data, data.encode('utf-8'),
│ │                      codecs.BOM_UTF8+data.encode('utf-8'),
│ │                      codecs.BOM_UTF16_BE+data.encode('utf-16-be'),
│ │                      codecs.BOM_UTF16_LE+data.encode('utf-16-le')]:
│ │          if verbose:
│ │              print "INPUT:", repr(input[:10]), "..."
│ │ -        output = yaml.load(input)
│ │ +        output = yaml.full_load(input)
│ │          assert output == value, (output, value)
│ │ -        output = yaml.load(StringIO.StringIO(input))
│ │ +        output = yaml.full_load(StringIO.StringIO(input))
│ │          assert output == value, (output, value)
│ │  
│ │  test_unicode_input.unittest = ['.unicode']
│ │  
│ │  def test_unicode_input_errors(unicode_filename, verbose=False):
│ │      data = open(unicode_filename, 'rb').read().decode('utf-8')
│ │ -    for input in [data.encode('latin1', 'ignore'),
│ │ -                    data.encode('utf-16-be'), data.encode('utf-16-le'),
│ │ -                    codecs.BOM_UTF8+data.encode('utf-16-be'),
│ │ -                    codecs.BOM_UTF16_BE+data.encode('utf-16-le'),
│ │ -                    codecs.BOM_UTF16_LE+data.encode('utf-8')+'!']:
│ │ +    for input in [data.encode('utf-16-be'),
│ │ +            data.encode('utf-16-le'),
│ │ +            codecs.BOM_UTF8+data.encode('utf-16-be'),
│ │ +            codecs.BOM_UTF8+data.encode('utf-16-le')]:
│ │ +
│ │          try:
│ │ -            yaml.load(input)
│ │ +            yaml.full_load(input)
│ │          except yaml.YAMLError, exc:
│ │              if verbose:
│ │                  print exc
│ │          else:
│ │              raise AssertionError("expected an exception")
│ │          try:
│ │ -            yaml.load(StringIO.StringIO(input))
│ │ +            yaml.full_load(StringIO.StringIO(input))
│ │          except yaml.YAMLError, exc:
│ │              if verbose:
│ │                  print exc
│ │          else:
│ │              raise AssertionError("expected an exception")
│ │  
│ │  test_unicode_input_errors.unittest = ['.unicode']
│ │ @@ -65,25 +65,15 @@
│ │              stream = StringIO.StringIO()
│ │              yaml.dump(value, _unicode_open(stream, 'utf-8'), encoding=encoding, allow_unicode=allow_unicode)
│ │              data2 = stream.getvalue()
│ │              data3 = yaml.dump(value, encoding=encoding, allow_unicode=allow_unicode)
│ │              stream = StringIO.StringIO()
│ │              yaml.dump(value, stream, encoding=encoding, allow_unicode=allow_unicode)
│ │              data4 = stream.getvalue()
│ │ -            for copy in [data1, data2, data3, data4]:
│ │ -                if allow_unicode:
│ │ -                    try:
│ │ -                        copy[4:].encode('ascii')
│ │ -                    except (UnicodeDecodeError, UnicodeEncodeError), exc:
│ │ -                        if verbose:
│ │ -                            print exc
│ │ -                    else:
│ │ -                        raise AssertionError("expected an exception")
│ │ -                else:
│ │ -                    copy[4:].encode('ascii')
│ │ +
│ │              assert isinstance(data1, str), (type(data1), encoding)
│ │              data1.decode('utf-8')
│ │              assert isinstance(data2, str), (type(data2), encoding)
│ │              data2.decode('utf-8')
│ │              if encoding is None:
│ │                  assert isinstance(data3, unicode), (type(data3), encoding)
│ │                  assert isinstance(data4, unicode), (type(data4), encoding)
│ │ @@ -144,8 +134,7 @@
│ │          output2.decode('utf-8')
│ │  
│ │  test_unicode_transfer.unittest = ['.unicode']
│ │  
│ │  if __name__ == '__main__':
│ │      import test_appliance
│ │      test_appliance.run(globals())
│ │ -
│ │   --- PyYAML-3.13/tests/data/resolver.path
│ ├── +++ PyYAML-5.1/tests/data/resolver.path
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib3/yaml/emitter.py
│ ├── +++ PyYAML-5.1/lib3/yaml/emitter.py
│ │┄ Files similar despite different names (score: 2, lower is more similar)
│ │ @@ -37,15 +37,15 @@
│ │  
│ │      def __init__(self, stream, canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None):
│ │  
│ │          # The stream should have the methods `write` and possibly `flush`.
│ │          self.stream = stream
│ │  
│ │ -        # Encoding can be overriden by STREAM-START.
│ │ +        # Encoding can be overridden by STREAM-START.
│ │          self.encoding = None
│ │  
│ │          # Emitter is a state machine with a stack of states to handle nested
│ │          # structures.
│ │          self.states = []
│ │          self.state = self.expect_stream_start
│ │  
│ │ @@ -600,15 +600,15 @@
│ │                  end += 1
│ │              else:
│ │                  if start < end:
│ │                      chunks.append(suffix[start:end])
│ │                  start = end = end+1
│ │                  data = ch.encode('utf-8')
│ │                  for ch in data:
│ │ -                    chunks.append('%%%02X' % ord(ch))
│ │ +                    chunks.append('%%%02X' % ch)
│ │          if start < end:
│ │              chunks.append(suffix[start:end])
│ │          suffix_text = ''.join(chunks)
│ │          if handle:
│ │              return '%s%s' % (handle, suffix_text)
│ │          else:
│ │              return '!<%s>' % suffix_text
│ │ @@ -648,15 +648,15 @@
│ │  
│ │          # Check document indicators.
│ │          if scalar.startswith('---') or scalar.startswith('...'):
│ │              block_indicators = True
│ │              flow_indicators = True
│ │  
│ │          # First character or preceded by a whitespace.
│ │ -        preceeded_by_whitespace = True
│ │ +        preceded_by_whitespace = True
│ │  
│ │          # Last character or followed by a whitespace.
│ │          followed_by_whitespace = (len(scalar) == 1 or
│ │                  scalar[1] in '\0 \t\r\n\x85\u2028\u2029')
│ │  
│ │          # The previous character is a space.
│ │          previous_space = False
│ │ @@ -667,15 +667,15 @@
│ │          index = 0
│ │          while index < len(scalar):
│ │              ch = scalar[index]
│ │  
│ │              # Check for indicators.
│ │              if index == 0:
│ │                  # Leading indicators are special characters.
│ │ -                if ch in '#,[]{}&*!|>\'\"%@`': 
│ │ +                if ch in '#,[]{}&*!|>\'\"%@`':
│ │                      flow_indicators = True
│ │                      block_indicators = True
│ │                  if ch in '?:':
│ │                      flow_indicators = True
│ │                      if followed_by_whitespace:
│ │                          block_indicators = True
│ │                  if ch == '-' and followed_by_whitespace:
│ │ @@ -685,24 +685,25 @@
│ │                  # Some indicators cannot appear within a scalar as well.
│ │                  if ch in ',?[]{}':
│ │                      flow_indicators = True
│ │                  if ch == ':':
│ │                      flow_indicators = True
│ │                      if followed_by_whitespace:
│ │                          block_indicators = True
│ │ -                if ch == '#' and preceeded_by_whitespace:
│ │ +                if ch == '#' and preceded_by_whitespace:
│ │                      flow_indicators = True
│ │                      block_indicators = True
│ │  
│ │              # Check for line breaks, special, and unicode characters.
│ │              if ch in '\n\x85\u2028\u2029':
│ │                  line_breaks = True
│ │              if not (ch == '\n' or '\x20' <= ch <= '\x7E'):
│ │                  if (ch == '\x85' or '\xA0' <= ch <= '\uD7FF'
│ │ -                        or '\uE000' <= ch <= '\uFFFD') and ch != '\uFEFF':
│ │ +                        or '\uE000' <= ch <= '\uFFFD'
│ │ +                        or '\U00010000' <= ch < '\U0010ffff') and ch != '\uFEFF':
│ │                      unicode_characters = True
│ │                      if not self.allow_unicode:
│ │                          special_characters = True
│ │                  else:
│ │                      special_characters = True
│ │  
│ │              # Detect important whitespace combinations.
│ │ @@ -726,15 +727,15 @@
│ │                  previous_break = True
│ │              else:
│ │                  previous_space = False
│ │                  previous_break = False
│ │  
│ │              # Prepare for the next character.
│ │              index += 1
│ │ -            preceeded_by_whitespace = (ch in '\0 \t\r\n\x85\u2028\u2029')
│ │ +            preceded_by_whitespace = (ch in '\0 \t\r\n\x85\u2028\u2029')
│ │              followed_by_whitespace = (index+1 >= len(scalar) or
│ │                      scalar[index+1] in '\0 \t\r\n\x85\u2028\u2029')
│ │  
│ │          # Let's decide what styles are allowed.
│ │          allow_flow_plain = True
│ │          allow_block_plain = True
│ │          allow_single_quoted = True
│ │ @@ -1130,8 +1131,7 @@
│ │                          data = data.encode(self.encoding)
│ │                      self.stream.write(data)
│ │                      start = end
│ │              if ch is not None:
│ │                  spaces = (ch == ' ')
│ │                  breaks = (ch in '\n\x85\u2028\u2029')
│ │              end += 1
│ │ -
│ │   --- PyYAML-3.13/tests/data/odd-utf16.stream-error
│ ├── +++ PyYAML-5.1/tests/data/odd-utf16.stream-error
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_errors.py
│ ├── +++ PyYAML-5.1/tests/lib/test_errors.py
│ │┄ Files similar despite different names (score: 14, lower is more similar)
│ │ @@ -1,35 +1,35 @@
│ │  
│ │  import yaml, test_emitter
│ │  
│ │  def test_loader_error(error_filename, verbose=False):
│ │      try:
│ │ -        list(yaml.load_all(open(error_filename, 'rb')))
│ │ +        list(yaml.load_all(open(error_filename, 'rb'), yaml.FullLoader))
│ │      except yaml.YAMLError, exc:
│ │          if verbose:
│ │              print "%s:" % exc.__class__.__name__, exc
│ │      else:
│ │          raise AssertionError("expected an exception")
│ │  
│ │  test_loader_error.unittest = ['.loader-error']
│ │  
│ │  def test_loader_error_string(error_filename, verbose=False):
│ │      try:
│ │ -        list(yaml.load_all(open(error_filename, 'rb').read()))
│ │ +        list(yaml.load_all(open(error_filename, 'rb').read(), yaml.FullLoader))
│ │      except yaml.YAMLError, exc:
│ │          if verbose:
│ │              print "%s:" % exc.__class__.__name__, exc
│ │      else:
│ │          raise AssertionError("expected an exception")
│ │  
│ │  test_loader_error_string.unittest = ['.loader-error']
│ │  
│ │  def test_loader_error_single(error_filename, verbose=False):
│ │      try:
│ │ -        yaml.load(open(error_filename, 'rb').read())
│ │ +        yaml.load(open(error_filename, 'rb').read(), yaml.FullLoader)
│ │      except yaml.YAMLError, exc:
│ │          if verbose:
│ │              print "%s:" % exc.__class__.__name__, exc
│ │      else:
│ │          raise AssertionError("expected an exception")
│ │  
│ │  test_loader_error_single.unittest = ['.single-loader-error']
│ │   --- PyYAML-3.13/examples/yaml-highlight/yaml_hl.cfg
│ ├── +++ PyYAML-5.1/examples/yaml-highlight/yaml_hl.cfg
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/canonical.py
│ ├── +++ PyYAML-5.1/tests/lib/canonical.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/ext/_yaml.c
│ ├── +++ PyYAML-5.1/ext/_yaml.c
│ │┄ Files similar despite different names (score: 7, lower is more similar)
│ │ @@ -1,17 +1,18 @@
│ │ -/* Generated by Cython 0.28.3 */
│ │ +/* Generated by Cython 0.29.5 */
│ │  
│ │  #define PY_SSIZE_T_CLEAN
│ │  #include "Python.h"
│ │  #ifndef Py_PYTHON_H
│ │      #error Python headers needed to compile C extensions, please install development version of Python.
│ │  #elif PY_VERSION_HEX < 0x02060000 || (0x03000000 <= PY_VERSION_HEX && PY_VERSION_HEX < 0x03030000)
│ │      #error Cython requires Python 2.6+ or Python 3.3+.
│ │  #else
│ │ -#define CYTHON_ABI "0_28_3"
│ │ +#define CYTHON_ABI "0_29_5"
│ │ +#define CYTHON_HEX_VERSION 0x001D05F0
│ │  #define CYTHON_FUTURE_DIVISION 0
│ │  #include <stddef.h>
│ │  #ifndef offsetof
│ │    #define offsetof(type, member) ( (size_t) & ((type*)0) -> member )
│ │  #endif
│ │  #if !defined(WIN32) && !defined(MS_WINDOWS)
│ │    #ifndef __stdcall
│ │ @@ -74,14 +75,18 @@
│ │    #define CYTHON_FAST_THREAD_STATE 0
│ │    #undef CYTHON_FAST_PYCALL
│ │    #define CYTHON_FAST_PYCALL 0
│ │    #undef CYTHON_PEP489_MULTI_PHASE_INIT
│ │    #define CYTHON_PEP489_MULTI_PHASE_INIT 0
│ │    #undef CYTHON_USE_TP_FINALIZE
│ │    #define CYTHON_USE_TP_FINALIZE 0
│ │ +  #undef CYTHON_USE_DICT_VERSIONS
│ │ +  #define CYTHON_USE_DICT_VERSIONS 0
│ │ +  #undef CYTHON_USE_EXC_INFO_STACK
│ │ +  #define CYTHON_USE_EXC_INFO_STACK 0
│ │  #elif defined(PYSTON_VERSION)
│ │    #define CYTHON_COMPILING_IN_PYPY 0
│ │    #define CYTHON_COMPILING_IN_PYSTON 1
│ │    #define CYTHON_COMPILING_IN_CPYTHON 0
│ │    #ifndef CYTHON_USE_TYPE_SLOTS
│ │      #define CYTHON_USE_TYPE_SLOTS 1
│ │    #endif
│ │ @@ -111,14 +116,18 @@
│ │    #define CYTHON_FAST_THREAD_STATE 0
│ │    #undef CYTHON_FAST_PYCALL
│ │    #define CYTHON_FAST_PYCALL 0
│ │    #undef CYTHON_PEP489_MULTI_PHASE_INIT
│ │    #define CYTHON_PEP489_MULTI_PHASE_INIT 0
│ │    #undef CYTHON_USE_TP_FINALIZE
│ │    #define CYTHON_USE_TP_FINALIZE 0
│ │ +  #undef CYTHON_USE_DICT_VERSIONS
│ │ +  #define CYTHON_USE_DICT_VERSIONS 0
│ │ +  #undef CYTHON_USE_EXC_INFO_STACK
│ │ +  #define CYTHON_USE_EXC_INFO_STACK 0
│ │  #else
│ │    #define CYTHON_COMPILING_IN_PYPY 0
│ │    #define CYTHON_COMPILING_IN_PYSTON 0
│ │    #define CYTHON_COMPILING_IN_CPYTHON 1
│ │    #ifndef CYTHON_USE_TYPE_SLOTS
│ │      #define CYTHON_USE_TYPE_SLOTS 1
│ │    #endif
│ │ @@ -164,28 +173,37 @@
│ │    #ifndef CYTHON_FAST_THREAD_STATE
│ │      #define CYTHON_FAST_THREAD_STATE 1
│ │    #endif
│ │    #ifndef CYTHON_FAST_PYCALL
│ │      #define CYTHON_FAST_PYCALL 1
│ │    #endif
│ │    #ifndef CYTHON_PEP489_MULTI_PHASE_INIT
│ │ -    #define CYTHON_PEP489_MULTI_PHASE_INIT (0 && PY_VERSION_HEX >= 0x03050000)
│ │ +    #define CYTHON_PEP489_MULTI_PHASE_INIT (PY_VERSION_HEX >= 0x03050000)
│ │    #endif
│ │    #ifndef CYTHON_USE_TP_FINALIZE
│ │      #define CYTHON_USE_TP_FINALIZE (PY_VERSION_HEX >= 0x030400a1)
│ │    #endif
│ │ +  #ifndef CYTHON_USE_DICT_VERSIONS
│ │ +    #define CYTHON_USE_DICT_VERSIONS (PY_VERSION_HEX >= 0x030600B1)
│ │ +  #endif
│ │ +  #ifndef CYTHON_USE_EXC_INFO_STACK
│ │ +    #define CYTHON_USE_EXC_INFO_STACK (PY_VERSION_HEX >= 0x030700A3)
│ │ +  #endif
│ │  #endif
│ │  #if !defined(CYTHON_FAST_PYCCALL)
│ │  #define CYTHON_FAST_PYCCALL  (CYTHON_FAST_PYCALL && PY_VERSION_HEX >= 0x030600B1)
│ │  #endif
│ │  #if CYTHON_USE_PYLONG_INTERNALS
│ │    #include "longintrepr.h"
│ │    #undef SHIFT
│ │    #undef BASE
│ │    #undef MASK
│ │ +  #ifdef SIZEOF_VOID_P
│ │ +    enum { __pyx_check_sizeof_voidp = 1 / (int)(SIZEOF_VOID_P == sizeof(void*)) };
│ │ +  #endif
│ │  #endif
│ │  #ifndef __has_attribute
│ │    #define __has_attribute(x) 0
│ │  #endif
│ │  #ifndef __has_cpp_attribute
│ │    #define __has_cpp_attribute(x) 0
│ │  #endif
│ │ @@ -304,36 +322,44 @@
│ │  #endif
│ │  #ifndef Py_TPFLAGS_HAVE_NEWBUFFER
│ │    #define Py_TPFLAGS_HAVE_NEWBUFFER 0
│ │  #endif
│ │  #ifndef Py_TPFLAGS_HAVE_FINALIZE
│ │    #define Py_TPFLAGS_HAVE_FINALIZE 0
│ │  #endif
│ │ +#ifndef METH_STACKLESS
│ │ +  #define METH_STACKLESS 0
│ │ +#endif
│ │  #if PY_VERSION_HEX <= 0x030700A3 || !defined(METH_FASTCALL)
│ │    #ifndef METH_FASTCALL
│ │       #define METH_FASTCALL 0x80
│ │    #endif
│ │    typedef PyObject *(*__Pyx_PyCFunctionFast) (PyObject *self, PyObject *const *args, Py_ssize_t nargs);
│ │    typedef PyObject *(*__Pyx_PyCFunctionFastWithKeywords) (PyObject *self, PyObject *const *args,
│ │                                                            Py_ssize_t nargs, PyObject *kwnames);
│ │  #else
│ │    #define __Pyx_PyCFunctionFast _PyCFunctionFast
│ │    #define __Pyx_PyCFunctionFastWithKeywords _PyCFunctionFastWithKeywords
│ │  #endif
│ │  #if CYTHON_FAST_PYCCALL
│ │  #define __Pyx_PyFastCFunction_Check(func)\
│ │ -    ((PyCFunction_Check(func) && (METH_FASTCALL == (PyCFunction_GET_FLAGS(func) & ~(METH_CLASS | METH_STATIC | METH_COEXIST | METH_KEYWORDS)))))
│ │ +    ((PyCFunction_Check(func) && (METH_FASTCALL == (PyCFunction_GET_FLAGS(func) & ~(METH_CLASS | METH_STATIC | METH_COEXIST | METH_KEYWORDS | METH_STACKLESS)))))
│ │  #else
│ │  #define __Pyx_PyFastCFunction_Check(func) 0
│ │  #endif
│ │  #if CYTHON_COMPILING_IN_PYPY && !defined(PyObject_Malloc)
│ │    #define PyObject_Malloc(s)   PyMem_Malloc(s)
│ │    #define PyObject_Free(p)     PyMem_Free(p)
│ │    #define PyObject_Realloc(p)  PyMem_Realloc(p)
│ │  #endif
│ │ +#if CYTHON_COMPILING_IN_CPYTHON && PY_VERSION_HEX < 0x030400A1
│ │ +  #define PyMem_RawMalloc(n)           PyMem_Malloc(n)
│ │ +  #define PyMem_RawRealloc(p, n)       PyMem_Realloc(p, n)
│ │ +  #define PyMem_RawFree(p)             PyMem_Free(p)
│ │ +#endif
│ │  #if CYTHON_COMPILING_IN_PYSTON
│ │    #define __Pyx_PyCode_HasFreeVars(co)  PyCode_HasFreeVars(co)
│ │    #define __Pyx_PyFrame_SetLineNumber(frame, lineno) PyFrame_SetLineNumber(frame, lineno)
│ │  #else
│ │    #define __Pyx_PyCode_HasFreeVars(co)  (PyCode_GetNumFree(co) > 0)
│ │    #define __Pyx_PyFrame_SetLineNumber(frame, lineno)  (frame)->f_lineno = (lineno)
│ │  #endif
│ │ @@ -348,15 +374,15 @@
│ │  #endif
│ │  #if PY_VERSION_HEX < 0x030700A2 && !defined(PyThread_tss_create) && !defined(Py_tss_NEEDS_INIT)
│ │  #include "pythread.h"
│ │  #define Py_tss_NEEDS_INIT 0
│ │  typedef int Py_tss_t;
│ │  static CYTHON_INLINE int PyThread_tss_create(Py_tss_t *key) {
│ │    *key = PyThread_create_key();
│ │ -  return 0; // PyThread_create_key reports success always
│ │ +  return 0;
│ │  }
│ │  static CYTHON_INLINE Py_tss_t * PyThread_tss_alloc(void) {
│ │    Py_tss_t *key = (Py_tss_t *)PyObject_Malloc(sizeof(Py_tss_t));
│ │    *key = Py_tss_NEEDS_INIT;
│ │    return key;
│ │  }
│ │  static CYTHON_INLINE void PyThread_tss_free(Py_tss_t *key) {
│ │ @@ -371,15 +397,15 @@
│ │  }
│ │  static CYTHON_INLINE int PyThread_tss_set(Py_tss_t *key, void *value) {
│ │    return PyThread_set_key_value(*key, value);
│ │  }
│ │  static CYTHON_INLINE void * PyThread_tss_get(Py_tss_t *key) {
│ │    return PyThread_get_key_value(*key);
│ │  }
│ │ -#endif // TSS (Thread Specific Storage) API
│ │ +#endif
│ │  #if CYTHON_COMPILING_IN_CPYTHON || defined(_PyDict_NewPresized)
│ │  #define __Pyx_PyDict_NewPresized(n)  ((n <= 8) ? PyDict_New() : _PyDict_NewPresized(n))
│ │  #else
│ │  #define __Pyx_PyDict_NewPresized(n)  PyDict_New()
│ │  #endif
│ │  #if PY_MAJOR_VERSION >= 3 || CYTHON_FUTURE_DIVISION
│ │    #define __Pyx_PyNumber_Divide(x,y)         PyNumber_TrueDivide(x,y)
│ │ @@ -433,16 +459,16 @@
│ │  #endif
│ │  #if CYTHON_COMPILING_IN_PYPY && !defined(PyByteArray_Check)
│ │    #define PyByteArray_Check(obj)  PyObject_TypeCheck(obj, &PyByteArray_Type)
│ │  #endif
│ │  #if CYTHON_COMPILING_IN_PYPY && !defined(PyObject_Format)
│ │    #define PyObject_Format(obj, fmt)  PyObject_CallMethod(obj, "__format__", "O", fmt)
│ │  #endif
│ │ -#define __Pyx_PyString_FormatSafe(a, b)   ((unlikely((a) == Py_None)) ? PyNumber_Remainder(a, b) : __Pyx_PyString_Format(a, b))
│ │ -#define __Pyx_PyUnicode_FormatSafe(a, b)  ((unlikely((a) == Py_None)) ? PyNumber_Remainder(a, b) : PyUnicode_Format(a, b))
│ │ +#define __Pyx_PyString_FormatSafe(a, b)   ((unlikely((a) == Py_None || (PyString_Check(b) && !PyString_CheckExact(b)))) ? PyNumber_Remainder(a, b) : __Pyx_PyString_Format(a, b))
│ │ +#define __Pyx_PyUnicode_FormatSafe(a, b)  ((unlikely((a) == Py_None || (PyUnicode_Check(b) && !PyUnicode_CheckExact(b)))) ? PyNumber_Remainder(a, b) : PyUnicode_Format(a, b))
│ │  #if PY_MAJOR_VERSION >= 3
│ │    #define __Pyx_PyString_Format(a, b)  PyUnicode_Format(a, b)
│ │  #else
│ │    #define __Pyx_PyString_Format(a, b)  PyString_Format(a, b)
│ │  #endif
│ │  #if PY_MAJOR_VERSION < 3 && !defined(PyObject_ASCII)
│ │    #define PyObject_ASCII(o)            PyObject_Repr(o)
│ │ @@ -587,14 +613,17 @@
│ │            likely(v < (type)PY_SSIZE_T_MAX ||\
│ │                   v == (type)PY_SSIZE_T_MAX)  &&\
│ │            (!is_signed || likely(v > (type)PY_SSIZE_T_MIN ||\
│ │                                  v == (type)PY_SSIZE_T_MIN)))  ||\
│ │      (sizeof(type) == sizeof(Py_ssize_t) &&\
│ │            (is_signed || likely(v < (type)PY_SSIZE_T_MAX ||\
│ │                                 v == (type)PY_SSIZE_T_MAX)))  )
│ │ +static CYTHON_INLINE int __Pyx_is_valid_index(Py_ssize_t i, Py_ssize_t limit) {
│ │ +    return (size_t) i < (size_t) limit;
│ │ +}
│ │  #if defined (__cplusplus) && __cplusplus >= 201103L
│ │      #include <cstdlib>
│ │      #define __Pyx_sst_abs(value) std::abs(value)
│ │  #elif SIZEOF_INT >= SIZEOF_SIZE_T
│ │      #define __Pyx_sst_abs(value) abs(value)
│ │  #elif SIZEOF_LONG >= SIZEOF_SIZE_T
│ │      #define __Pyx_sst_abs(value) labs(value)
│ │ @@ -645,14 +674,15 @@
│ │  #define __Pyx_PyUnicode_FromUnicode(u)       PyUnicode_FromUnicode(u, __Pyx_Py_UNICODE_strlen(u))
│ │  #define __Pyx_PyUnicode_FromUnicodeAndLength PyUnicode_FromUnicode
│ │  #define __Pyx_PyUnicode_AsUnicode            PyUnicode_AsUnicode
│ │  #define __Pyx_NewRef(obj) (Py_INCREF(obj), obj)
│ │  #define __Pyx_Owned_Py_None(b) __Pyx_NewRef(Py_None)
│ │  static CYTHON_INLINE PyObject * __Pyx_PyBool_FromLong(long b);
│ │  static CYTHON_INLINE int __Pyx_PyObject_IsTrue(PyObject*);
│ │ +static CYTHON_INLINE int __Pyx_PyObject_IsTrueAndDecref(PyObject*);
│ │  static CYTHON_INLINE PyObject* __Pyx_PyNumber_IntOrLong(PyObject* x);
│ │  #define __Pyx_PySequence_Tuple(obj)\
│ │      (likely(PyTuple_CheckExact(obj)) ? __Pyx_NewRef(obj) : PySequence_Tuple(obj))
│ │  static CYTHON_INLINE Py_ssize_t __Pyx_PyIndex_AsSsize_t(PyObject*);
│ │  static CYTHON_INLINE PyObject * __Pyx_PyInt_FromSize_t(size_t);
│ │  #if CYTHON_ASSUME_SAFE_MACROS
│ │  #define __pyx_PyFloat_AsDouble(x) (PyFloat_CheckExact(x) ? PyFloat_AS_DOUBLE(x) : PyFloat_AsDouble(x))
│ │ @@ -725,15 +755,15 @@
│ │      sys = PyImport_ImportModule("sys");
│ │      if (!sys) goto bad;
│ │      default_encoding = PyObject_CallMethod(sys, (char*) (const char*) "getdefaultencoding", NULL);
│ │      Py_DECREF(sys);
│ │      if (!default_encoding) goto bad;
│ │      default_encoding_c = PyBytes_AsString(default_encoding);
│ │      if (!default_encoding_c) goto bad;
│ │ -    __PYX_DEFAULT_STRING_ENCODING = (char*) malloc(strlen(default_encoding_c));
│ │ +    __PYX_DEFAULT_STRING_ENCODING = (char*) malloc(strlen(default_encoding_c) + 1);
│ │      if (!__PYX_DEFAULT_STRING_ENCODING) goto bad;
│ │      strcpy(__PYX_DEFAULT_STRING_ENCODING, default_encoding_c);
│ │      Py_DECREF(default_encoding);
│ │      return 0;
│ │  bad:
│ │      Py_XDECREF(default_encoding);
│ │      return -1;
│ │ @@ -1015,16 +1045,65 @@
│ │  
│ │  /* GetAttr.proto */
│ │  static CYTHON_INLINE PyObject *__Pyx_GetAttr(PyObject *, PyObject *);
│ │  
│ │  /* GetAttr3.proto */
│ │  static CYTHON_INLINE PyObject *__Pyx_GetAttr3(PyObject *, PyObject *, PyObject *);
│ │  
│ │ +/* PyDictVersioning.proto */
│ │ +#if CYTHON_USE_DICT_VERSIONS
│ │ +#define __PYX_DICT_VERSION_INIT  ((PY_UINT64_T) -1)
│ │ +#define __PYX_GET_DICT_VERSION(dict)  (((PyDictObject*)(dict))->ma_version_tag)
│ │ +#define __PYX_UPDATE_DICT_CACHE(dict, value, cache_var, version_var)\
│ │ +    (version_var) = __PYX_GET_DICT_VERSION(dict);\
│ │ +    (cache_var) = (value);
│ │ +#define __PYX_PY_DICT_LOOKUP_IF_MODIFIED(VAR, DICT, LOOKUP) {\
│ │ +    static PY_UINT64_T __pyx_dict_version = 0;\
│ │ +    static PyObject *__pyx_dict_cached_value = NULL;\
│ │ +    if (likely(__PYX_GET_DICT_VERSION(DICT) == __pyx_dict_version)) {\
│ │ +        (VAR) = __pyx_dict_cached_value;\
│ │ +    } else {\
│ │ +        (VAR) = __pyx_dict_cached_value = (LOOKUP);\
│ │ +        __pyx_dict_version = __PYX_GET_DICT_VERSION(DICT);\
│ │ +    }\
│ │ +}
│ │ +static CYTHON_INLINE PY_UINT64_T __Pyx_get_tp_dict_version(PyObject *obj);
│ │ +static CYTHON_INLINE PY_UINT64_T __Pyx_get_object_dict_version(PyObject *obj);
│ │ +static CYTHON_INLINE int __Pyx_object_dict_version_matches(PyObject* obj, PY_UINT64_T tp_dict_version, PY_UINT64_T obj_dict_version);
│ │ +#else
│ │ +#define __PYX_GET_DICT_VERSION(dict)  (0)
│ │ +#define __PYX_UPDATE_DICT_CACHE(dict, value, cache_var, version_var)
│ │ +#define __PYX_PY_DICT_LOOKUP_IF_MODIFIED(VAR, DICT, LOOKUP)  (VAR) = (LOOKUP);
│ │ +#endif
│ │ +
│ │  /* GetModuleGlobalName.proto */
│ │ -static CYTHON_INLINE PyObject *__Pyx_GetModuleGlobalName(PyObject *name);
│ │ +#if CYTHON_USE_DICT_VERSIONS
│ │ +#define __Pyx_GetModuleGlobalName(var, name)  {\
│ │ +    static PY_UINT64_T __pyx_dict_version = 0;\
│ │ +    static PyObject *__pyx_dict_cached_value = NULL;\
│ │ +    (var) = (likely(__pyx_dict_version == __PYX_GET_DICT_VERSION(__pyx_d))) ?\
│ │ +        (likely(__pyx_dict_cached_value) ? __Pyx_NewRef(__pyx_dict_cached_value) : __Pyx_GetBuiltinName(name)) :\
│ │ +        __Pyx__GetModuleGlobalName(name, &__pyx_dict_version, &__pyx_dict_cached_value);\
│ │ +}
│ │ +#define __Pyx_GetModuleGlobalNameUncached(var, name)  {\
│ │ +    PY_UINT64_T __pyx_dict_version;\
│ │ +    PyObject *__pyx_dict_cached_value;\
│ │ +    (var) = __Pyx__GetModuleGlobalName(name, &__pyx_dict_version, &__pyx_dict_cached_value);\
│ │ +}
│ │ +static PyObject *__Pyx__GetModuleGlobalName(PyObject *name, PY_UINT64_T *dict_version, PyObject **dict_cached_value);
│ │ +#else
│ │ +#define __Pyx_GetModuleGlobalName(var, name)  (var) = __Pyx__GetModuleGlobalName(name)
│ │ +#define __Pyx_GetModuleGlobalNameUncached(var, name)  (var) = __Pyx__GetModuleGlobalName(name)
│ │ +static CYTHON_INLINE PyObject *__Pyx__GetModuleGlobalName(PyObject *name);
│ │ +#endif
│ │ +
│ │ +/* GetTopmostException.proto */
│ │ +#if CYTHON_USE_EXC_INFO_STACK
│ │ +static _PyErr_StackItem * __Pyx_PyErr_GetTopmostException(PyThreadState *tstate);
│ │ +#endif
│ │  
│ │  /* SaveResetException.proto */
│ │  #if CYTHON_FAST_THREAD_STATE
│ │  #define __Pyx_ExceptionSave(type, value, tb)  __Pyx__ExceptionSave(__pyx_tstate, type, value, tb)
│ │  static CYTHON_INLINE void __Pyx__ExceptionSave(PyThreadState *tstate, PyObject **type, PyObject **value, PyObject **tb);
│ │  #define __Pyx_ExceptionReset(type, value, tb)  __Pyx__ExceptionReset(__pyx_tstate, type, value, tb)
│ │  static CYTHON_INLINE void __Pyx__ExceptionReset(PyThreadState *tstate, PyObject *type, PyObject *value, PyObject *tb);
│ │ @@ -1056,14 +1135,26 @@
│ │  #define __Pyx_PyFunction_FastCall(func, args, nargs)\
│ │      __Pyx_PyFunction_FastCallDict((func), (args), (nargs), NULL)
│ │  #if 1 || PY_VERSION_HEX < 0x030600B1
│ │  static PyObject *__Pyx_PyFunction_FastCallDict(PyObject *func, PyObject **args, int nargs, PyObject *kwargs);
│ │  #else
│ │  #define __Pyx_PyFunction_FastCallDict(func, args, nargs, kwargs) _PyFunction_FastCallDict(func, args, nargs, kwargs)
│ │  #endif
│ │ +#define __Pyx_BUILD_ASSERT_EXPR(cond)\
│ │ +    (sizeof(char [1 - 2*!(cond)]) - 1)
│ │ +#ifndef Py_MEMBER_SIZE
│ │ +#define Py_MEMBER_SIZE(type, member) sizeof(((type *)0)->member)
│ │ +#endif
│ │ +  static size_t __pyx_pyframe_localsplus_offset = 0;
│ │ +  #include "frameobject.h"
│ │ +  #define __Pxy_PyFrame_Initialize_Offsets()\
│ │ +    ((void)__Pyx_BUILD_ASSERT_EXPR(sizeof(PyFrameObject) == offsetof(PyFrameObject, f_localsplus) + Py_MEMBER_SIZE(PyFrameObject, f_localsplus)),\
│ │ +     (void)(__pyx_pyframe_localsplus_offset = ((size_t)PyFrame_Type.tp_basicsize) - Py_MEMBER_SIZE(PyFrameObject, f_localsplus)))
│ │ +  #define __Pyx_PyFrame_GetLocalsplus(frame)\
│ │ +    (assert(__pyx_pyframe_localsplus_offset), (PyObject **)(((char *)(frame)) + __pyx_pyframe_localsplus_offset))
│ │  #endif
│ │  
│ │  /* PyCFunctionFastCall.proto */
│ │  #if CYTHON_FAST_PYCCALL
│ │  static CYTHON_INLINE PyObject *__Pyx_PyCFunction_FastCall(PyObject *func, PyObject **args, Py_ssize_t nargs);
│ │  #else
│ │  #define __Pyx_PyCFunction_FastCall(func, args, nargs)  (assert(0), NULL)
│ │ @@ -1108,24 +1199,24 @@
│ │  #endif
│ │  
│ │  /* PyObjectCallMethO.proto */
│ │  #if CYTHON_COMPILING_IN_CPYTHON
│ │  static CYTHON_INLINE PyObject* __Pyx_PyObject_CallMethO(PyObject *func, PyObject *arg);
│ │  #endif
│ │  
│ │ -/* PyObjectCallOneArg.proto */
│ │ -static CYTHON_INLINE PyObject* __Pyx_PyObject_CallOneArg(PyObject *func, PyObject *arg);
│ │ -
│ │  /* PyObjectCallNoArg.proto */
│ │  #if CYTHON_COMPILING_IN_CPYTHON
│ │  static CYTHON_INLINE PyObject* __Pyx_PyObject_CallNoArg(PyObject *func);
│ │  #else
│ │  #define __Pyx_PyObject_CallNoArg(func) __Pyx_PyObject_Call(func, __pyx_empty_tuple, NULL)
│ │  #endif
│ │  
│ │ +/* PyObjectCallOneArg.proto */
│ │ +static CYTHON_INLINE PyObject* __Pyx_PyObject_CallOneArg(PyObject *func, PyObject *arg);
│ │ +
│ │  /* None.proto */
│ │  static CYTHON_INLINE void __Pyx_RaiseUnboundLocalError(const char *varname);
│ │  
│ │  /* ListAppend.proto */
│ │  #if CYTHON_USE_PYLIST_INTERNALS && CYTHON_ASSUME_SAFE_MACROS
│ │  static CYTHON_INLINE int __Pyx_PyList_Append(PyObject* list, PyObject* x) {
│ │      PyListObject* L = (PyListObject*) list;
│ │ @@ -1147,14 +1238,17 @@
│ │  #define __Pyx_PyObject_DelAttrStr(o,n) __Pyx_PyObject_SetAttrStr(o, n, NULL)
│ │  static CYTHON_INLINE int __Pyx_PyObject_SetAttrStr(PyObject* obj, PyObject* attr_name, PyObject* value);
│ │  #else
│ │  #define __Pyx_PyObject_DelAttrStr(o,n)   PyObject_DelAttr(o,n)
│ │  #define __Pyx_PyObject_SetAttrStr(o,n,v) PyObject_SetAttr(o,n,v)
│ │  #endif
│ │  
│ │ +/* PyObjectCall2Args.proto */
│ │ +static CYTHON_UNUSED PyObject* __Pyx_PyObject_Call2Args(PyObject* function, PyObject* arg1, PyObject* arg2);
│ │ +
│ │  /* HasAttr.proto */
│ │  static CYTHON_INLINE int __Pyx_HasAttr(PyObject *, PyObject *);
│ │  
│ │  /* IncludeStringH.proto */
│ │  #include <string.h>
│ │  
│ │  /* BytesEquals.proto */
│ │ @@ -1305,14 +1399,15 @@
│ │  static const char __pyx_k_TAG[] = "TAG";
│ │  static const char __pyx_k__10[] = ">";
│ │  static const char __pyx_k__19[] = "\r";
│ │  static const char __pyx_k__20[] = "\n";
│ │  static const char __pyx_k__21[] = "\r\n";
│ │  static const char __pyx_k_new[] = "__new__";
│ │  static const char __pyx_k_tag[] = "tag";
│ │ +static const char __pyx_k_Mark[] = "Mark";
│ │  static const char __pyx_k_YAML[] = "YAML";
│ │  static const char __pyx_k_dict[] = "__dict__";
│ │  static const char __pyx_k_file[] = "<file>";
│ │  static const char __pyx_k_line[] = "line";
│ │  static const char __pyx_k_main[] = "__main__";
│ │  static const char __pyx_k_name[] = "name";
│ │  static const char __pyx_k_read[] = "read";
│ │ @@ -1343,19 +1438,21 @@
│ │  static const char __pyx_k_pickle[] = "pickle";
│ │  static const char __pyx_k_reader[] = "reader";
│ │  static const char __pyx_k_reduce[] = "__reduce__";
│ │  static const char __pyx_k_stream[] = "stream";
│ │  static const char __pyx_k_tokens[] = "tokens";
│ │  static const char __pyx_k_update[] = "update";
│ │  static const char __pyx_k_yaml_2[] = "_yaml";
│ │ +static const char __pyx_k_CParser[] = "CParser";
│ │  static const char __pyx_k_emitter[] = "emitter";
│ │  static const char __pyx_k_pointer[] = "pointer";
│ │  static const char __pyx_k_resolve[] = "resolve";
│ │  static const char __pyx_k_scanner[] = "scanner";
│ │  static const char __pyx_k_version[] = "version";
│ │ +static const char __pyx_k_CEmitter[] = "CEmitter";
│ │  static const char __pyx_k_KeyToken[] = "KeyToken";
│ │  static const char __pyx_k_TagToken[] = "TagToken";
│ │  static const char __pyx_k_composer[] = "composer";
│ │  static const char __pyx_k_encoding[] = "encoding";
│ │  static const char __pyx_k_end_mark[] = "end_mark";
│ │  static const char __pyx_k_explicit[] = "explicit";
│ │  static const char __pyx_k_getstate[] = "__getstate__";
│ │ @@ -1424,17 +1521,17 @@
│ │  static const char __pyx_k_DocumentEndToken[] = "DocumentEndToken";
│ │  static const char __pyx_k_RepresenterError[] = "RepresenterError";
│ │  static const char __pyx_k_SequenceEndEvent[] = "SequenceEndEvent";
│ │  static const char __pyx_k_StreamStartEvent[] = "StreamStartEvent";
│ │  static const char __pyx_k_StreamStartToken[] = "StreamStartToken";
│ │  static const char __pyx_k_descend_resolver[] = "descend_resolver";
│ │  static const char __pyx_k_no_emitter_error[] = "no emitter error";
│ │ -static const char __pyx_k_second_occurence[] = "second occurence";
│ │  static const char __pyx_k_MappingStartEvent[] = "MappingStartEvent";
│ │  static const char __pyx_k_pyx_unpickle_Mark[] = "__pyx_unpickle_Mark";
│ │ +static const char __pyx_k_second_occurrence[] = "second occurrence";
│ │  static const char __pyx_k_DocumentStartEvent[] = "DocumentStartEvent";
│ │  static const char __pyx_k_DocumentStartToken[] = "DocumentStartToken";
│ │  static const char __pyx_k_SequenceStartEvent[] = "SequenceStartEvent";
│ │  static const char __pyx_k_cline_in_traceback[] = "cline_in_traceback";
│ │  static const char __pyx_k_get_version_string[] = "get_version_string";
│ │  static const char __pyx_k_unknown_event_type[] = "unknown event type";
│ │  static const char __pyx_k_unknown_token_type[] = "unknown token type";
│ │ @@ -1456,24 +1553,26 @@
│ │  static const char __pyx_k_tag_handle_must_be_a_string[] = "tag handle must be a string";
│ │  static const char __pyx_k_tag_prefix_must_be_a_string[] = "tag prefix must be a string";
│ │  static const char __pyx_k_serializer_is_already_opened[] = "serializer is already opened";
│ │  static const char __pyx_k_Pickling_of_struct_members_such[] = "Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)";
│ │  static const char __pyx_k_Incompatible_checksums_s_vs_0x3f[] = "Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))";
│ │  static const char __pyx_k_a_string_or_stream_input_is_requ[] = "a string or stream input is required";
│ │  static const char __pyx_k_expected_a_single_document_in_th[] = "expected a single document in the stream";
│ │ -static const char __pyx_k_found_duplicate_anchor_first_occ[] = "found duplicate anchor; first occurence";
│ │ +static const char __pyx_k_found_duplicate_anchor_first_occ[] = "found duplicate anchor; first occurrence";
│ │  static const char __pyx_k_self_parsed_event_cannot_be_conv[] = "self.parsed_event cannot be converted to a Python object for pickling";
│ │  static PyObject *__pyx_n_s_AliasEvent;
│ │  static PyObject *__pyx_n_s_AliasToken;
│ │  static PyObject *__pyx_n_s_AnchorToken;
│ │  static PyObject *__pyx_n_s_AttributeError;
│ │  static PyObject *__pyx_n_s_BlockEndToken;
│ │  static PyObject *__pyx_n_s_BlockEntryToken;
│ │  static PyObject *__pyx_n_s_BlockMappingStartToken;
│ │  static PyObject *__pyx_n_s_BlockSequenceStartToken;
│ │ +static PyObject *__pyx_n_s_CEmitter;
│ │ +static PyObject *__pyx_n_s_CParser;
│ │  static PyObject *__pyx_n_s_ComposerError;
│ │  static PyObject *__pyx_n_s_ConstructorError;
│ │  static PyObject *__pyx_n_s_DirectiveToken;
│ │  static PyObject *__pyx_n_s_DocumentEndEvent;
│ │  static PyObject *__pyx_n_s_DocumentEndToken;
│ │  static PyObject *__pyx_n_s_DocumentStartEvent;
│ │  static PyObject *__pyx_n_s_DocumentStartToken;
│ │ @@ -1484,14 +1583,15 @@
│ │  static PyObject *__pyx_n_s_FlowSequenceEndToken;
│ │  static PyObject *__pyx_n_s_FlowSequenceStartToken;
│ │  static PyObject *__pyx_kp_s_Incompatible_checksums_s_vs_0x3f;
│ │  static PyObject *__pyx_n_s_KeyToken;
│ │  static PyObject *__pyx_n_s_MappingEndEvent;
│ │  static PyObject *__pyx_n_s_MappingNode;
│ │  static PyObject *__pyx_n_s_MappingStartEvent;
│ │ +static PyObject *__pyx_n_s_Mark;
│ │  static PyObject *__pyx_n_s_MemoryError;
│ │  static PyObject *__pyx_n_s_ParserError;
│ │  static PyObject *__pyx_n_s_PickleError;
│ │  static PyObject *__pyx_kp_s_Pickling_of_struct_members_such;
│ │  static PyObject *__pyx_n_s_ReaderError;
│ │  static PyObject *__pyx_n_s_RepresenterError;
│ │  static PyObject *__pyx_n_s_ScalarEvent;
│ │ @@ -1607,16 +1707,16 @@
│ │  static PyObject *__pyx_n_s_reader;
│ │  static PyObject *__pyx_n_s_reduce;
│ │  static PyObject *__pyx_n_s_reduce_cython;
│ │  static PyObject *__pyx_n_s_reduce_ex;
│ │  static PyObject *__pyx_n_s_representer;
│ │  static PyObject *__pyx_n_s_resolve;
│ │  static PyObject *__pyx_n_s_scanner;
│ │ -static PyObject *__pyx_kp_s_second_occurence;
│ │ -static PyObject *__pyx_kp_u_second_occurence;
│ │ +static PyObject *__pyx_kp_s_second_occurrence;
│ │ +static PyObject *__pyx_kp_u_second_occurrence;
│ │  static PyObject *__pyx_kp_s_self_parsed_event_cannot_be_conv;
│ │  static PyObject *__pyx_n_s_serializer;
│ │  static PyObject *__pyx_kp_s_serializer_is_already_opened;
│ │  static PyObject *__pyx_kp_u_serializer_is_already_opened;
│ │  static PyObject *__pyx_kp_s_serializer_is_closed;
│ │  static PyObject *__pyx_kp_u_serializer_is_closed;
│ │  static PyObject *__pyx_kp_s_serializer_is_not_opened;
│ │ @@ -1731,55 +1831,19 @@
│ │  static PyObject *__pyx_tuple__34;
│ │  static PyObject *__pyx_tuple__35;
│ │  static PyObject *__pyx_tuple__36;
│ │  static PyObject *__pyx_tuple__37;
│ │  static PyObject *__pyx_tuple__38;
│ │  static PyObject *__pyx_tuple__39;
│ │  static PyObject *__pyx_tuple__40;
│ │ -static PyObject *__pyx_tuple__41;
│ │  static PyObject *__pyx_tuple__42;
│ │ -static PyObject *__pyx_tuple__43;
│ │  static PyObject *__pyx_tuple__44;
│ │ -static PyObject *__pyx_tuple__45;
│ │ -static PyObject *__pyx_tuple__46;
│ │ -static PyObject *__pyx_tuple__47;
│ │ -static PyObject *__pyx_tuple__48;
│ │ -static PyObject *__pyx_tuple__49;
│ │ -static PyObject *__pyx_tuple__50;
│ │ -static PyObject *__pyx_tuple__51;
│ │ -static PyObject *__pyx_tuple__52;
│ │ -static PyObject *__pyx_tuple__53;
│ │ -static PyObject *__pyx_tuple__54;
│ │ -static PyObject *__pyx_tuple__55;
│ │ -static PyObject *__pyx_tuple__56;
│ │ -static PyObject *__pyx_tuple__57;
│ │ -static PyObject *__pyx_tuple__58;
│ │ -static PyObject *__pyx_tuple__59;
│ │ -static PyObject *__pyx_tuple__60;
│ │ -static PyObject *__pyx_tuple__61;
│ │ -static PyObject *__pyx_tuple__62;
│ │ -static PyObject *__pyx_tuple__63;
│ │ -static PyObject *__pyx_tuple__64;
│ │ -static PyObject *__pyx_tuple__65;
│ │ -static PyObject *__pyx_tuple__66;
│ │ -static PyObject *__pyx_tuple__67;
│ │ -static PyObject *__pyx_tuple__68;
│ │ -static PyObject *__pyx_tuple__69;
│ │ -static PyObject *__pyx_tuple__70;
│ │ -static PyObject *__pyx_tuple__71;
│ │ -static PyObject *__pyx_tuple__72;
│ │ -static PyObject *__pyx_tuple__73;
│ │ -static PyObject *__pyx_tuple__74;
│ │ -static PyObject *__pyx_tuple__75;
│ │ -static PyObject *__pyx_tuple__76;
│ │ -static PyObject *__pyx_tuple__78;
│ │ -static PyObject *__pyx_tuple__80;
│ │ -static PyObject *__pyx_codeobj__77;
│ │ -static PyObject *__pyx_codeobj__79;
│ │ -static PyObject *__pyx_codeobj__81;
│ │ +static PyObject *__pyx_codeobj__41;
│ │ +static PyObject *__pyx_codeobj__43;
│ │ +static PyObject *__pyx_codeobj__45;
│ │  /* Late includes */
│ │  
│ │  /* "_yaml.pyx":4
│ │   * import yaml
│ │   * 
│ │   * def get_version_string():             # <<<<<<<<<<<<<<
│ │   *     cdef char *value
│ │ @@ -2562,16 +2626,16 @@
│ │    __Pyx_XGIVEREF(__pyx_r);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │  }
│ │  
│ │  /* "(tree fragment)":1
│ │   * def __reduce_cython__(self):             # <<<<<<<<<<<<<<
│ │ - *     cdef bint use_setstate
│ │ - *     state = (self.buffer, self.column, self.index, self.line, self.name, self.pointer)
│ │ + *     cdef tuple state
│ │ + *     cdef object _dict
│ │   */
│ │  
│ │  /* Python wrapper */
│ │  static PyObject *__pyx_pw_5_yaml_4Mark_7__reduce_cython__(PyObject *__pyx_v_self, CYTHON_UNUSED PyObject *unused); /*proto*/
│ │  static PyObject *__pyx_pw_5_yaml_4Mark_7__reduce_cython__(PyObject *__pyx_v_self, CYTHON_UNUSED PyObject *unused) {
│ │    PyObject *__pyx_r = 0;
│ │    __Pyx_RefNannyDeclarations
│ │ @@ -2580,42 +2644,42 @@
│ │  
│ │    /* function exit code */
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │  }
│ │  
│ │  static PyObject *__pyx_pf_5_yaml_4Mark_6__reduce_cython__(struct __pyx_obj_5_yaml_Mark *__pyx_v_self) {
│ │ +  PyObject *__pyx_v_state = 0;
│ │ +  PyObject *__pyx_v__dict = 0;
│ │    int __pyx_v_use_setstate;
│ │ -  PyObject *__pyx_v_state = NULL;
│ │ -  PyObject *__pyx_v__dict = NULL;
│ │    PyObject *__pyx_r = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    PyObject *__pyx_t_1 = NULL;
│ │    PyObject *__pyx_t_2 = NULL;
│ │    PyObject *__pyx_t_3 = NULL;
│ │    PyObject *__pyx_t_4 = NULL;
│ │    int __pyx_t_5;
│ │    int __pyx_t_6;
│ │    int __pyx_t_7;
│ │    __Pyx_RefNannySetupContext("__reduce_cython__", 0);
│ │  
│ │ -  /* "(tree fragment)":3
│ │ - * def __reduce_cython__(self):
│ │ +  /* "(tree fragment)":5
│ │ + *     cdef object _dict
│ │   *     cdef bint use_setstate
│ │   *     state = (self.buffer, self.column, self.index, self.line, self.name, self.pointer)             # <<<<<<<<<<<<<<
│ │   *     _dict = getattr(self, '__dict__', None)
│ │   *     if _dict is not None:
│ │   */
│ │ -  __pyx_t_1 = __Pyx_PyInt_From_int(__pyx_v_self->column); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 3, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_PyInt_From_int(__pyx_v_self->column); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │ -  __pyx_t_2 = __Pyx_PyInt_From_int(__pyx_v_self->index); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 3, __pyx_L1_error)
│ │ +  __pyx_t_2 = __Pyx_PyInt_From_int(__pyx_v_self->index); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │ -  __pyx_t_3 = __Pyx_PyInt_From_int(__pyx_v_self->line); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 3, __pyx_L1_error)
│ │ +  __pyx_t_3 = __Pyx_PyInt_From_int(__pyx_v_self->line); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_3);
│ │ -  __pyx_t_4 = PyTuple_New(6); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 3, __pyx_L1_error)
│ │ +  __pyx_t_4 = PyTuple_New(6); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __Pyx_INCREF(__pyx_v_self->buffer);
│ │    __Pyx_GIVEREF(__pyx_v_self->buffer);
│ │    PyTuple_SET_ITEM(__pyx_t_4, 0, __pyx_v_self->buffer);
│ │    __Pyx_GIVEREF(__pyx_t_1);
│ │    PyTuple_SET_ITEM(__pyx_t_4, 1, __pyx_t_1);
│ │    __Pyx_GIVEREF(__pyx_t_2);
│ │ @@ -2630,75 +2694,75 @@
│ │    PyTuple_SET_ITEM(__pyx_t_4, 5, __pyx_v_self->pointer);
│ │    __pyx_t_1 = 0;
│ │    __pyx_t_2 = 0;
│ │    __pyx_t_3 = 0;
│ │    __pyx_v_state = ((PyObject*)__pyx_t_4);
│ │    __pyx_t_4 = 0;
│ │  
│ │ -  /* "(tree fragment)":4
│ │ +  /* "(tree fragment)":6
│ │   *     cdef bint use_setstate
│ │   *     state = (self.buffer, self.column, self.index, self.line, self.name, self.pointer)
│ │   *     _dict = getattr(self, '__dict__', None)             # <<<<<<<<<<<<<<
│ │   *     if _dict is not None:
│ │   *         state += (_dict,)
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetAttr3(((PyObject *)__pyx_v_self), __pyx_n_s_dict, Py_None); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ +  __pyx_t_4 = __Pyx_GetAttr3(((PyObject *)__pyx_v_self), __pyx_n_s_dict, Py_None); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 6, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_v__dict = __pyx_t_4;
│ │    __pyx_t_4 = 0;
│ │  
│ │ -  /* "(tree fragment)":5
│ │ +  /* "(tree fragment)":7
│ │   *     state = (self.buffer, self.column, self.index, self.line, self.name, self.pointer)
│ │   *     _dict = getattr(self, '__dict__', None)
│ │   *     if _dict is not None:             # <<<<<<<<<<<<<<
│ │   *         state += (_dict,)
│ │   *         use_setstate = True
│ │   */
│ │    __pyx_t_5 = (__pyx_v__dict != Py_None);
│ │    __pyx_t_6 = (__pyx_t_5 != 0);
│ │    if (__pyx_t_6) {
│ │  
│ │ -    /* "(tree fragment)":6
│ │ +    /* "(tree fragment)":8
│ │   *     _dict = getattr(self, '__dict__', None)
│ │   *     if _dict is not None:
│ │   *         state += (_dict,)             # <<<<<<<<<<<<<<
│ │   *         use_setstate = True
│ │   *     else:
│ │   */
│ │ -    __pyx_t_4 = PyTuple_New(1); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 6, __pyx_L1_error)
│ │ +    __pyx_t_4 = PyTuple_New(1); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 8, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __Pyx_INCREF(__pyx_v__dict);
│ │      __Pyx_GIVEREF(__pyx_v__dict);
│ │      PyTuple_SET_ITEM(__pyx_t_4, 0, __pyx_v__dict);
│ │ -    __pyx_t_3 = PyNumber_InPlaceAdd(__pyx_v_state, __pyx_t_4); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 6, __pyx_L1_error)
│ │ +    __pyx_t_3 = PyNumber_InPlaceAdd(__pyx_v_state, __pyx_t_4); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 8, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │      __Pyx_DECREF_SET(__pyx_v_state, ((PyObject*)__pyx_t_3));
│ │      __pyx_t_3 = 0;
│ │  
│ │ -    /* "(tree fragment)":7
│ │ +    /* "(tree fragment)":9
│ │   *     if _dict is not None:
│ │   *         state += (_dict,)
│ │   *         use_setstate = True             # <<<<<<<<<<<<<<
│ │   *     else:
│ │   *         use_setstate = self.buffer is not None or self.name is not None or self.pointer is not None
│ │   */
│ │      __pyx_v_use_setstate = 1;
│ │  
│ │ -    /* "(tree fragment)":5
│ │ +    /* "(tree fragment)":7
│ │   *     state = (self.buffer, self.column, self.index, self.line, self.name, self.pointer)
│ │   *     _dict = getattr(self, '__dict__', None)
│ │   *     if _dict is not None:             # <<<<<<<<<<<<<<
│ │   *         state += (_dict,)
│ │   *         use_setstate = True
│ │   */
│ │      goto __pyx_L3;
│ │    }
│ │  
│ │ -  /* "(tree fragment)":9
│ │ +  /* "(tree fragment)":11
│ │   *         use_setstate = True
│ │   *     else:
│ │   *         use_setstate = self.buffer is not None or self.name is not None or self.pointer is not None             # <<<<<<<<<<<<<<
│ │   *     if use_setstate:
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, None), state
│ │   */
│ │    /*else*/ {
│ │ @@ -2720,108 +2784,108 @@
│ │      __pyx_t_7 = (__pyx_t_5 != 0);
│ │      __pyx_t_6 = __pyx_t_7;
│ │      __pyx_L4_bool_binop_done:;
│ │      __pyx_v_use_setstate = __pyx_t_6;
│ │    }
│ │    __pyx_L3:;
│ │  
│ │ -  /* "(tree fragment)":10
│ │ +  /* "(tree fragment)":12
│ │   *     else:
│ │   *         use_setstate = self.buffer is not None or self.name is not None or self.pointer is not None
│ │   *     if use_setstate:             # <<<<<<<<<<<<<<
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, None), state
│ │   *     else:
│ │   */
│ │    __pyx_t_6 = (__pyx_v_use_setstate != 0);
│ │    if (__pyx_t_6) {
│ │  
│ │ -    /* "(tree fragment)":11
│ │ +    /* "(tree fragment)":13
│ │   *         use_setstate = self.buffer is not None or self.name is not None or self.pointer is not None
│ │   *     if use_setstate:
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, None), state             # <<<<<<<<<<<<<<
│ │   *     else:
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, state)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_pyx_unpickle_Mark); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 11, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_pyx_unpickle_Mark); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 13, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │ -    __pyx_t_4 = PyTuple_New(3); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 11, __pyx_L1_error)
│ │ +    __pyx_t_4 = PyTuple_New(3); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 13, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __Pyx_INCREF(((PyObject *)Py_TYPE(((PyObject *)__pyx_v_self))));
│ │      __Pyx_GIVEREF(((PyObject *)Py_TYPE(((PyObject *)__pyx_v_self))));
│ │      PyTuple_SET_ITEM(__pyx_t_4, 0, ((PyObject *)Py_TYPE(((PyObject *)__pyx_v_self))));
│ │      __Pyx_INCREF(__pyx_int_66733494);
│ │      __Pyx_GIVEREF(__pyx_int_66733494);
│ │      PyTuple_SET_ITEM(__pyx_t_4, 1, __pyx_int_66733494);
│ │      __Pyx_INCREF(Py_None);
│ │      __Pyx_GIVEREF(Py_None);
│ │      PyTuple_SET_ITEM(__pyx_t_4, 2, Py_None);
│ │ -    __pyx_t_2 = PyTuple_New(3); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 11, __pyx_L1_error)
│ │ +    __pyx_t_2 = PyTuple_New(3); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 13, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │      __Pyx_GIVEREF(__pyx_t_3);
│ │      PyTuple_SET_ITEM(__pyx_t_2, 0, __pyx_t_3);
│ │      __Pyx_GIVEREF(__pyx_t_4);
│ │      PyTuple_SET_ITEM(__pyx_t_2, 1, __pyx_t_4);
│ │      __Pyx_INCREF(__pyx_v_state);
│ │      __Pyx_GIVEREF(__pyx_v_state);
│ │      PyTuple_SET_ITEM(__pyx_t_2, 2, __pyx_v_state);
│ │      __pyx_t_3 = 0;
│ │      __pyx_t_4 = 0;
│ │      __pyx_r = __pyx_t_2;
│ │      __pyx_t_2 = 0;
│ │      goto __pyx_L0;
│ │  
│ │ -    /* "(tree fragment)":10
│ │ +    /* "(tree fragment)":12
│ │   *     else:
│ │   *         use_setstate = self.buffer is not None or self.name is not None or self.pointer is not None
│ │   *     if use_setstate:             # <<<<<<<<<<<<<<
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, None), state
│ │   *     else:
│ │   */
│ │    }
│ │  
│ │ -  /* "(tree fragment)":13
│ │ +  /* "(tree fragment)":15
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, None), state
│ │   *     else:
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, state)             # <<<<<<<<<<<<<<
│ │   * def __setstate_cython__(self, __pyx_state):
│ │   *     __pyx_unpickle_Mark__set_state(self, __pyx_state)
│ │   */
│ │    /*else*/ {
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_pyx_unpickle_Mark); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 13, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_2, __pyx_n_s_pyx_unpickle_Mark); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 15, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │ -    __pyx_t_4 = PyTuple_New(3); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 13, __pyx_L1_error)
│ │ +    __pyx_t_4 = PyTuple_New(3); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 15, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __Pyx_INCREF(((PyObject *)Py_TYPE(((PyObject *)__pyx_v_self))));
│ │      __Pyx_GIVEREF(((PyObject *)Py_TYPE(((PyObject *)__pyx_v_self))));
│ │      PyTuple_SET_ITEM(__pyx_t_4, 0, ((PyObject *)Py_TYPE(((PyObject *)__pyx_v_self))));
│ │      __Pyx_INCREF(__pyx_int_66733494);
│ │      __Pyx_GIVEREF(__pyx_int_66733494);
│ │      PyTuple_SET_ITEM(__pyx_t_4, 1, __pyx_int_66733494);
│ │      __Pyx_INCREF(__pyx_v_state);
│ │      __Pyx_GIVEREF(__pyx_v_state);
│ │      PyTuple_SET_ITEM(__pyx_t_4, 2, __pyx_v_state);
│ │ -    __pyx_t_3 = PyTuple_New(2); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 13, __pyx_L1_error)
│ │ +    __pyx_t_3 = PyTuple_New(2); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 15, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │      __Pyx_GIVEREF(__pyx_t_2);
│ │      PyTuple_SET_ITEM(__pyx_t_3, 0, __pyx_t_2);
│ │      __Pyx_GIVEREF(__pyx_t_4);
│ │      PyTuple_SET_ITEM(__pyx_t_3, 1, __pyx_t_4);
│ │      __pyx_t_2 = 0;
│ │      __pyx_t_4 = 0;
│ │      __pyx_r = __pyx_t_3;
│ │      __pyx_t_3 = 0;
│ │      goto __pyx_L0;
│ │    }
│ │  
│ │    /* "(tree fragment)":1
│ │   * def __reduce_cython__(self):             # <<<<<<<<<<<<<<
│ │ - *     cdef bint use_setstate
│ │ - *     state = (self.buffer, self.column, self.index, self.line, self.name, self.pointer)
│ │ + *     cdef tuple state
│ │ + *     cdef object _dict
│ │   */
│ │  
│ │    /* function exit code */
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_1);
│ │    __Pyx_XDECREF(__pyx_t_2);
│ │    __Pyx_XDECREF(__pyx_t_3);
│ │ @@ -2832,15 +2896,15 @@
│ │    __Pyx_XDECREF(__pyx_v_state);
│ │    __Pyx_XDECREF(__pyx_v__dict);
│ │    __Pyx_XGIVEREF(__pyx_r);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │  }
│ │  
│ │ -/* "(tree fragment)":14
│ │ +/* "(tree fragment)":16
│ │   *     else:
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, state)
│ │   * def __setstate_cython__(self, __pyx_state):             # <<<<<<<<<<<<<<
│ │   *     __pyx_unpickle_Mark__set_state(self, __pyx_state)
│ │   */
│ │  
│ │  /* Python wrapper */
│ │ @@ -2858,25 +2922,25 @@
│ │  
│ │  static PyObject *__pyx_pf_5_yaml_4Mark_8__setstate_cython__(struct __pyx_obj_5_yaml_Mark *__pyx_v_self, PyObject *__pyx_v___pyx_state) {
│ │    PyObject *__pyx_r = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    PyObject *__pyx_t_1 = NULL;
│ │    __Pyx_RefNannySetupContext("__setstate_cython__", 0);
│ │  
│ │ -  /* "(tree fragment)":15
│ │ +  /* "(tree fragment)":17
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, state)
│ │   * def __setstate_cython__(self, __pyx_state):
│ │   *     __pyx_unpickle_Mark__set_state(self, __pyx_state)             # <<<<<<<<<<<<<<
│ │   */
│ │ -  if (!(likely(PyTuple_CheckExact(__pyx_v___pyx_state))||((__pyx_v___pyx_state) == Py_None)||(PyErr_Format(PyExc_TypeError, "Expected %.16s, got %.200s", "tuple", Py_TYPE(__pyx_v___pyx_state)->tp_name), 0))) __PYX_ERR(1, 15, __pyx_L1_error)
│ │ -  __pyx_t_1 = __pyx_f_5_yaml___pyx_unpickle_Mark__set_state(__pyx_v_self, ((PyObject*)__pyx_v___pyx_state)); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 15, __pyx_L1_error)
│ │ +  if (!(likely(PyTuple_CheckExact(__pyx_v___pyx_state))||((__pyx_v___pyx_state) == Py_None)||(PyErr_Format(PyExc_TypeError, "Expected %.16s, got %.200s", "tuple", Py_TYPE(__pyx_v___pyx_state)->tp_name), 0))) __PYX_ERR(1, 17, __pyx_L1_error)
│ │ +  __pyx_t_1 = __pyx_f_5_yaml___pyx_unpickle_Mark__set_state(__pyx_v_self, ((PyObject*)__pyx_v___pyx_state)); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 17, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │  
│ │ -  /* "(tree fragment)":14
│ │ +  /* "(tree fragment)":16
│ │   *     else:
│ │   *         return __pyx_unpickle_Mark, (type(self), 0x3fa45b6, state)
│ │   * def __setstate_cython__(self, __pyx_state):             # <<<<<<<<<<<<<<
│ │   *     __pyx_unpickle_Mark__set_state(self, __pyx_state)
│ │   */
│ │  
│ │    /* function exit code */
│ │ @@ -3074,17 +3138,17 @@
│ │   *         except AttributeError:
│ │   *             is_readable = 0             # <<<<<<<<<<<<<<
│ │   *         self.unicode_source = 0
│ │   *         if is_readable:
│ │   */
│ │        __Pyx_INCREF(__pyx_int_0);
│ │        __Pyx_DECREF_SET(__pyx_v_is_readable, __pyx_int_0);
│ │ -      __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -      __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ -      __Pyx_DECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │ +      __Pyx_XDECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ +      __Pyx_XDECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ +      __Pyx_XDECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │        goto __pyx_L5_exception_handled;
│ │      }
│ │      goto __pyx_L6_except_error;
│ │      __pyx_L6_except_error:;
│ │  
│ │      /* "_yaml.pyx":268
│ │   *         self.parsed_event.type = YAML_NO_EVENT
│ │ @@ -3245,17 +3309,17 @@
│ │            __Pyx_INCREF(__pyx_kp_u_file);
│ │            __Pyx_GIVEREF(__pyx_kp_u_file);
│ │            __Pyx_GOTREF(__pyx_v_self->stream_name);
│ │            __Pyx_DECREF(__pyx_v_self->stream_name);
│ │            __pyx_v_self->stream_name = __pyx_kp_u_file;
│ │          }
│ │          __pyx_L21:;
│ │ -        __Pyx_DECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │ -        __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ -        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ +        __Pyx_XDECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │ +        __Pyx_XDECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ +        __Pyx_XDECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │          goto __pyx_L14_exception_handled;
│ │        }
│ │        goto __pyx_L15_except_error;
│ │        __pyx_L15_except_error:;
│ │  
│ │        /* "_yaml.pyx":275
│ │   *         if is_readable:
│ │ @@ -3763,22 +3827,14 @@
│ │   * 
│ │   *     cdef object _parser_error(self):
│ │   *         if self.parser.error == YAML_MEMORY_ERROR:             # <<<<<<<<<<<<<<
│ │   *             return MemoryError
│ │   *         elif self.parser.error == YAML_READER_ERROR:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":320
│ │ - *         if self.parser.error == YAML_MEMORY_ERROR:
│ │ - *             return MemoryError
│ │ - *         elif self.parser.error == YAML_READER_ERROR:             # <<<<<<<<<<<<<<
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 return ReaderError(self.stream_name, self.parser.problem_offset,
│ │ - */
│ │      case YAML_READER_ERROR:
│ │  
│ │      /* "_yaml.pyx":321
│ │   *             return MemoryError
│ │   *         elif self.parser.error == YAML_READER_ERROR:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 return ReaderError(self.stream_name, self.parser.problem_offset,
│ │ @@ -3791,15 +3847,15 @@
│ │   *         elif self.parser.error == YAML_READER_ERROR:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 return ReaderError(self.stream_name, self.parser.problem_offset,             # <<<<<<<<<<<<<<
│ │   *                         self.parser.problem_value, '?', self.parser.problem)
│ │   *             else:
│ │   */
│ │        __Pyx_XDECREF(__pyx_r);
│ │ -      __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_ReaderError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 322, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_ReaderError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 322, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │        __pyx_t_4 = __Pyx_PyInt_FromSize_t(__pyx_v_self->parser.problem_offset); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 322, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_4);
│ │  
│ │        /* "_yaml.pyx":323
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 return ReaderError(self.stream_name, self.parser.problem_offset,
│ │ @@ -3889,15 +3945,15 @@
│ │   *             else:
│ │   *                 return ReaderError(self.stream_name, self.parser.problem_offset,             # <<<<<<<<<<<<<<
│ │   *                         self.parser.problem_value, u'?', PyUnicode_FromString(self.parser.problem))
│ │   *         elif self.parser.error == YAML_SCANNER_ERROR    \
│ │   */
│ │      /*else*/ {
│ │        __Pyx_XDECREF(__pyx_r);
│ │ -      __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_ReaderError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 325, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_ReaderError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 325, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │        __pyx_t_9 = __Pyx_PyInt_FromSize_t(__pyx_v_self->parser.problem_offset); if (unlikely(!__pyx_t_9)) __PYX_ERR(0, 325, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_9);
│ │  
│ │        /* "_yaml.pyx":326
│ │   *             else:
│ │   *                 return ReaderError(self.stream_name, self.parser.problem_offset,
│ │ @@ -3978,31 +4034,23 @@
│ │   *         if self.parser.error == YAML_MEMORY_ERROR:
│ │   *             return MemoryError
│ │   *         elif self.parser.error == YAML_READER_ERROR:             # <<<<<<<<<<<<<<
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 return ReaderError(self.stream_name, self.parser.problem_offset,
│ │   */
│ │      break;
│ │ +    case YAML_SCANNER_ERROR:
│ │  
│ │      /* "_yaml.pyx":327
│ │   *                 return ReaderError(self.stream_name, self.parser.problem_offset,
│ │   *                         self.parser.problem_value, u'?', PyUnicode_FromString(self.parser.problem))
│ │   *         elif self.parser.error == YAML_SCANNER_ERROR    \             # <<<<<<<<<<<<<<
│ │   *                 or self.parser.error == YAML_PARSER_ERROR:
│ │   *             context_mark = None
│ │   */
│ │ -    case YAML_SCANNER_ERROR:
│ │ -
│ │ -    /* "_yaml.pyx":328
│ │ - *                         self.parser.problem_value, u'?', PyUnicode_FromString(self.parser.problem))
│ │ - *         elif self.parser.error == YAML_SCANNER_ERROR    \
│ │ - *                 or self.parser.error == YAML_PARSER_ERROR:             # <<<<<<<<<<<<<<
│ │ - *             context_mark = None
│ │ - *             problem_mark = None
│ │ - */
│ │      case YAML_PARSER_ERROR:
│ │  
│ │      /* "_yaml.pyx":329
│ │   *         elif self.parser.error == YAML_SCANNER_ERROR    \
│ │   *                 or self.parser.error == YAML_PARSER_ERROR:
│ │   *             context_mark = None             # <<<<<<<<<<<<<<
│ │   *             problem_mark = None
│ │ @@ -4322,15 +4370,15 @@
│ │   *                 problem = PyUnicode_FromString(self.parser.problem)
│ │   *             if self.parser.error == YAML_SCANNER_ERROR:
│ │   *                 return ScannerError(context, context_mark, problem, problem_mark)             # <<<<<<<<<<<<<<
│ │   *             else:
│ │   *                 return ParserError(context, context_mark, problem, problem_mark)
│ │   */
│ │        __Pyx_XDECREF(__pyx_r);
│ │ -      __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScannerError); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 352, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_2, __pyx_n_s_ScannerError); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 352, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_2);
│ │        __pyx_t_5 = NULL;
│ │        __pyx_t_8 = 0;
│ │        if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_2))) {
│ │          __pyx_t_5 = PyMethod_GET_SELF(__pyx_t_2);
│ │          if (likely(__pyx_t_5)) {
│ │            PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_2);
│ │ @@ -4397,15 +4445,15 @@
│ │   *             else:
│ │   *                 return ParserError(context, context_mark, problem, problem_mark)             # <<<<<<<<<<<<<<
│ │   *         if PY_MAJOR_VERSION < 3:
│ │   *             raise ValueError("no parser error")
│ │   */
│ │      /*else*/ {
│ │        __Pyx_XDECREF(__pyx_r);
│ │ -      __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_ParserError); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 354, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_2, __pyx_n_s_ParserError); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 354, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_2);
│ │        __pyx_t_7 = NULL;
│ │        __pyx_t_8 = 0;
│ │        if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_2))) {
│ │          __pyx_t_7 = PyMethod_GET_SELF(__pyx_t_2);
│ │          if (likely(__pyx_t_7)) {
│ │            PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_2);
│ │ @@ -5031,22 +5079,14 @@
│ │   *                 token.end_mark.column,
│ │   *                 None, None)
│ │   *         if token.type == YAML_NO_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return None
│ │   *         elif token.type == YAML_STREAM_START_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":399
│ │ - *         if token.type == YAML_NO_TOKEN:
│ │ - *             return None
│ │ - *         elif token.type == YAML_STREAM_START_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             encoding = None
│ │ - *             if token.data.stream_start.encoding == YAML_UTF8_ENCODING:
│ │ - */
│ │      case YAML_STREAM_START_TOKEN:
│ │  
│ │      /* "_yaml.pyx":400
│ │   *             return None
│ │   *         elif token.type == YAML_STREAM_START_TOKEN:
│ │   *             encoding = None             # <<<<<<<<<<<<<<
│ │   *             if token.data.stream_start.encoding == YAML_UTF8_ENCODING:
│ │ @@ -5098,22 +5138,14 @@
│ │   *         elif token.type == YAML_STREAM_START_TOKEN:
│ │   *             encoding = None
│ │   *             if token.data.stream_start.encoding == YAML_UTF8_ENCODING:             # <<<<<<<<<<<<<<
│ │   *                 if self.unicode_source == 0:
│ │   *                     encoding = u"utf-8"
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":404
│ │ - *                 if self.unicode_source == 0:
│ │ - *                     encoding = u"utf-8"
│ │ - *             elif token.data.stream_start.encoding == YAML_UTF16LE_ENCODING:             # <<<<<<<<<<<<<<
│ │ - *                 encoding = u"utf-16-le"
│ │ - *             elif token.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │ - */
│ │        case YAML_UTF16LE_ENCODING:
│ │  
│ │        /* "_yaml.pyx":405
│ │   *                     encoding = u"utf-8"
│ │   *             elif token.data.stream_start.encoding == YAML_UTF16LE_ENCODING:
│ │   *                 encoding = u"utf-16-le"             # <<<<<<<<<<<<<<
│ │   *             elif token.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │ @@ -5126,22 +5158,14 @@
│ │   *                 if self.unicode_source == 0:
│ │   *                     encoding = u"utf-8"
│ │   *             elif token.data.stream_start.encoding == YAML_UTF16LE_ENCODING:             # <<<<<<<<<<<<<<
│ │   *                 encoding = u"utf-16-le"
│ │   *             elif token.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":406
│ │ - *             elif token.data.stream_start.encoding == YAML_UTF16LE_ENCODING:
│ │ - *                 encoding = u"utf-16-le"
│ │ - *             elif token.data.stream_start.encoding == YAML_UTF16BE_ENCODING:             # <<<<<<<<<<<<<<
│ │ - *                 encoding = u"utf-16-be"
│ │ - *             return StreamStartToken(start_mark, end_mark, encoding)
│ │ - */
│ │        case YAML_UTF16BE_ENCODING:
│ │  
│ │        /* "_yaml.pyx":407
│ │   *                 encoding = u"utf-16-le"
│ │   *             elif token.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │   *                 encoding = u"utf-16-be"             # <<<<<<<<<<<<<<
│ │   *             return StreamStartToken(start_mark, end_mark, encoding)
│ │ @@ -5165,15 +5189,15 @@
│ │   *             elif token.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │   *                 encoding = u"utf-16-be"
│ │   *             return StreamStartToken(start_mark, end_mark, encoding)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_STREAM_END_TOKEN:
│ │   *             return StreamEndToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_StreamStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 408, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_StreamStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 408, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -5227,33 +5251,25 @@
│ │   *         if token.type == YAML_NO_TOKEN:
│ │   *             return None
│ │   *         elif token.type == YAML_STREAM_START_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             encoding = None
│ │   *             if token.data.stream_start.encoding == YAML_UTF8_ENCODING:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":409
│ │ - *                 encoding = u"utf-16-be"
│ │ - *             return StreamStartToken(start_mark, end_mark, encoding)
│ │ - *         elif token.type == YAML_STREAM_END_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return StreamEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_VERSION_DIRECTIVE_TOKEN:
│ │ - */
│ │      case YAML_STREAM_END_TOKEN:
│ │  
│ │      /* "_yaml.pyx":410
│ │   *             return StreamStartToken(start_mark, end_mark, encoding)
│ │   *         elif token.type == YAML_STREAM_END_TOKEN:
│ │   *             return StreamEndToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_VERSION_DIRECTIVE_TOKEN:
│ │   *             return DirectiveToken(u"YAML",
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_StreamEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 410, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_StreamEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 410, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -5304,33 +5320,25 @@
│ │   *                 encoding = u"utf-16-be"
│ │   *             return StreamStartToken(start_mark, end_mark, encoding)
│ │   *         elif token.type == YAML_STREAM_END_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return StreamEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_VERSION_DIRECTIVE_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":411
│ │ - *         elif token.type == YAML_STREAM_END_TOKEN:
│ │ - *             return StreamEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_VERSION_DIRECTIVE_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return DirectiveToken(u"YAML",
│ │ - *                     (token.data.version_directive.major,
│ │ - */
│ │      case YAML_VERSION_DIRECTIVE_TOKEN:
│ │  
│ │      /* "_yaml.pyx":412
│ │   *             return StreamEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_VERSION_DIRECTIVE_TOKEN:
│ │   *             return DirectiveToken(u"YAML",             # <<<<<<<<<<<<<<
│ │   *                     (token.data.version_directive.major,
│ │   *                         token.data.version_directive.minor),
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_DirectiveToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 412, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_DirectiveToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 412, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │  
│ │      /* "_yaml.pyx":413
│ │   *         elif token.type == YAML_VERSION_DIRECTIVE_TOKEN:
│ │   *             return DirectiveToken(u"YAML",
│ │   *                     (token.data.version_directive.major,             # <<<<<<<<<<<<<<
│ │   *                         token.data.version_directive.minor),
│ │ @@ -5433,22 +5441,14 @@
│ │   *         elif token.type == YAML_STREAM_END_TOKEN:
│ │   *             return StreamEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_VERSION_DIRECTIVE_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return DirectiveToken(u"YAML",
│ │   *                     (token.data.version_directive.major,
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":416
│ │ - *                         token.data.version_directive.minor),
│ │ - *                     start_mark, end_mark)
│ │ - *         elif token.type == YAML_TAG_DIRECTIVE_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             handle = PyUnicode_FromString(token.data.tag_directive.handle)
│ │ - *             prefix = PyUnicode_FromString(token.data.tag_directive.prefix)
│ │ - */
│ │      case YAML_TAG_DIRECTIVE_TOKEN:
│ │  
│ │      /* "_yaml.pyx":417
│ │   *                     start_mark, end_mark)
│ │   *         elif token.type == YAML_TAG_DIRECTIVE_TOKEN:
│ │   *             handle = PyUnicode_FromString(token.data.tag_directive.handle)             # <<<<<<<<<<<<<<
│ │   *             prefix = PyUnicode_FromString(token.data.tag_directive.prefix)
│ │ @@ -5475,15 +5475,15 @@
│ │   *             handle = PyUnicode_FromString(token.data.tag_directive.handle)
│ │   *             prefix = PyUnicode_FromString(token.data.tag_directive.prefix)
│ │   *             return DirectiveToken(u"TAG", (handle, prefix),             # <<<<<<<<<<<<<<
│ │   *                     start_mark, end_mark)
│ │   *         elif token.type == YAML_DOCUMENT_START_TOKEN:
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_DirectiveToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 419, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_DirectiveToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 419, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = PyTuple_New(2); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 419, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __Pyx_INCREF(__pyx_v_handle);
│ │      __Pyx_GIVEREF(__pyx_v_handle);
│ │      PyTuple_SET_ITEM(__pyx_t_4, 0, __pyx_v_handle);
│ │      __Pyx_INCREF(__pyx_v_prefix);
│ │ @@ -5558,33 +5558,25 @@
│ │   *                         token.data.version_directive.minor),
│ │   *                     start_mark, end_mark)
│ │   *         elif token.type == YAML_TAG_DIRECTIVE_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             handle = PyUnicode_FromString(token.data.tag_directive.handle)
│ │   *             prefix = PyUnicode_FromString(token.data.tag_directive.prefix)
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":421
│ │ - *             return DirectiveToken(u"TAG", (handle, prefix),
│ │ - *                     start_mark, end_mark)
│ │ - *         elif token.type == YAML_DOCUMENT_START_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return DocumentStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_DOCUMENT_END_TOKEN:
│ │ - */
│ │      case YAML_DOCUMENT_START_TOKEN:
│ │  
│ │      /* "_yaml.pyx":422
│ │   *                     start_mark, end_mark)
│ │   *         elif token.type == YAML_DOCUMENT_START_TOKEN:
│ │   *             return DocumentStartToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_DOCUMENT_END_TOKEN:
│ │   *             return DocumentEndToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_DocumentStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 422, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_DocumentStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 422, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -5635,33 +5627,25 @@
│ │   *             return DirectiveToken(u"TAG", (handle, prefix),
│ │   *                     start_mark, end_mark)
│ │   *         elif token.type == YAML_DOCUMENT_START_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return DocumentStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_DOCUMENT_END_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":423
│ │ - *         elif token.type == YAML_DOCUMENT_START_TOKEN:
│ │ - *             return DocumentStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_DOCUMENT_END_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return DocumentEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:
│ │ - */
│ │      case YAML_DOCUMENT_END_TOKEN:
│ │  
│ │      /* "_yaml.pyx":424
│ │   *             return DocumentStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_DOCUMENT_END_TOKEN:
│ │   *             return DocumentEndToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:
│ │   *             return BlockSequenceStartToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_DocumentEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 424, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_DocumentEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 424, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -5712,33 +5696,25 @@
│ │   *         elif token.type == YAML_DOCUMENT_START_TOKEN:
│ │   *             return DocumentStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_DOCUMENT_END_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return DocumentEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":425
│ │ - *         elif token.type == YAML_DOCUMENT_END_TOKEN:
│ │ - *             return DocumentEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return BlockSequenceStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:
│ │ - */
│ │      case YAML_BLOCK_SEQUENCE_START_TOKEN:
│ │  
│ │      /* "_yaml.pyx":426
│ │   *             return DocumentEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:
│ │   *             return BlockSequenceStartToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:
│ │   *             return BlockMappingStartToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_BlockSequenceStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 426, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_BlockSequenceStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 426, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -5789,33 +5765,25 @@
│ │   *         elif token.type == YAML_DOCUMENT_END_TOKEN:
│ │   *             return DocumentEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return BlockSequenceStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":427
│ │ - *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:
│ │ - *             return BlockSequenceStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return BlockMappingStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_END_TOKEN:
│ │ - */
│ │      case YAML_BLOCK_MAPPING_START_TOKEN:
│ │  
│ │      /* "_yaml.pyx":428
│ │   *             return BlockSequenceStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:
│ │   *             return BlockMappingStartToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_BLOCK_END_TOKEN:
│ │   *             return BlockEndToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_BlockMappingStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 428, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_BlockMappingStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 428, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -5866,33 +5834,25 @@
│ │   *         elif token.type == YAML_BLOCK_SEQUENCE_START_TOKEN:
│ │   *             return BlockSequenceStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return BlockMappingStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_END_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":429
│ │ - *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:
│ │ - *             return BlockMappingStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_END_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return BlockEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:
│ │ - */
│ │      case YAML_BLOCK_END_TOKEN:
│ │  
│ │      /* "_yaml.pyx":430
│ │   *             return BlockMappingStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_END_TOKEN:
│ │   *             return BlockEndToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:
│ │   *             return FlowSequenceStartToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_BlockEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 430, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_BlockEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 430, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -5943,33 +5903,25 @@
│ │   *         elif token.type == YAML_BLOCK_MAPPING_START_TOKEN:
│ │   *             return BlockMappingStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_END_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return BlockEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":431
│ │ - *         elif token.type == YAML_BLOCK_END_TOKEN:
│ │ - *             return BlockEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return FlowSequenceStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:
│ │ - */
│ │      case YAML_FLOW_SEQUENCE_START_TOKEN:
│ │  
│ │      /* "_yaml.pyx":432
│ │   *             return BlockEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:
│ │   *             return FlowSequenceStartToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:
│ │   *             return FlowSequenceEndToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_FlowSequenceStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 432, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_FlowSequenceStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 432, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6020,33 +5972,25 @@
│ │   *         elif token.type == YAML_BLOCK_END_TOKEN:
│ │   *             return BlockEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return FlowSequenceStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":433
│ │ - *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:
│ │ - *             return FlowSequenceStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return FlowSequenceEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:
│ │ - */
│ │      case YAML_FLOW_SEQUENCE_END_TOKEN:
│ │  
│ │      /* "_yaml.pyx":434
│ │   *             return FlowSequenceStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:
│ │   *             return FlowSequenceEndToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:
│ │   *             return FlowMappingStartToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_FlowSequenceEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 434, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_FlowSequenceEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 434, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6097,33 +6041,25 @@
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_START_TOKEN:
│ │   *             return FlowSequenceStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return FlowSequenceEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":435
│ │ - *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:
│ │ - *             return FlowSequenceEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return FlowMappingStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:
│ │ - */
│ │      case YAML_FLOW_MAPPING_START_TOKEN:
│ │  
│ │      /* "_yaml.pyx":436
│ │   *             return FlowSequenceEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:
│ │   *             return FlowMappingStartToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:
│ │   *             return FlowMappingEndToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_FlowMappingStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 436, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_FlowMappingStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 436, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6174,33 +6110,25 @@
│ │   *         elif token.type == YAML_FLOW_SEQUENCE_END_TOKEN:
│ │   *             return FlowSequenceEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return FlowMappingStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":437
│ │ - *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:
│ │ - *             return FlowMappingStartToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return FlowMappingEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:
│ │ - */
│ │      case YAML_FLOW_MAPPING_END_TOKEN:
│ │  
│ │      /* "_yaml.pyx":438
│ │   *             return FlowMappingStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:
│ │   *             return FlowMappingEndToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:
│ │   *             return BlockEntryToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_FlowMappingEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 438, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_FlowMappingEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 438, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6251,33 +6179,25 @@
│ │   *         elif token.type == YAML_FLOW_MAPPING_START_TOKEN:
│ │   *             return FlowMappingStartToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return FlowMappingEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":439
│ │ - *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:
│ │ - *             return FlowMappingEndToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return BlockEntryToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_ENTRY_TOKEN:
│ │ - */
│ │      case YAML_BLOCK_ENTRY_TOKEN:
│ │  
│ │      /* "_yaml.pyx":440
│ │   *             return FlowMappingEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:
│ │   *             return BlockEntryToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_FLOW_ENTRY_TOKEN:
│ │   *             return FlowEntryToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_BlockEntryToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 440, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_BlockEntryToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 440, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6328,33 +6248,25 @@
│ │   *         elif token.type == YAML_FLOW_MAPPING_END_TOKEN:
│ │   *             return FlowMappingEndToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return BlockEntryToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_ENTRY_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":441
│ │ - *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:
│ │ - *             return BlockEntryToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_FLOW_ENTRY_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return FlowEntryToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_KEY_TOKEN:
│ │ - */
│ │      case YAML_FLOW_ENTRY_TOKEN:
│ │  
│ │      /* "_yaml.pyx":442
│ │   *             return BlockEntryToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_ENTRY_TOKEN:
│ │   *             return FlowEntryToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_KEY_TOKEN:
│ │   *             return KeyToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_FlowEntryToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 442, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_FlowEntryToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 442, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6405,33 +6317,25 @@
│ │   *         elif token.type == YAML_BLOCK_ENTRY_TOKEN:
│ │   *             return BlockEntryToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_FLOW_ENTRY_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return FlowEntryToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_KEY_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":443
│ │ - *         elif token.type == YAML_FLOW_ENTRY_TOKEN:
│ │ - *             return FlowEntryToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_KEY_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return KeyToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_VALUE_TOKEN:
│ │ - */
│ │      case YAML_KEY_TOKEN:
│ │  
│ │      /* "_yaml.pyx":444
│ │   *             return FlowEntryToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_KEY_TOKEN:
│ │   *             return KeyToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_VALUE_TOKEN:
│ │   *             return ValueToken(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_KeyToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 444, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_KeyToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 444, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6482,33 +6386,25 @@
│ │   *         elif token.type == YAML_FLOW_ENTRY_TOKEN:
│ │   *             return FlowEntryToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_KEY_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return KeyToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_VALUE_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":445
│ │ - *         elif token.type == YAML_KEY_TOKEN:
│ │ - *             return KeyToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_VALUE_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             return ValueToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_ALIAS_TOKEN:
│ │ - */
│ │      case YAML_VALUE_TOKEN:
│ │  
│ │      /* "_yaml.pyx":446
│ │   *             return KeyToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_VALUE_TOKEN:
│ │   *             return ValueToken(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_ALIAS_TOKEN:
│ │   *             value = PyUnicode_FromString(token.data.alias.value)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_ValueToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 446, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_ValueToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 446, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6559,22 +6455,14 @@
│ │   *         elif token.type == YAML_KEY_TOKEN:
│ │   *             return KeyToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_VALUE_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             return ValueToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_ALIAS_TOKEN:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":447
│ │ - *         elif token.type == YAML_VALUE_TOKEN:
│ │ - *             return ValueToken(start_mark, end_mark)
│ │ - *         elif token.type == YAML_ALIAS_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             value = PyUnicode_FromString(token.data.alias.value)
│ │ - *             return AliasToken(value, start_mark, end_mark)
│ │ - */
│ │      case YAML_ALIAS_TOKEN:
│ │  
│ │      /* "_yaml.pyx":448
│ │   *             return ValueToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_ALIAS_TOKEN:
│ │   *             value = PyUnicode_FromString(token.data.alias.value)             # <<<<<<<<<<<<<<
│ │   *             return AliasToken(value, start_mark, end_mark)
│ │ @@ -6589,15 +6477,15 @@
│ │   *         elif token.type == YAML_ALIAS_TOKEN:
│ │   *             value = PyUnicode_FromString(token.data.alias.value)
│ │   *             return AliasToken(value, start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_ANCHOR_TOKEN:
│ │   *             value = PyUnicode_FromString(token.data.anchor.value)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_AliasToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 449, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_AliasToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 449, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6651,22 +6539,14 @@
│ │   *         elif token.type == YAML_VALUE_TOKEN:
│ │   *             return ValueToken(start_mark, end_mark)
│ │   *         elif token.type == YAML_ALIAS_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             value = PyUnicode_FromString(token.data.alias.value)
│ │   *             return AliasToken(value, start_mark, end_mark)
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":450
│ │ - *             value = PyUnicode_FromString(token.data.alias.value)
│ │ - *             return AliasToken(value, start_mark, end_mark)
│ │ - *         elif token.type == YAML_ANCHOR_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             value = PyUnicode_FromString(token.data.anchor.value)
│ │ - *             return AnchorToken(value, start_mark, end_mark)
│ │ - */
│ │      case YAML_ANCHOR_TOKEN:
│ │  
│ │      /* "_yaml.pyx":451
│ │   *             return AliasToken(value, start_mark, end_mark)
│ │   *         elif token.type == YAML_ANCHOR_TOKEN:
│ │   *             value = PyUnicode_FromString(token.data.anchor.value)             # <<<<<<<<<<<<<<
│ │   *             return AnchorToken(value, start_mark, end_mark)
│ │ @@ -6681,15 +6561,15 @@
│ │   *         elif token.type == YAML_ANCHOR_TOKEN:
│ │   *             value = PyUnicode_FromString(token.data.anchor.value)
│ │   *             return AnchorToken(value, start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_TAG_TOKEN:
│ │   *             handle = PyUnicode_FromString(token.data.tag.handle)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_AnchorToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 452, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_AnchorToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 452, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -6743,22 +6623,14 @@
│ │   *             value = PyUnicode_FromString(token.data.alias.value)
│ │   *             return AliasToken(value, start_mark, end_mark)
│ │   *         elif token.type == YAML_ANCHOR_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             value = PyUnicode_FromString(token.data.anchor.value)
│ │   *             return AnchorToken(value, start_mark, end_mark)
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":453
│ │ - *             value = PyUnicode_FromString(token.data.anchor.value)
│ │ - *             return AnchorToken(value, start_mark, end_mark)
│ │ - *         elif token.type == YAML_TAG_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             handle = PyUnicode_FromString(token.data.tag.handle)
│ │ - *             suffix = PyUnicode_FromString(token.data.tag.suffix)
│ │ - */
│ │      case YAML_TAG_TOKEN:
│ │  
│ │      /* "_yaml.pyx":454
│ │   *             return AnchorToken(value, start_mark, end_mark)
│ │   *         elif token.type == YAML_TAG_TOKEN:
│ │   *             handle = PyUnicode_FromString(token.data.tag.handle)             # <<<<<<<<<<<<<<
│ │   *             suffix = PyUnicode_FromString(token.data.tag.suffix)
│ │ @@ -6815,15 +6687,15 @@
│ │   *             if not handle:
│ │   *                 handle = None
│ │   *             return TagToken((handle, suffix), start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif token.type == YAML_SCALAR_TOKEN:
│ │   *             value = PyUnicode_DecodeUTF8(token.data.scalar.value,
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_TagToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 458, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_TagToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 458, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = PyTuple_New(2); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 458, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __Pyx_INCREF(__pyx_v_handle);
│ │      __Pyx_GIVEREF(__pyx_v_handle);
│ │      PyTuple_SET_ITEM(__pyx_t_4, 0, __pyx_v_handle);
│ │      __Pyx_INCREF(__pyx_v_suffix);
│ │ @@ -6887,22 +6759,14 @@
│ │   *             value = PyUnicode_FromString(token.data.anchor.value)
│ │   *             return AnchorToken(value, start_mark, end_mark)
│ │   *         elif token.type == YAML_TAG_TOKEN:             # <<<<<<<<<<<<<<
│ │   *             handle = PyUnicode_FromString(token.data.tag.handle)
│ │   *             suffix = PyUnicode_FromString(token.data.tag.suffix)
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":459
│ │ - *                 handle = None
│ │ - *             return TagToken((handle, suffix), start_mark, end_mark)
│ │ - *         elif token.type == YAML_SCALAR_TOKEN:             # <<<<<<<<<<<<<<
│ │ - *             value = PyUnicode_DecodeUTF8(token.data.scalar.value,
│ │ - *                     token.data.scalar.length, 'strict')
│ │ - */
│ │      case YAML_SCALAR_TOKEN:
│ │  
│ │      /* "_yaml.pyx":460
│ │   *             return TagToken((handle, suffix), start_mark, end_mark)
│ │   *         elif token.type == YAML_SCALAR_TOKEN:
│ │   *             value = PyUnicode_DecodeUTF8(token.data.scalar.value,             # <<<<<<<<<<<<<<
│ │   *                     token.data.scalar.length, 'strict')
│ │ @@ -6965,22 +6829,14 @@
│ │   *             plain = False
│ │   *             style = None
│ │   *             if token.data.scalar.style == YAML_PLAIN_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 plain = True
│ │   *                 style = u''
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":467
│ │ - *                 plain = True
│ │ - *                 style = u''
│ │ - *             elif token.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'\''
│ │ - *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ - */
│ │        case YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":468
│ │   *                 style = u''
│ │   *             elif token.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'\''             # <<<<<<<<<<<<<<
│ │   *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ @@ -6993,22 +6849,14 @@
│ │   *                 plain = True
│ │   *                 style = u''
│ │   *             elif token.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 style = u'\''
│ │   *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":469
│ │ - *             elif token.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │ - *                 style = u'\''
│ │ - *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'"'
│ │ - *             elif token.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ - */
│ │        case YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":470
│ │   *                 style = u'\''
│ │   *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'"'             # <<<<<<<<<<<<<<
│ │   *             elif token.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ @@ -7021,22 +6869,14 @@
│ │   *             elif token.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'\''
│ │   *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 style = u'"'
│ │   *             elif token.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":471
│ │ - *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ - *                 style = u'"'
│ │ - *             elif token.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'|'
│ │ - *             elif token.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │ - */
│ │        case YAML_LITERAL_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":472
│ │   *                 style = u'"'
│ │   *             elif token.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │   *                 style = u'|'             # <<<<<<<<<<<<<<
│ │   *             elif token.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │ @@ -7049,22 +6889,14 @@
│ │   *             elif token.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'"'
│ │   *             elif token.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 style = u'|'
│ │   *             elif token.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":473
│ │ - *             elif token.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ - *                 style = u'|'
│ │ - *             elif token.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'>'
│ │ - *             return ScalarToken(value, plain,
│ │ - */
│ │        case YAML_FOLDED_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":474
│ │   *                 style = u'|'
│ │   *             elif token.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   *                 style = u'>'             # <<<<<<<<<<<<<<
│ │   *             return ScalarToken(value, plain,
│ │ @@ -7088,15 +6920,15 @@
│ │   *             elif token.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   *                 style = u'>'
│ │   *             return ScalarToken(value, plain,             # <<<<<<<<<<<<<<
│ │   *                     start_mark, end_mark, style)
│ │   *         else:
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 475, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_ScalarToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 475, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_7 = __Pyx_PyBool_FromLong(__pyx_v_plain); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 475, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_7);
│ │  
│ │      /* "_yaml.pyx":476
│ │   *                 style = u'>'
│ │   *             return ScalarToken(value, plain,
│ │ @@ -8210,22 +8042,14 @@
│ │   *                 event.end_mark.column,
│ │   *                 None, None)
│ │   *         if event.type == YAML_NO_EVENT:             # <<<<<<<<<<<<<<
│ │   *             return None
│ │   *         elif event.type == YAML_STREAM_START_EVENT:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":549
│ │ - *         if event.type == YAML_NO_EVENT:
│ │ - *             return None
│ │ - *         elif event.type == YAML_STREAM_START_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             encoding = None
│ │ - *             if event.data.stream_start.encoding == YAML_UTF8_ENCODING:
│ │ - */
│ │      case YAML_STREAM_START_EVENT:
│ │  
│ │      /* "_yaml.pyx":550
│ │   *             return None
│ │   *         elif event.type == YAML_STREAM_START_EVENT:
│ │   *             encoding = None             # <<<<<<<<<<<<<<
│ │   *             if event.data.stream_start.encoding == YAML_UTF8_ENCODING:
│ │ @@ -8277,22 +8101,14 @@
│ │   *         elif event.type == YAML_STREAM_START_EVENT:
│ │   *             encoding = None
│ │   *             if event.data.stream_start.encoding == YAML_UTF8_ENCODING:             # <<<<<<<<<<<<<<
│ │   *                 if self.unicode_source == 0:
│ │   *                     encoding = u"utf-8"
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":554
│ │ - *                 if self.unicode_source == 0:
│ │ - *                     encoding = u"utf-8"
│ │ - *             elif event.data.stream_start.encoding == YAML_UTF16LE_ENCODING:             # <<<<<<<<<<<<<<
│ │ - *                 encoding = u"utf-16-le"
│ │ - *             elif event.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │ - */
│ │        case YAML_UTF16LE_ENCODING:
│ │  
│ │        /* "_yaml.pyx":555
│ │   *                     encoding = u"utf-8"
│ │   *             elif event.data.stream_start.encoding == YAML_UTF16LE_ENCODING:
│ │   *                 encoding = u"utf-16-le"             # <<<<<<<<<<<<<<
│ │   *             elif event.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │ @@ -8305,22 +8121,14 @@
│ │   *                 if self.unicode_source == 0:
│ │   *                     encoding = u"utf-8"
│ │   *             elif event.data.stream_start.encoding == YAML_UTF16LE_ENCODING:             # <<<<<<<<<<<<<<
│ │   *                 encoding = u"utf-16-le"
│ │   *             elif event.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":556
│ │ - *             elif event.data.stream_start.encoding == YAML_UTF16LE_ENCODING:
│ │ - *                 encoding = u"utf-16-le"
│ │ - *             elif event.data.stream_start.encoding == YAML_UTF16BE_ENCODING:             # <<<<<<<<<<<<<<
│ │ - *                 encoding = u"utf-16-be"
│ │ - *             return StreamStartEvent(start_mark, end_mark, encoding)
│ │ - */
│ │        case YAML_UTF16BE_ENCODING:
│ │  
│ │        /* "_yaml.pyx":557
│ │   *                 encoding = u"utf-16-le"
│ │   *             elif event.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │   *                 encoding = u"utf-16-be"             # <<<<<<<<<<<<<<
│ │   *             return StreamStartEvent(start_mark, end_mark, encoding)
│ │ @@ -8344,15 +8152,15 @@
│ │   *             elif event.data.stream_start.encoding == YAML_UTF16BE_ENCODING:
│ │   *                 encoding = u"utf-16-be"
│ │   *             return StreamStartEvent(start_mark, end_mark, encoding)             # <<<<<<<<<<<<<<
│ │   *         elif event.type == YAML_STREAM_END_EVENT:
│ │   *             return StreamEndEvent(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_StreamStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 558, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_StreamStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 558, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_4 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -8406,33 +8214,25 @@
│ │   *         if event.type == YAML_NO_EVENT:
│ │   *             return None
│ │   *         elif event.type == YAML_STREAM_START_EVENT:             # <<<<<<<<<<<<<<
│ │   *             encoding = None
│ │   *             if event.data.stream_start.encoding == YAML_UTF8_ENCODING:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":559
│ │ - *                 encoding = u"utf-16-be"
│ │ - *             return StreamStartEvent(start_mark, end_mark, encoding)
│ │ - *         elif event.type == YAML_STREAM_END_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             return StreamEndEvent(start_mark, end_mark)
│ │ - *         elif event.type == YAML_DOCUMENT_START_EVENT:
│ │ - */
│ │      case YAML_STREAM_END_EVENT:
│ │  
│ │      /* "_yaml.pyx":560
│ │   *             return StreamStartEvent(start_mark, end_mark, encoding)
│ │   *         elif event.type == YAML_STREAM_END_EVENT:
│ │   *             return StreamEndEvent(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif event.type == YAML_DOCUMENT_START_EVENT:
│ │   *             explicit = False
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_StreamEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 560, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_StreamEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 560, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -8483,22 +8283,14 @@
│ │   *                 encoding = u"utf-16-be"
│ │   *             return StreamStartEvent(start_mark, end_mark, encoding)
│ │   *         elif event.type == YAML_STREAM_END_EVENT:             # <<<<<<<<<<<<<<
│ │   *             return StreamEndEvent(start_mark, end_mark)
│ │   *         elif event.type == YAML_DOCUMENT_START_EVENT:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":561
│ │ - *         elif event.type == YAML_STREAM_END_EVENT:
│ │ - *             return StreamEndEvent(start_mark, end_mark)
│ │ - *         elif event.type == YAML_DOCUMENT_START_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             explicit = False
│ │ - *             if event.data.document_start.implicit == 0:
│ │ - */
│ │      case YAML_DOCUMENT_START_EVENT:
│ │  
│ │      /* "_yaml.pyx":562
│ │   *             return StreamEndEvent(start_mark, end_mark)
│ │   *         elif event.type == YAML_DOCUMENT_START_EVENT:
│ │   *             explicit = False             # <<<<<<<<<<<<<<
│ │   *             if event.data.document_start.implicit == 0:
│ │ @@ -8710,15 +8502,15 @@
│ │   *                     tags[handle] = prefix
│ │   *                     tag_directive = tag_directive+1
│ │   *             return DocumentStartEvent(start_mark, end_mark,             # <<<<<<<<<<<<<<
│ │   *                     explicit, version, tags)
│ │   *         elif event.type == YAML_DOCUMENT_END_EVENT:
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_DocumentStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 578, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_DocumentStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 578, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │  
│ │      /* "_yaml.pyx":579
│ │   *                     tag_directive = tag_directive+1
│ │   *             return DocumentStartEvent(start_mark, end_mark,
│ │   *                     explicit, version, tags)             # <<<<<<<<<<<<<<
│ │   *         elif event.type == YAML_DOCUMENT_END_EVENT:
│ │ @@ -8790,22 +8582,14 @@
│ │   *         elif event.type == YAML_STREAM_END_EVENT:
│ │   *             return StreamEndEvent(start_mark, end_mark)
│ │   *         elif event.type == YAML_DOCUMENT_START_EVENT:             # <<<<<<<<<<<<<<
│ │   *             explicit = False
│ │   *             if event.data.document_start.implicit == 0:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":580
│ │ - *             return DocumentStartEvent(start_mark, end_mark,
│ │ - *                     explicit, version, tags)
│ │ - *         elif event.type == YAML_DOCUMENT_END_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             explicit = False
│ │ - *             if event.data.document_end.implicit == 0:
│ │ - */
│ │      case YAML_DOCUMENT_END_EVENT:
│ │  
│ │      /* "_yaml.pyx":581
│ │   *                     explicit, version, tags)
│ │   *         elif event.type == YAML_DOCUMENT_END_EVENT:
│ │   *             explicit = False             # <<<<<<<<<<<<<<
│ │   *             if event.data.document_end.implicit == 0:
│ │ @@ -8845,15 +8629,15 @@
│ │   *             if event.data.document_end.implicit == 0:
│ │   *                 explicit = True
│ │   *             return DocumentEndEvent(start_mark, end_mark, explicit)             # <<<<<<<<<<<<<<
│ │   *         elif event.type == YAML_ALIAS_EVENT:
│ │   *             anchor = PyUnicode_FromString(event.data.alias.anchor)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_DocumentEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 584, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_DocumentEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 584, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_8 = __Pyx_PyBool_FromLong(__pyx_v_explicit); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 584, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_8);
│ │      __pyx_t_2 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_2 = PyMethod_GET_SELF(__pyx_t_1);
│ │ @@ -8911,22 +8695,14 @@
│ │   *             return DocumentStartEvent(start_mark, end_mark,
│ │   *                     explicit, version, tags)
│ │   *         elif event.type == YAML_DOCUMENT_END_EVENT:             # <<<<<<<<<<<<<<
│ │   *             explicit = False
│ │   *             if event.data.document_end.implicit == 0:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":585
│ │ - *                 explicit = True
│ │ - *             return DocumentEndEvent(start_mark, end_mark, explicit)
│ │ - *         elif event.type == YAML_ALIAS_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             anchor = PyUnicode_FromString(event.data.alias.anchor)
│ │ - *             return AliasEvent(anchor, start_mark, end_mark)
│ │ - */
│ │      case YAML_ALIAS_EVENT:
│ │  
│ │      /* "_yaml.pyx":586
│ │   *             return DocumentEndEvent(start_mark, end_mark, explicit)
│ │   *         elif event.type == YAML_ALIAS_EVENT:
│ │   *             anchor = PyUnicode_FromString(event.data.alias.anchor)             # <<<<<<<<<<<<<<
│ │   *             return AliasEvent(anchor, start_mark, end_mark)
│ │ @@ -8941,15 +8717,15 @@
│ │   *         elif event.type == YAML_ALIAS_EVENT:
│ │   *             anchor = PyUnicode_FromString(event.data.alias.anchor)
│ │   *             return AliasEvent(anchor, start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif event.type == YAML_SCALAR_EVENT:
│ │   *             anchor = None
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_AliasEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 587, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_AliasEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 587, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -9003,22 +8779,14 @@
│ │   *                 explicit = True
│ │   *             return DocumentEndEvent(start_mark, end_mark, explicit)
│ │   *         elif event.type == YAML_ALIAS_EVENT:             # <<<<<<<<<<<<<<
│ │   *             anchor = PyUnicode_FromString(event.data.alias.anchor)
│ │   *             return AliasEvent(anchor, start_mark, end_mark)
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":588
│ │ - *             anchor = PyUnicode_FromString(event.data.alias.anchor)
│ │ - *             return AliasEvent(anchor, start_mark, end_mark)
│ │ - *         elif event.type == YAML_SCALAR_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             anchor = None
│ │ - *             if event.data.scalar.anchor != NULL:
│ │ - */
│ │      case YAML_SCALAR_EVENT:
│ │  
│ │      /* "_yaml.pyx":589
│ │   *             return AliasEvent(anchor, start_mark, end_mark)
│ │   *         elif event.type == YAML_SCALAR_EVENT:
│ │   *             anchor = None             # <<<<<<<<<<<<<<
│ │   *             if event.data.scalar.anchor != NULL:
│ │ @@ -9219,22 +8987,14 @@
│ │   *                 quoted_implicit = True
│ │   *             style = None
│ │   *             if event.data.scalar.style == YAML_PLAIN_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 style = u''
│ │   *             elif event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":606
│ │ - *             if event.data.scalar.style == YAML_PLAIN_SCALAR_STYLE:
│ │ - *                 style = u''
│ │ - *             elif event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'\''
│ │ - *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ - */
│ │        case YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":607
│ │   *                 style = u''
│ │   *             elif event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'\''             # <<<<<<<<<<<<<<
│ │   *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ @@ -9247,22 +9007,14 @@
│ │   *             if event.data.scalar.style == YAML_PLAIN_SCALAR_STYLE:
│ │   *                 style = u''
│ │   *             elif event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 style = u'\''
│ │   *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":608
│ │ - *             elif event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │ - *                 style = u'\''
│ │ - *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'"'
│ │ - *             elif event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ - */
│ │        case YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":609
│ │   *                 style = u'\''
│ │   *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'"'             # <<<<<<<<<<<<<<
│ │   *             elif event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ @@ -9275,22 +9027,14 @@
│ │   *             elif event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'\''
│ │   *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 style = u'"'
│ │   *             elif event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":610
│ │ - *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ - *                 style = u'"'
│ │ - *             elif event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'|'
│ │ - *             elif event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │ - */
│ │        case YAML_LITERAL_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":611
│ │   *                 style = u'"'
│ │   *             elif event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │   *                 style = u'|'             # <<<<<<<<<<<<<<
│ │   *             elif event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │ @@ -9303,22 +9047,14 @@
│ │   *             elif event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   *                 style = u'"'
│ │   *             elif event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 style = u'|'
│ │   *             elif event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":612
│ │ - *             elif event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ - *                 style = u'|'
│ │ - *             elif event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 style = u'>'
│ │ - *             return ScalarEvent(anchor, tag,
│ │ - */
│ │        case YAML_FOLDED_SCALAR_STYLE:
│ │  
│ │        /* "_yaml.pyx":613
│ │   *                 style = u'|'
│ │   *             elif event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   *                 style = u'>'             # <<<<<<<<<<<<<<
│ │   *             return ScalarEvent(anchor, tag,
│ │ @@ -9342,15 +9078,15 @@
│ │   *             elif event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   *                 style = u'>'
│ │   *             return ScalarEvent(anchor, tag,             # <<<<<<<<<<<<<<
│ │   *                     (plain_implicit, quoted_implicit),
│ │   *                     value, start_mark, end_mark, style)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 614, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_ScalarEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 614, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │  
│ │      /* "_yaml.pyx":615
│ │   *                 style = u'>'
│ │   *             return ScalarEvent(anchor, tag,
│ │   *                     (plain_implicit, quoted_implicit),             # <<<<<<<<<<<<<<
│ │   *                     value, start_mark, end_mark, style)
│ │ @@ -9446,22 +9182,14 @@
│ │   *             anchor = PyUnicode_FromString(event.data.alias.anchor)
│ │   *             return AliasEvent(anchor, start_mark, end_mark)
│ │   *         elif event.type == YAML_SCALAR_EVENT:             # <<<<<<<<<<<<<<
│ │   *             anchor = None
│ │   *             if event.data.scalar.anchor != NULL:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":617
│ │ - *                     (plain_implicit, quoted_implicit),
│ │ - *                     value, start_mark, end_mark, style)
│ │ - *         elif event.type == YAML_SEQUENCE_START_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             anchor = None
│ │ - *             if event.data.sequence_start.anchor != NULL:
│ │ - */
│ │      case YAML_SEQUENCE_START_EVENT:
│ │  
│ │      /* "_yaml.pyx":618
│ │   *                     value, start_mark, end_mark, style)
│ │   *         elif event.type == YAML_SEQUENCE_START_EVENT:
│ │   *             anchor = None             # <<<<<<<<<<<<<<
│ │   *             if event.data.sequence_start.anchor != NULL:
│ │ @@ -9613,22 +9341,14 @@
│ │   *                 implicit = True
│ │   *             flow_style = None
│ │   *             if event.data.sequence_start.style == YAML_FLOW_SEQUENCE_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 flow_style = True
│ │   *             elif event.data.sequence_start.style == YAML_BLOCK_SEQUENCE_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":630
│ │ - *             if event.data.sequence_start.style == YAML_FLOW_SEQUENCE_STYLE:
│ │ - *                 flow_style = True
│ │ - *             elif event.data.sequence_start.style == YAML_BLOCK_SEQUENCE_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 flow_style = False
│ │ - *             return SequenceStartEvent(anchor, tag, implicit,
│ │ - */
│ │        case YAML_BLOCK_SEQUENCE_STYLE:
│ │  
│ │        /* "_yaml.pyx":631
│ │   *                 flow_style = True
│ │   *             elif event.data.sequence_start.style == YAML_BLOCK_SEQUENCE_STYLE:
│ │   *                 flow_style = False             # <<<<<<<<<<<<<<
│ │   *             return SequenceStartEvent(anchor, tag, implicit,
│ │ @@ -9652,15 +9372,15 @@
│ │   *             elif event.data.sequence_start.style == YAML_BLOCK_SEQUENCE_STYLE:
│ │   *                 flow_style = False
│ │   *             return SequenceStartEvent(anchor, tag, implicit,             # <<<<<<<<<<<<<<
│ │   *                     start_mark, end_mark, flow_style)
│ │   *         elif event.type == YAML_MAPPING_START_EVENT:
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 632, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_SequenceStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 632, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_8 = __Pyx_PyBool_FromLong(__pyx_v_implicit); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 632, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_8);
│ │  
│ │      /* "_yaml.pyx":633
│ │   *                 flow_style = False
│ │   *             return SequenceStartEvent(anchor, tag, implicit,
│ │ @@ -9735,22 +9455,14 @@
│ │   *                     (plain_implicit, quoted_implicit),
│ │   *                     value, start_mark, end_mark, style)
│ │   *         elif event.type == YAML_SEQUENCE_START_EVENT:             # <<<<<<<<<<<<<<
│ │   *             anchor = None
│ │   *             if event.data.sequence_start.anchor != NULL:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":634
│ │ - *             return SequenceStartEvent(anchor, tag, implicit,
│ │ - *                     start_mark, end_mark, flow_style)
│ │ - *         elif event.type == YAML_MAPPING_START_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             anchor = None
│ │ - *             if event.data.mapping_start.anchor != NULL:
│ │ - */
│ │      case YAML_MAPPING_START_EVENT:
│ │  
│ │      /* "_yaml.pyx":635
│ │   *                     start_mark, end_mark, flow_style)
│ │   *         elif event.type == YAML_MAPPING_START_EVENT:
│ │   *             anchor = None             # <<<<<<<<<<<<<<
│ │   *             if event.data.mapping_start.anchor != NULL:
│ │ @@ -9902,22 +9614,14 @@
│ │   *                 implicit = True
│ │   *             flow_style = None
│ │   *             if event.data.mapping_start.style == YAML_FLOW_MAPPING_STYLE:             # <<<<<<<<<<<<<<
│ │   *                 flow_style = True
│ │   *             elif event.data.mapping_start.style == YAML_BLOCK_MAPPING_STYLE:
│ │   */
│ │        break;
│ │ -
│ │ -      /* "_yaml.pyx":647
│ │ - *             if event.data.mapping_start.style == YAML_FLOW_MAPPING_STYLE:
│ │ - *                 flow_style = True
│ │ - *             elif event.data.mapping_start.style == YAML_BLOCK_MAPPING_STYLE:             # <<<<<<<<<<<<<<
│ │ - *                 flow_style = False
│ │ - *             return MappingStartEvent(anchor, tag, implicit,
│ │ - */
│ │        case YAML_BLOCK_MAPPING_STYLE:
│ │  
│ │        /* "_yaml.pyx":648
│ │   *                 flow_style = True
│ │   *             elif event.data.mapping_start.style == YAML_BLOCK_MAPPING_STYLE:
│ │   *                 flow_style = False             # <<<<<<<<<<<<<<
│ │   *             return MappingStartEvent(anchor, tag, implicit,
│ │ @@ -9941,15 +9645,15 @@
│ │   *             elif event.data.mapping_start.style == YAML_BLOCK_MAPPING_STYLE:
│ │   *                 flow_style = False
│ │   *             return MappingStartEvent(anchor, tag, implicit,             # <<<<<<<<<<<<<<
│ │   *                     start_mark, end_mark, flow_style)
│ │   *         elif event.type == YAML_SEQUENCE_END_EVENT:
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 649, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_MappingStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 649, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = __Pyx_PyBool_FromLong(__pyx_v_implicit); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 649, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │  
│ │      /* "_yaml.pyx":650
│ │   *                 flow_style = False
│ │   *             return MappingStartEvent(anchor, tag, implicit,
│ │ @@ -10024,33 +9728,25 @@
│ │   *             return SequenceStartEvent(anchor, tag, implicit,
│ │   *                     start_mark, end_mark, flow_style)
│ │   *         elif event.type == YAML_MAPPING_START_EVENT:             # <<<<<<<<<<<<<<
│ │   *             anchor = None
│ │   *             if event.data.mapping_start.anchor != NULL:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":651
│ │ - *             return MappingStartEvent(anchor, tag, implicit,
│ │ - *                     start_mark, end_mark, flow_style)
│ │ - *         elif event.type == YAML_SEQUENCE_END_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             return SequenceEndEvent(start_mark, end_mark)
│ │ - *         elif event.type == YAML_MAPPING_END_EVENT:
│ │ - */
│ │      case YAML_SEQUENCE_END_EVENT:
│ │  
│ │      /* "_yaml.pyx":652
│ │   *                     start_mark, end_mark, flow_style)
│ │   *         elif event.type == YAML_SEQUENCE_END_EVENT:
│ │   *             return SequenceEndEvent(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         elif event.type == YAML_MAPPING_END_EVENT:
│ │   *             return MappingEndEvent(start_mark, end_mark)
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 652, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_SequenceEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 652, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_2 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_2 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_2)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -10101,33 +9797,25 @@
│ │   *             return MappingStartEvent(anchor, tag, implicit,
│ │   *                     start_mark, end_mark, flow_style)
│ │   *         elif event.type == YAML_SEQUENCE_END_EVENT:             # <<<<<<<<<<<<<<
│ │   *             return SequenceEndEvent(start_mark, end_mark)
│ │   *         elif event.type == YAML_MAPPING_END_EVENT:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":653
│ │ - *         elif event.type == YAML_SEQUENCE_END_EVENT:
│ │ - *             return SequenceEndEvent(start_mark, end_mark)
│ │ - *         elif event.type == YAML_MAPPING_END_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             return MappingEndEvent(start_mark, end_mark)
│ │ - *         else:
│ │ - */
│ │      case YAML_MAPPING_END_EVENT:
│ │  
│ │      /* "_yaml.pyx":654
│ │   *             return SequenceEndEvent(start_mark, end_mark)
│ │   *         elif event.type == YAML_MAPPING_END_EVENT:
│ │   *             return MappingEndEvent(start_mark, end_mark)             # <<<<<<<<<<<<<<
│ │   *         else:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 654, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_MappingEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 654, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_3 = NULL;
│ │      __pyx_t_6 = 0;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │        __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │        if (likely(__pyx_t_3)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -11156,15 +10844,15 @@
│ │        /* "_yaml.pyx":716
│ │   *                     None, None)
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise ComposerError("expected a single document in the stream",             # <<<<<<<<<<<<<<
│ │   *                         document.start_mark, "but found another document", mark)
│ │   *             else:
│ │   */
│ │ -      __pyx_t_6 = __Pyx_GetModuleGlobalName(__pyx_n_s_ComposerError); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 716, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_6, __pyx_n_s_ComposerError); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 716, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_6);
│ │  
│ │        /* "_yaml.pyx":717
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise ComposerError("expected a single document in the stream",
│ │   *                         document.start_mark, "but found another document", mark)             # <<<<<<<<<<<<<<
│ │   *             else:
│ │ @@ -11242,15 +10930,15 @@
│ │   *                         document.start_mark, "but found another document", mark)
│ │   *             else:
│ │   *                 raise ComposerError(u"expected a single document in the stream",             # <<<<<<<<<<<<<<
│ │   *                         document.start_mark, u"but found another document", mark)
│ │   *         return document
│ │   */
│ │      /*else*/ {
│ │ -      __pyx_t_6 = __Pyx_GetModuleGlobalName(__pyx_n_s_ComposerError); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 719, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_6, __pyx_n_s_ComposerError); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 719, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_6);
│ │  
│ │        /* "_yaml.pyx":720
│ │   *             else:
│ │   *                 raise ComposerError(u"expected a single document in the stream",
│ │   *                         document.start_mark, u"but found another document", mark)             # <<<<<<<<<<<<<<
│ │   *         return document
│ │ @@ -11606,15 +11294,15 @@
│ │          /* "_yaml.pyx":742
│ │   *                         None, None)
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │   *                     raise ComposerError(None, None, "found undefined alias", mark)             # <<<<<<<<<<<<<<
│ │   *                 else:
│ │   *                     raise ComposerError(None, None, u"found undefined alias", mark)
│ │   */
│ │ -        __pyx_t_7 = __Pyx_GetModuleGlobalName(__pyx_n_s_ComposerError); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 742, __pyx_L1_error)
│ │ +        __Pyx_GetModuleGlobalName(__pyx_t_7, __pyx_n_s_ComposerError); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 742, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_7);
│ │          __pyx_t_5 = NULL;
│ │          __pyx_t_1 = 0;
│ │          if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_7))) {
│ │            __pyx_t_5 = PyMethod_GET_SELF(__pyx_t_7);
│ │            if (likely(__pyx_t_5)) {
│ │              PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_7);
│ │ @@ -11680,15 +11368,15 @@
│ │   *                     raise ComposerError(None, None, "found undefined alias", mark)
│ │   *                 else:
│ │   *                     raise ComposerError(None, None, u"found undefined alias", mark)             # <<<<<<<<<<<<<<
│ │   *             yaml_event_delete(&self.parsed_event)
│ │   *             return self.anchors[anchor]
│ │   */
│ │        /*else*/ {
│ │ -        __pyx_t_7 = __Pyx_GetModuleGlobalName(__pyx_n_s_ComposerError); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 744, __pyx_L1_error)
│ │ +        __Pyx_GetModuleGlobalName(__pyx_t_7, __pyx_n_s_ComposerError); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 744, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_7);
│ │          __pyx_t_3 = NULL;
│ │          __pyx_t_1 = 0;
│ │          if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_7))) {
│ │            __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_7);
│ │            if (likely(__pyx_t_3)) {
│ │              PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_7);
│ │ @@ -12046,36 +11734,36 @@
│ │        __pyx_v_mark = ((struct __pyx_obj_5_yaml_Mark *)__pyx_t_5);
│ │        __pyx_t_5 = 0;
│ │  
│ │        /* "_yaml.pyx":764
│ │   *                         self.parsed_event.start_mark.column,
│ │   *                         None, None)
│ │   *                 if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │ - *                     raise ComposerError("found duplicate anchor; first occurence",
│ │ - *                             self.anchors[anchor].start_mark, "second occurence", mark)
│ │ + *                     raise ComposerError("found duplicate anchor; first occurrence",
│ │ + *                             self.anchors[anchor].start_mark, "second occurrence", mark)
│ │   */
│ │        __pyx_t_4 = ((PY_MAJOR_VERSION < 3) != 0);
│ │        if (unlikely(__pyx_t_4)) {
│ │  
│ │          /* "_yaml.pyx":765
│ │   *                         None, None)
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │ - *                     raise ComposerError("found duplicate anchor; first occurence",             # <<<<<<<<<<<<<<
│ │ - *                             self.anchors[anchor].start_mark, "second occurence", mark)
│ │ + *                     raise ComposerError("found duplicate anchor; first occurrence",             # <<<<<<<<<<<<<<
│ │ + *                             self.anchors[anchor].start_mark, "second occurrence", mark)
│ │   *                 else:
│ │   */
│ │ -        __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_ComposerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 765, __pyx_L1_error)
│ │ +        __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_ComposerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 765, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_3);
│ │  
│ │          /* "_yaml.pyx":766
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │ - *                     raise ComposerError("found duplicate anchor; first occurence",
│ │ - *                             self.anchors[anchor].start_mark, "second occurence", mark)             # <<<<<<<<<<<<<<
│ │ + *                     raise ComposerError("found duplicate anchor; first occurrence",
│ │ + *                             self.anchors[anchor].start_mark, "second occurrence", mark)             # <<<<<<<<<<<<<<
│ │   *                 else:
│ │ - *                     raise ComposerError(u"found duplicate anchor; first occurence",
│ │ + *                     raise ComposerError(u"found duplicate anchor; first occurrence",
│ │   */
│ │          __pyx_t_7 = __Pyx_PyObject_GetItem(__pyx_v_self->anchors, __pyx_v_anchor); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 766, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_7);
│ │          __pyx_t_6 = __Pyx_PyObject_GetAttrStr(__pyx_t_7, __pyx_n_s_start_mark); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 766, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_6);
│ │          __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │          __pyx_t_7 = NULL;
│ │ @@ -12088,24 +11776,24 @@
│ │              __Pyx_INCREF(function);
│ │              __Pyx_DECREF_SET(__pyx_t_3, function);
│ │              __pyx_t_1 = 1;
│ │            }
│ │          }
│ │          #if CYTHON_FAST_PYCALL
│ │          if (PyFunction_Check(__pyx_t_3)) {
│ │ -          PyObject *__pyx_temp[5] = {__pyx_t_7, __pyx_kp_s_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_s_second_occurence, ((PyObject *)__pyx_v_mark)};
│ │ +          PyObject *__pyx_temp[5] = {__pyx_t_7, __pyx_kp_s_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_s_second_occurrence, ((PyObject *)__pyx_v_mark)};
│ │            __pyx_t_5 = __Pyx_PyFunction_FastCall(__pyx_t_3, __pyx_temp+1-__pyx_t_1, 4+__pyx_t_1); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 765, __pyx_L1_error)
│ │            __Pyx_XDECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │            __Pyx_GOTREF(__pyx_t_5);
│ │            __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │          } else
│ │          #endif
│ │          #if CYTHON_FAST_PYCCALL
│ │          if (__Pyx_PyFastCFunction_Check(__pyx_t_3)) {
│ │ -          PyObject *__pyx_temp[5] = {__pyx_t_7, __pyx_kp_s_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_s_second_occurence, ((PyObject *)__pyx_v_mark)};
│ │ +          PyObject *__pyx_temp[5] = {__pyx_t_7, __pyx_kp_s_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_s_second_occurrence, ((PyObject *)__pyx_v_mark)};
│ │            __pyx_t_5 = __Pyx_PyCFunction_FastCall(__pyx_t_3, __pyx_temp+1-__pyx_t_1, 4+__pyx_t_1); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 765, __pyx_L1_error)
│ │            __Pyx_XDECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │            __Pyx_GOTREF(__pyx_t_5);
│ │            __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │          } else
│ │          #endif
│ │          {
│ │ @@ -12115,17 +11803,17 @@
│ │              __Pyx_GIVEREF(__pyx_t_7); PyTuple_SET_ITEM(__pyx_t_8, 0, __pyx_t_7); __pyx_t_7 = NULL;
│ │            }
│ │            __Pyx_INCREF(__pyx_kp_s_found_duplicate_anchor_first_occ);
│ │            __Pyx_GIVEREF(__pyx_kp_s_found_duplicate_anchor_first_occ);
│ │            PyTuple_SET_ITEM(__pyx_t_8, 0+__pyx_t_1, __pyx_kp_s_found_duplicate_anchor_first_occ);
│ │            __Pyx_GIVEREF(__pyx_t_6);
│ │            PyTuple_SET_ITEM(__pyx_t_8, 1+__pyx_t_1, __pyx_t_6);
│ │ -          __Pyx_INCREF(__pyx_kp_s_second_occurence);
│ │ -          __Pyx_GIVEREF(__pyx_kp_s_second_occurence);
│ │ -          PyTuple_SET_ITEM(__pyx_t_8, 2+__pyx_t_1, __pyx_kp_s_second_occurence);
│ │ +          __Pyx_INCREF(__pyx_kp_s_second_occurrence);
│ │ +          __Pyx_GIVEREF(__pyx_kp_s_second_occurrence);
│ │ +          PyTuple_SET_ITEM(__pyx_t_8, 2+__pyx_t_1, __pyx_kp_s_second_occurrence);
│ │            __Pyx_INCREF(((PyObject *)__pyx_v_mark));
│ │            __Pyx_GIVEREF(((PyObject *)__pyx_v_mark));
│ │            PyTuple_SET_ITEM(__pyx_t_8, 3+__pyx_t_1, ((PyObject *)__pyx_v_mark));
│ │            __pyx_t_6 = 0;
│ │            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_t_3, __pyx_t_8, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 765, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_5);
│ │            __Pyx_DECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │ @@ -12135,34 +11823,34 @@
│ │          __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │          __PYX_ERR(0, 765, __pyx_L1_error)
│ │  
│ │          /* "_yaml.pyx":764
│ │   *                         self.parsed_event.start_mark.column,
│ │   *                         None, None)
│ │   *                 if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │ - *                     raise ComposerError("found duplicate anchor; first occurence",
│ │ - *                             self.anchors[anchor].start_mark, "second occurence", mark)
│ │ + *                     raise ComposerError("found duplicate anchor; first occurrence",
│ │ + *                             self.anchors[anchor].start_mark, "second occurrence", mark)
│ │   */
│ │        }
│ │  
│ │        /* "_yaml.pyx":768
│ │ - *                             self.anchors[anchor].start_mark, "second occurence", mark)
│ │ + *                             self.anchors[anchor].start_mark, "second occurrence", mark)
│ │   *                 else:
│ │ - *                     raise ComposerError(u"found duplicate anchor; first occurence",             # <<<<<<<<<<<<<<
│ │ - *                             self.anchors[anchor].start_mark, u"second occurence", mark)
│ │ + *                     raise ComposerError(u"found duplicate anchor; first occurrence",             # <<<<<<<<<<<<<<
│ │ + *                             self.anchors[anchor].start_mark, u"second occurrence", mark)
│ │   *         self.descend_resolver(parent, index)
│ │   */
│ │        /*else*/ {
│ │ -        __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_ComposerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 768, __pyx_L1_error)
│ │ +        __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_ComposerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 768, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_3);
│ │  
│ │          /* "_yaml.pyx":769
│ │   *                 else:
│ │ - *                     raise ComposerError(u"found duplicate anchor; first occurence",
│ │ - *                             self.anchors[anchor].start_mark, u"second occurence", mark)             # <<<<<<<<<<<<<<
│ │ + *                     raise ComposerError(u"found duplicate anchor; first occurrence",
│ │ + *                             self.anchors[anchor].start_mark, u"second occurrence", mark)             # <<<<<<<<<<<<<<
│ │   *         self.descend_resolver(parent, index)
│ │   *         if self.parsed_event.type == YAML_SCALAR_EVENT:
│ │   */
│ │          __pyx_t_8 = __Pyx_PyObject_GetItem(__pyx_v_self->anchors, __pyx_v_anchor); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 769, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_8);
│ │          __pyx_t_6 = __Pyx_PyObject_GetAttrStr(__pyx_t_8, __pyx_n_s_start_mark); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 769, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_6);
│ │ @@ -12177,24 +11865,24 @@
│ │              __Pyx_INCREF(function);
│ │              __Pyx_DECREF_SET(__pyx_t_3, function);
│ │              __pyx_t_1 = 1;
│ │            }
│ │          }
│ │          #if CYTHON_FAST_PYCALL
│ │          if (PyFunction_Check(__pyx_t_3)) {
│ │ -          PyObject *__pyx_temp[5] = {__pyx_t_8, __pyx_kp_u_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_u_second_occurence, ((PyObject *)__pyx_v_mark)};
│ │ +          PyObject *__pyx_temp[5] = {__pyx_t_8, __pyx_kp_u_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_u_second_occurrence, ((PyObject *)__pyx_v_mark)};
│ │            __pyx_t_5 = __Pyx_PyFunction_FastCall(__pyx_t_3, __pyx_temp+1-__pyx_t_1, 4+__pyx_t_1); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 768, __pyx_L1_error)
│ │            __Pyx_XDECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │            __Pyx_GOTREF(__pyx_t_5);
│ │            __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │          } else
│ │          #endif
│ │          #if CYTHON_FAST_PYCCALL
│ │          if (__Pyx_PyFastCFunction_Check(__pyx_t_3)) {
│ │ -          PyObject *__pyx_temp[5] = {__pyx_t_8, __pyx_kp_u_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_u_second_occurence, ((PyObject *)__pyx_v_mark)};
│ │ +          PyObject *__pyx_temp[5] = {__pyx_t_8, __pyx_kp_u_found_duplicate_anchor_first_occ, __pyx_t_6, __pyx_kp_u_second_occurrence, ((PyObject *)__pyx_v_mark)};
│ │            __pyx_t_5 = __Pyx_PyCFunction_FastCall(__pyx_t_3, __pyx_temp+1-__pyx_t_1, 4+__pyx_t_1); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 768, __pyx_L1_error)
│ │            __Pyx_XDECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │            __Pyx_GOTREF(__pyx_t_5);
│ │            __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │          } else
│ │          #endif
│ │          {
│ │ @@ -12204,17 +11892,17 @@
│ │              __Pyx_GIVEREF(__pyx_t_8); PyTuple_SET_ITEM(__pyx_t_7, 0, __pyx_t_8); __pyx_t_8 = NULL;
│ │            }
│ │            __Pyx_INCREF(__pyx_kp_u_found_duplicate_anchor_first_occ);
│ │            __Pyx_GIVEREF(__pyx_kp_u_found_duplicate_anchor_first_occ);
│ │            PyTuple_SET_ITEM(__pyx_t_7, 0+__pyx_t_1, __pyx_kp_u_found_duplicate_anchor_first_occ);
│ │            __Pyx_GIVEREF(__pyx_t_6);
│ │            PyTuple_SET_ITEM(__pyx_t_7, 1+__pyx_t_1, __pyx_t_6);
│ │ -          __Pyx_INCREF(__pyx_kp_u_second_occurence);
│ │ -          __Pyx_GIVEREF(__pyx_kp_u_second_occurence);
│ │ -          PyTuple_SET_ITEM(__pyx_t_7, 2+__pyx_t_1, __pyx_kp_u_second_occurence);
│ │ +          __Pyx_INCREF(__pyx_kp_u_second_occurrence);
│ │ +          __Pyx_GIVEREF(__pyx_kp_u_second_occurrence);
│ │ +          PyTuple_SET_ITEM(__pyx_t_7, 2+__pyx_t_1, __pyx_kp_u_second_occurrence);
│ │            __Pyx_INCREF(((PyObject *)__pyx_v_mark));
│ │            __Pyx_GIVEREF(((PyObject *)__pyx_v_mark));
│ │            PyTuple_SET_ITEM(__pyx_t_7, 3+__pyx_t_1, ((PyObject *)__pyx_v_mark));
│ │            __pyx_t_6 = 0;
│ │            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_t_3, __pyx_t_7, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 768, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_5);
│ │            __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ @@ -12240,16 +11928,16 @@
│ │   *         if anchor is not None:             # <<<<<<<<<<<<<<
│ │   *             if anchor in self.anchors:
│ │   *                 mark = Mark(self.stream_name,
│ │   */
│ │    }
│ │  
│ │    /* "_yaml.pyx":770
│ │ - *                     raise ComposerError(u"found duplicate anchor; first occurence",
│ │ - *                             self.anchors[anchor].start_mark, u"second occurence", mark)
│ │ + *                     raise ComposerError(u"found duplicate anchor; first occurrence",
│ │ + *                             self.anchors[anchor].start_mark, u"second occurrence", mark)
│ │   *         self.descend_resolver(parent, index)             # <<<<<<<<<<<<<<
│ │   *         if self.parsed_event.type == YAML_SCALAR_EVENT:
│ │   *             node = self._compose_scalar_node(anchor)
│ │   */
│ │    __pyx_t_3 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_descend_resolver); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 770, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_3);
│ │    __pyx_t_7 = NULL;
│ │ @@ -12296,15 +11984,15 @@
│ │      __Pyx_GOTREF(__pyx_t_5);
│ │      __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │    }
│ │    __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │    __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │  
│ │    /* "_yaml.pyx":771
│ │ - *                             self.anchors[anchor].start_mark, u"second occurence", mark)
│ │ + *                             self.anchors[anchor].start_mark, u"second occurrence", mark)
│ │   *         self.descend_resolver(parent, index)
│ │   *         if self.parsed_event.type == YAML_SCALAR_EVENT:             # <<<<<<<<<<<<<<
│ │   *             node = self._compose_scalar_node(anchor)
│ │   *         elif self.parsed_event.type == YAML_SEQUENCE_START_EVENT:
│ │   */
│ │    switch (__pyx_v_self->parsed_event.type) {
│ │      case YAML_SCALAR_EVENT:
│ │ @@ -12318,29 +12006,21 @@
│ │   */
│ │      __pyx_t_5 = ((struct __pyx_vtabstruct_5_yaml_CParser *)__pyx_v_self->__pyx_vtab)->_compose_scalar_node(__pyx_v_self, __pyx_v_anchor); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 772, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_5);
│ │      __pyx_v_node = __pyx_t_5;
│ │      __pyx_t_5 = 0;
│ │  
│ │      /* "_yaml.pyx":771
│ │ - *                             self.anchors[anchor].start_mark, u"second occurence", mark)
│ │ + *                             self.anchors[anchor].start_mark, u"second occurrence", mark)
│ │   *         self.descend_resolver(parent, index)
│ │   *         if self.parsed_event.type == YAML_SCALAR_EVENT:             # <<<<<<<<<<<<<<
│ │   *             node = self._compose_scalar_node(anchor)
│ │   *         elif self.parsed_event.type == YAML_SEQUENCE_START_EVENT:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":773
│ │ - *         if self.parsed_event.type == YAML_SCALAR_EVENT:
│ │ - *             node = self._compose_scalar_node(anchor)
│ │ - *         elif self.parsed_event.type == YAML_SEQUENCE_START_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             node = self._compose_sequence_node(anchor)
│ │ - *         elif self.parsed_event.type == YAML_MAPPING_START_EVENT:
│ │ - */
│ │      case YAML_SEQUENCE_START_EVENT:
│ │  
│ │      /* "_yaml.pyx":774
│ │   *             node = self._compose_scalar_node(anchor)
│ │   *         elif self.parsed_event.type == YAML_SEQUENCE_START_EVENT:
│ │   *             node = self._compose_sequence_node(anchor)             # <<<<<<<<<<<<<<
│ │   *         elif self.parsed_event.type == YAML_MAPPING_START_EVENT:
│ │ @@ -12355,22 +12035,14 @@
│ │   *         if self.parsed_event.type == YAML_SCALAR_EVENT:
│ │   *             node = self._compose_scalar_node(anchor)
│ │   *         elif self.parsed_event.type == YAML_SEQUENCE_START_EVENT:             # <<<<<<<<<<<<<<
│ │   *             node = self._compose_sequence_node(anchor)
│ │   *         elif self.parsed_event.type == YAML_MAPPING_START_EVENT:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":775
│ │ - *         elif self.parsed_event.type == YAML_SEQUENCE_START_EVENT:
│ │ - *             node = self._compose_sequence_node(anchor)
│ │ - *         elif self.parsed_event.type == YAML_MAPPING_START_EVENT:             # <<<<<<<<<<<<<<
│ │ - *             node = self._compose_mapping_node(anchor)
│ │ - *         self.ascend_resolver()
│ │ - */
│ │      case YAML_MAPPING_START_EVENT:
│ │  
│ │      /* "_yaml.pyx":776
│ │   *             node = self._compose_sequence_node(anchor)
│ │   *         elif self.parsed_event.type == YAML_MAPPING_START_EVENT:
│ │   *             node = self._compose_mapping_node(anchor)             # <<<<<<<<<<<<<<
│ │   *         self.ascend_resolver()
│ │ @@ -12407,20 +12079,17 @@
│ │      if (likely(__pyx_t_6)) {
│ │        PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │        __Pyx_INCREF(__pyx_t_6);
│ │        __Pyx_INCREF(function);
│ │        __Pyx_DECREF_SET(__pyx_t_3, function);
│ │      }
│ │    }
│ │ -  if (__pyx_t_6) {
│ │ -    __pyx_t_5 = __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_t_6); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 777, __pyx_L1_error)
│ │ -    __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ -  } else {
│ │ -    __pyx_t_5 = __Pyx_PyObject_CallNoArg(__pyx_t_3); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 777, __pyx_L1_error)
│ │ -  }
│ │ +  __pyx_t_5 = (__pyx_t_6) ? __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_t_6) : __Pyx_PyObject_CallNoArg(__pyx_t_3);
│ │ +  __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ +  if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 777, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_5);
│ │    __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │    __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │  
│ │    /* "_yaml.pyx":778
│ │   *             node = self._compose_mapping_node(anchor)
│ │   *         self.ascend_resolver()
│ │ @@ -12755,15 +12424,15 @@
│ │   *                         and self.parsed_event.data.scalar.tag[1] == c'\0'):
│ │   *             tag = self.resolve(ScalarNode, value, (plain_implicit, quoted_implicit))             # <<<<<<<<<<<<<<
│ │   *         else:
│ │   *             tag = PyUnicode_FromString(self.parsed_event.data.scalar.tag)
│ │   */
│ │      __pyx_t_1 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_resolve); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 802, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │ -    __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 802, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 802, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __pyx_t_3 = __Pyx_PyBool_FromLong(__pyx_v_plain_implicit); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 802, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │      __pyx_t_7 = __Pyx_PyBool_FromLong(__pyx_v_quoted_implicit); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 802, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_7);
│ │      __pyx_t_8 = PyTuple_New(2); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 802, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_8);
│ │ @@ -12887,22 +12556,14 @@
│ │   *             tag = PyUnicode_FromString(self.parsed_event.data.scalar.tag)
│ │   *         style = None
│ │   *         if self.parsed_event.data.scalar.style == YAML_PLAIN_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *             style = u''
│ │   *         elif self.parsed_event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":808
│ │ - *         if self.parsed_event.data.scalar.style == YAML_PLAIN_SCALAR_STYLE:
│ │ - *             style = u''
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *             style = u'\''
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ - */
│ │      case YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │  
│ │      /* "_yaml.pyx":809
│ │   *             style = u''
│ │   *         elif self.parsed_event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   *             style = u'\''             # <<<<<<<<<<<<<<
│ │   *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ @@ -12915,22 +12576,14 @@
│ │   *         if self.parsed_event.data.scalar.style == YAML_PLAIN_SCALAR_STYLE:
│ │   *             style = u''
│ │   *         elif self.parsed_event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *             style = u'\''
│ │   *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":810
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │ - *             style = u'\''
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *             style = u'"'
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ - */
│ │      case YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │  
│ │      /* "_yaml.pyx":811
│ │   *             style = u'\''
│ │   *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   *             style = u'"'             # <<<<<<<<<<<<<<
│ │   *         elif self.parsed_event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ @@ -12943,22 +12596,14 @@
│ │   *         elif self.parsed_event.data.scalar.style == YAML_SINGLE_QUOTED_SCALAR_STYLE:
│ │   *             style = u'\''
│ │   *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *             style = u'"'
│ │   *         elif self.parsed_event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":812
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │ - *             style = u'"'
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *             style = u'|'
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │ - */
│ │      case YAML_LITERAL_SCALAR_STYLE:
│ │  
│ │      /* "_yaml.pyx":813
│ │   *             style = u'"'
│ │   *         elif self.parsed_event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │   *             style = u'|'             # <<<<<<<<<<<<<<
│ │   *         elif self.parsed_event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │ @@ -12971,22 +12616,14 @@
│ │   *         elif self.parsed_event.data.scalar.style == YAML_DOUBLE_QUOTED_SCALAR_STYLE:
│ │   *             style = u'"'
│ │   *         elif self.parsed_event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │   *             style = u'|'
│ │   *         elif self.parsed_event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":814
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_LITERAL_SCALAR_STYLE:
│ │ - *             style = u'|'
│ │ - *         elif self.parsed_event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:             # <<<<<<<<<<<<<<
│ │ - *             style = u'>'
│ │ - *         node = ScalarNode(tag, value, start_mark, end_mark, style)
│ │ - */
│ │      case YAML_FOLDED_SCALAR_STYLE:
│ │  
│ │      /* "_yaml.pyx":815
│ │   *             style = u'|'
│ │   *         elif self.parsed_event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   *             style = u'>'             # <<<<<<<<<<<<<<
│ │   *         node = ScalarNode(tag, value, start_mark, end_mark, style)
│ │ @@ -13009,15 +12646,15 @@
│ │    /* "_yaml.pyx":816
│ │   *         elif self.parsed_event.data.scalar.style == YAML_FOLDED_SCALAR_STYLE:
│ │   *             style = u'>'
│ │   *         node = ScalarNode(tag, value, start_mark, end_mark, style)             # <<<<<<<<<<<<<<
│ │   *         if anchor is not None:
│ │   *             self.anchors[anchor] = node
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 816, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 816, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_3 = NULL;
│ │    __pyx_t_9 = 0;
│ │    if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_1))) {
│ │      __pyx_t_3 = PyMethod_GET_SELF(__pyx_t_1);
│ │      if (likely(__pyx_t_3)) {
│ │        PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_1);
│ │ @@ -13335,15 +12972,15 @@
│ │   *                         and self.parsed_event.data.sequence_start.tag[1] == c'\0'):
│ │   *             tag = self.resolve(SequenceNode, None, implicit)             # <<<<<<<<<<<<<<
│ │   *         else:
│ │   *             tag = PyUnicode_FromString(self.parsed_event.data.sequence_start.tag)
│ │   */
│ │      __pyx_t_4 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_resolve); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 835, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │ -    __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 835, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_2, __pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 835, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │      __pyx_t_1 = __Pyx_PyBool_FromLong(__pyx_v_implicit); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 835, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_7 = NULL;
│ │      __pyx_t_8 = 0;
│ │      if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_4))) {
│ │        __pyx_t_7 = PyMethod_GET_SELF(__pyx_t_4);
│ │ @@ -13457,22 +13094,14 @@
│ │   *             tag = PyUnicode_FromString(self.parsed_event.data.sequence_start.tag)
│ │   *         flow_style = None
│ │   *         if self.parsed_event.data.sequence_start.style == YAML_FLOW_SEQUENCE_STYLE:             # <<<<<<<<<<<<<<
│ │   *             flow_style = True
│ │   *         elif self.parsed_event.data.sequence_start.style == YAML_BLOCK_SEQUENCE_STYLE:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":841
│ │ - *         if self.parsed_event.data.sequence_start.style == YAML_FLOW_SEQUENCE_STYLE:
│ │ - *             flow_style = True
│ │ - *         elif self.parsed_event.data.sequence_start.style == YAML_BLOCK_SEQUENCE_STYLE:             # <<<<<<<<<<<<<<
│ │ - *             flow_style = False
│ │ - *         value = []
│ │ - */
│ │      case YAML_BLOCK_SEQUENCE_STYLE:
│ │  
│ │      /* "_yaml.pyx":842
│ │   *             flow_style = True
│ │   *         elif self.parsed_event.data.sequence_start.style == YAML_BLOCK_SEQUENCE_STYLE:
│ │   *             flow_style = False             # <<<<<<<<<<<<<<
│ │   *         value = []
│ │ @@ -13507,15 +13136,15 @@
│ │    /* "_yaml.pyx":844
│ │   *             flow_style = False
│ │   *         value = []
│ │   *         node = SequenceNode(tag, value, start_mark, None, flow_style)             # <<<<<<<<<<<<<<
│ │   *         if anchor is not None:
│ │   *             self.anchors[anchor] = node
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 844, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 844, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_9 = NULL;
│ │    __pyx_t_8 = 0;
│ │    if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_4))) {
│ │      __pyx_t_9 = PyMethod_GET_SELF(__pyx_t_4);
│ │      if (likely(__pyx_t_9)) {
│ │        PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_4);
│ │ @@ -13968,15 +13597,15 @@
│ │   *                         and self.parsed_event.data.mapping_start.tag[1] == c'\0'):
│ │   *             tag = self.resolve(MappingNode, None, implicit)             # <<<<<<<<<<<<<<
│ │   *         else:
│ │   *             tag = PyUnicode_FromString(self.parsed_event.data.mapping_start.tag)
│ │   */
│ │      __pyx_t_4 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_resolve); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 874, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │ -    __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingNode); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 874, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_2, __pyx_n_s_MappingNode); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 874, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │      __pyx_t_1 = __Pyx_PyBool_FromLong(__pyx_v_implicit); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 874, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_7 = NULL;
│ │      __pyx_t_8 = 0;
│ │      if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_4))) {
│ │        __pyx_t_7 = PyMethod_GET_SELF(__pyx_t_4);
│ │ @@ -14090,22 +13719,14 @@
│ │   *             tag = PyUnicode_FromString(self.parsed_event.data.mapping_start.tag)
│ │   *         flow_style = None
│ │   *         if self.parsed_event.data.mapping_start.style == YAML_FLOW_MAPPING_STYLE:             # <<<<<<<<<<<<<<
│ │   *             flow_style = True
│ │   *         elif self.parsed_event.data.mapping_start.style == YAML_BLOCK_MAPPING_STYLE:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":880
│ │ - *         if self.parsed_event.data.mapping_start.style == YAML_FLOW_MAPPING_STYLE:
│ │ - *             flow_style = True
│ │ - *         elif self.parsed_event.data.mapping_start.style == YAML_BLOCK_MAPPING_STYLE:             # <<<<<<<<<<<<<<
│ │ - *             flow_style = False
│ │ - *         value = []
│ │ - */
│ │      case YAML_BLOCK_MAPPING_STYLE:
│ │  
│ │      /* "_yaml.pyx":881
│ │   *             flow_style = True
│ │   *         elif self.parsed_event.data.mapping_start.style == YAML_BLOCK_MAPPING_STYLE:
│ │   *             flow_style = False             # <<<<<<<<<<<<<<
│ │   *         value = []
│ │ @@ -14140,15 +13761,15 @@
│ │    /* "_yaml.pyx":883
│ │   *             flow_style = False
│ │   *         value = []
│ │   *         node = MappingNode(tag, value, start_mark, None, flow_style)             # <<<<<<<<<<<<<<
│ │   *         if anchor is not None:
│ │   *             self.anchors[anchor] = node
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 883, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_MappingNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 883, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_9 = NULL;
│ │    __pyx_t_8 = 0;
│ │    if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_4))) {
│ │      __pyx_t_9 = PyMethod_GET_SELF(__pyx_t_4);
│ │      if (likely(__pyx_t_9)) {
│ │        PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_4);
│ │ @@ -14657,15 +14278,14 @@
│ │    __Pyx_RefNannyDeclarations
│ │    PyObject *__pyx_t_1 = NULL;
│ │    int __pyx_t_2;
│ │    int __pyx_t_3;
│ │    PyObject *__pyx_t_4 = NULL;
│ │    PyObject *__pyx_t_5 = NULL;
│ │    PyObject *__pyx_t_6 = NULL;
│ │ -  PyObject *__pyx_t_7 = NULL;
│ │    __Pyx_RefNannySetupContext("input_handler", 0);
│ │  
│ │    /* "_yaml.pyx":910
│ │   * cdef int input_handler(void *data, char *buffer, size_t size, size_t *read) except 0:
│ │   *     cdef CParser parser
│ │   *     parser = <CParser>data             # <<<<<<<<<<<<<<
│ │   *     if parser.stream_cache is None:
│ │ @@ -14704,49 +14324,19 @@
│ │        if (likely(__pyx_t_6)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_4);
│ │          __Pyx_INCREF(__pyx_t_6);
│ │          __Pyx_INCREF(function);
│ │          __Pyx_DECREF_SET(__pyx_t_4, function);
│ │        }
│ │      }
│ │ -    if (!__pyx_t_6) {
│ │ -      __pyx_t_1 = __Pyx_PyObject_CallOneArg(__pyx_t_4, __pyx_t_5); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 912, __pyx_L1_error)
│ │ -      __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -      __Pyx_GOTREF(__pyx_t_1);
│ │ -    } else {
│ │ -      #if CYTHON_FAST_PYCALL
│ │ -      if (PyFunction_Check(__pyx_t_4)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_6, __pyx_t_5};
│ │ -        __pyx_t_1 = __Pyx_PyFunction_FastCall(__pyx_t_4, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 912, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_1);
│ │ -        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -      } else
│ │ -      #endif
│ │ -      #if CYTHON_FAST_PYCCALL
│ │ -      if (__Pyx_PyFastCFunction_Check(__pyx_t_4)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_6, __pyx_t_5};
│ │ -        __pyx_t_1 = __Pyx_PyCFunction_FastCall(__pyx_t_4, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 912, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_1);
│ │ -        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -      } else
│ │ -      #endif
│ │ -      {
│ │ -        __pyx_t_7 = PyTuple_New(1+1); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 912, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_7);
│ │ -        __Pyx_GIVEREF(__pyx_t_6); PyTuple_SET_ITEM(__pyx_t_7, 0, __pyx_t_6); __pyx_t_6 = NULL;
│ │ -        __Pyx_GIVEREF(__pyx_t_5);
│ │ -        PyTuple_SET_ITEM(__pyx_t_7, 0+1, __pyx_t_5);
│ │ -        __pyx_t_5 = 0;
│ │ -        __pyx_t_1 = __Pyx_PyObject_Call(__pyx_t_4, __pyx_t_7, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 912, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_1);
│ │ -        __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ -      }
│ │ -    }
│ │ +    __pyx_t_1 = (__pyx_t_6) ? __Pyx_PyObject_Call2Args(__pyx_t_4, __pyx_t_6, __pyx_t_5) : __Pyx_PyObject_CallOneArg(__pyx_t_4, __pyx_t_5);
│ │ +    __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ +    __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ +    if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 912, __pyx_L1_error)
│ │ +    __Pyx_GOTREF(__pyx_t_1);
│ │      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │      __pyx_v_value = __pyx_t_1;
│ │      __pyx_t_1 = 0;
│ │  
│ │      /* "_yaml.pyx":913
│ │   *     if parser.stream_cache is None:
│ │   *         value = parser.stream.read(size)
│ │ @@ -15030,15 +14620,14 @@
│ │  
│ │    /* function exit code */
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_1);
│ │    __Pyx_XDECREF(__pyx_t_4);
│ │    __Pyx_XDECREF(__pyx_t_5);
│ │    __Pyx_XDECREF(__pyx_t_6);
│ │ -  __Pyx_XDECREF(__pyx_t_7);
│ │    __Pyx_AddTraceback("_yaml.input_handler", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = 0;
│ │    __pyx_L0:;
│ │    __Pyx_XDECREF((PyObject *)__pyx_v_parser);
│ │    __Pyx_XDECREF(__pyx_v_value);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │ @@ -15902,15 +15491,14 @@
│ │    PyObject *__pyx_v_problem = NULL;
│ │    PyObject *__pyx_r = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    int __pyx_t_1;
│ │    PyObject *__pyx_t_2 = NULL;
│ │    PyObject *__pyx_t_3 = NULL;
│ │    PyObject *__pyx_t_4 = NULL;
│ │ -  PyObject *__pyx_t_5 = NULL;
│ │    __Pyx_RefNannySetupContext("_emitter_error", 0);
│ │  
│ │    /* "_yaml.pyx":1003
│ │   * 
│ │   *     cdef object _emitter_error(self):
│ │   *         if self.emitter.error == YAML_MEMORY_ERROR:             # <<<<<<<<<<<<<<
│ │   *             return MemoryError
│ │ @@ -15935,22 +15523,14 @@
│ │   * 
│ │   *     cdef object _emitter_error(self):
│ │   *         if self.emitter.error == YAML_MEMORY_ERROR:             # <<<<<<<<<<<<<<
│ │   *             return MemoryError
│ │   *         elif self.emitter.error == YAML_EMITTER_ERROR:
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":1005
│ │ - *         if self.emitter.error == YAML_MEMORY_ERROR:
│ │ - *             return MemoryError
│ │ - *         elif self.emitter.error == YAML_EMITTER_ERROR:             # <<<<<<<<<<<<<<
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 problem = self.emitter.problem
│ │ - */
│ │      case YAML_EMITTER_ERROR:
│ │  
│ │      /* "_yaml.pyx":1006
│ │   *             return MemoryError
│ │   *         elif self.emitter.error == YAML_EMITTER_ERROR:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 problem = self.emitter.problem
│ │ @@ -16000,58 +15580,30 @@
│ │   *             else:
│ │   *                 problem = PyUnicode_FromString(self.emitter.problem)
│ │   *             return EmitterError(problem)             # <<<<<<<<<<<<<<
│ │   *         if PY_MAJOR_VERSION < 3:
│ │   *             raise ValueError("no emitter error")
│ │   */
│ │      __Pyx_XDECREF(__pyx_r);
│ │ -    __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_EmitterError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_EmitterError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │      __pyx_t_4 = NULL;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_3))) {
│ │        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_3);
│ │        if (likely(__pyx_t_4)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │          __Pyx_INCREF(__pyx_t_4);
│ │          __Pyx_INCREF(function);
│ │          __Pyx_DECREF_SET(__pyx_t_3, function);
│ │        }
│ │      }
│ │ -    if (!__pyx_t_4) {
│ │ -      __pyx_t_2 = __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_v_problem); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_2);
│ │ -    } else {
│ │ -      #if CYTHON_FAST_PYCALL
│ │ -      if (PyFunction_Check(__pyx_t_3)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_4, __pyx_v_problem};
│ │ -        __pyx_t_2 = __Pyx_PyFunction_FastCall(__pyx_t_3, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_2);
│ │ -      } else
│ │ -      #endif
│ │ -      #if CYTHON_FAST_PYCCALL
│ │ -      if (__Pyx_PyFastCFunction_Check(__pyx_t_3)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_4, __pyx_v_problem};
│ │ -        __pyx_t_2 = __Pyx_PyCFunction_FastCall(__pyx_t_3, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_2);
│ │ -      } else
│ │ -      #endif
│ │ -      {
│ │ -        __pyx_t_5 = PyTuple_New(1+1); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_5);
│ │ -        __Pyx_GIVEREF(__pyx_t_4); PyTuple_SET_ITEM(__pyx_t_5, 0, __pyx_t_4); __pyx_t_4 = NULL;
│ │ -        __Pyx_INCREF(__pyx_v_problem);
│ │ -        __Pyx_GIVEREF(__pyx_v_problem);
│ │ -        PyTuple_SET_ITEM(__pyx_t_5, 0+1, __pyx_v_problem);
│ │ -        __pyx_t_2 = __Pyx_PyObject_Call(__pyx_t_3, __pyx_t_5, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_2);
│ │ -        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -      }
│ │ -    }
│ │ +    __pyx_t_2 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_v_problem) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_v_problem);
│ │ +    __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +    if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1010, __pyx_L1_error)
│ │ +    __Pyx_GOTREF(__pyx_t_2);
│ │      __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │      __pyx_r = __pyx_t_2;
│ │      __pyx_t_2 = 0;
│ │      goto __pyx_L0;
│ │  
│ │      /* "_yaml.pyx":1005
│ │   *         if self.emitter.error == YAML_MEMORY_ERROR:
│ │ @@ -16120,15 +15672,14 @@
│ │   */
│ │  
│ │    /* function exit code */
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_2);
│ │    __Pyx_XDECREF(__pyx_t_3);
│ │    __Pyx_XDECREF(__pyx_t_4);
│ │ -  __Pyx_XDECREF(__pyx_t_5);
│ │    __Pyx_AddTraceback("_yaml.CEmitter._emitter_error", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = 0;
│ │    __pyx_L0:;
│ │    __Pyx_XDECREF(__pyx_v_problem);
│ │    __Pyx_XGIVEREF(__pyx_r);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │ @@ -16195,15 +15746,15 @@
│ │    /* "_yaml.pyx":1034
│ │   *         cdef yaml_mapping_style_t mapping_style
│ │   *         event_class = event_object.__class__
│ │   *         if event_class is StreamStartEvent:             # <<<<<<<<<<<<<<
│ │   *             encoding = YAML_UTF8_ENCODING
│ │   *             if event_object.encoding == u'utf-16-le' or event_object.encoding == 'utf-16-le':
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_StreamStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1034, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_StreamStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1034, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = (__pyx_v_event_class == __pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_3 = (__pyx_t_2 != 0);
│ │    if (__pyx_t_3) {
│ │  
│ │      /* "_yaml.pyx":1035
│ │ @@ -16383,15 +15934,15 @@
│ │    /* "_yaml.pyx":1045
│ │   *                 encoding = YAML_UTF8_ENCODING
│ │   *             yaml_stream_start_event_initialize(event, encoding)
│ │   *         elif event_class is StreamEndEvent:             # <<<<<<<<<<<<<<
│ │   *             yaml_stream_end_event_initialize(event)
│ │   *         elif event_class is DocumentStartEvent:
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_StreamEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1045, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_StreamEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1045, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = (__pyx_v_event_class == __pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_3 = (__pyx_t_2 != 0);
│ │    if (__pyx_t_3) {
│ │  
│ │      /* "_yaml.pyx":1046
│ │ @@ -16416,15 +15967,15 @@
│ │    /* "_yaml.pyx":1047
│ │   *         elif event_class is StreamEndEvent:
│ │   *             yaml_stream_end_event_initialize(event)
│ │   *         elif event_class is DocumentStartEvent:             # <<<<<<<<<<<<<<
│ │   *             version_directive = NULL
│ │   *             if event_object.version:
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_DocumentStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1047, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_DocumentStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1047, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_3 = (__pyx_v_event_class == __pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_2 = (__pyx_t_3 != 0);
│ │    if (__pyx_t_2) {
│ │  
│ │      /* "_yaml.pyx":1048
│ │ @@ -17044,15 +16595,15 @@
│ │    /* "_yaml.pyx":1091
│ │   *                     tag_directives_start, tag_directives_end, implicit) == 0:
│ │   *                 raise MemoryError
│ │   *         elif event_class is DocumentEndEvent:             # <<<<<<<<<<<<<<
│ │   *             implicit = 1
│ │   *             if event_object.explicit:
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_DocumentEndEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1091, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_DocumentEndEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1091, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_2 = (__pyx_v_event_class == __pyx_t_4);
│ │    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │    __pyx_t_3 = (__pyx_t_2 != 0);
│ │    if (__pyx_t_3) {
│ │  
│ │      /* "_yaml.pyx":1092
│ │ @@ -17117,15 +16668,15 @@
│ │    /* "_yaml.pyx":1096
│ │   *                 implicit = 0
│ │   *             yaml_document_end_event_initialize(event, implicit)
│ │   *         elif event_class is AliasEvent:             # <<<<<<<<<<<<<<
│ │   *             anchor = NULL
│ │   *             anchor_object = event_object.anchor
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_AliasEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1096, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_AliasEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1096, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_3 = (__pyx_v_event_class == __pyx_t_4);
│ │    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │    __pyx_t_2 = (__pyx_t_3 != 0);
│ │    if (__pyx_t_2) {
│ │  
│ │      /* "_yaml.pyx":1097
│ │ @@ -17296,15 +16847,15 @@
│ │    /* "_yaml.pyx":1109
│ │   *             if yaml_alias_event_initialize(event, anchor) == 0:
│ │   *                 raise MemoryError
│ │   *         elif event_class is ScalarEvent:             # <<<<<<<<<<<<<<
│ │   *             anchor = NULL
│ │   *             anchor_object = event_object.anchor
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1109, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_ScalarEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1109, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_2 = (__pyx_v_event_class == __pyx_t_4);
│ │    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │    __pyx_t_3 = (__pyx_t_2 != 0);
│ │    if (__pyx_t_3) {
│ │  
│ │      /* "_yaml.pyx":1110
│ │ @@ -17393,15 +16944,15 @@
│ │            /* "_yaml.pyx":1117
│ │   *                 if not PyString_CheckExact(anchor_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"anchor must be a string")
│ │   */
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__32, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1117, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__30, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1117, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1117, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1116
│ │   *                     anchor_object = PyUnicode_AsUTF8String(anchor_object)
│ │ @@ -17416,15 +16967,15 @@
│ │   *                         raise TypeError("anchor must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *                 anchor = PyString_AS_STRING(anchor_object)
│ │   *             tag = NULL
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__33, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1119, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__31, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1119, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1119, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1115
│ │ @@ -17540,15 +17091,15 @@
│ │            /* "_yaml.pyx":1128
│ │   *                 if not PyString_CheckExact(tag_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")
│ │   */
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__34, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1128, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__32, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1128, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1128, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1127
│ │   *                     tag_object = PyUnicode_AsUTF8String(tag_object)
│ │ @@ -17563,15 +17114,15 @@
│ │   *                         raise TypeError("tag must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                 tag = PyString_AS_STRING(tag_object)
│ │   *             value_object = event_object.value
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__35, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1130, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__33, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1130, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1130, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1126
│ │ @@ -17667,15 +17218,15 @@
│ │          /* "_yaml.pyx":1137
│ │   *             if not PyString_CheckExact(value_object):
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │   *                     raise TypeError("value must be a string")             # <<<<<<<<<<<<<<
│ │   *                 else:
│ │   *                     raise TypeError(u"value must be a string")
│ │   */
│ │ -        __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__36, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1137, __pyx_L1_error)
│ │ +        __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__34, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1137, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_4);
│ │          __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │          __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │          __PYX_ERR(0, 1137, __pyx_L1_error)
│ │  
│ │          /* "_yaml.pyx":1136
│ │   *                 value_object = PyUnicode_AsUTF8String(value_object)
│ │ @@ -17690,15 +17241,15 @@
│ │   *                     raise TypeError("value must be a string")
│ │   *                 else:
│ │   *                     raise TypeError(u"value must be a string")             # <<<<<<<<<<<<<<
│ │   *             value = PyString_AS_STRING(value_object)
│ │   *             length = PyString_GET_SIZE(value_object)
│ │   */
│ │        /*else*/ {
│ │ -        __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__37, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1139, __pyx_L1_error)
│ │ +        __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__35, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1139, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_4);
│ │          __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │          __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │          __PYX_ERR(0, 1139, __pyx_L1_error)
│ │        }
│ │  
│ │        /* "_yaml.pyx":1135
│ │ @@ -18019,15 +17570,15 @@
│ │    /* "_yaml.pyx":1160
│ │   *                     plain_implicit, quoted_implicit, scalar_style) == 0:
│ │   *                 raise MemoryError
│ │   *         elif event_class is SequenceStartEvent:             # <<<<<<<<<<<<<<
│ │   *             anchor = NULL
│ │   *             anchor_object = event_object.anchor
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceStartEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1160, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_SequenceStartEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1160, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_2 = (__pyx_v_event_class == __pyx_t_4);
│ │    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │    __pyx_t_3 = (__pyx_t_2 != 0);
│ │    if (__pyx_t_3) {
│ │  
│ │      /* "_yaml.pyx":1161
│ │ @@ -18116,15 +17667,15 @@
│ │            /* "_yaml.pyx":1168
│ │   *                 if not PyString_CheckExact(anchor_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"anchor must be a string")
│ │   */
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__38, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1168, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__30, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1168, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1168, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1167
│ │   *                     anchor_object = PyUnicode_AsUTF8String(anchor_object)
│ │ @@ -18139,15 +17690,15 @@
│ │   *                         raise TypeError("anchor must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *                 anchor = PyString_AS_STRING(anchor_object)
│ │   *             tag = NULL
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__39, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1170, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__31, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1170, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1170, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1166
│ │ @@ -18263,15 +17814,15 @@
│ │            /* "_yaml.pyx":1179
│ │   *                 if not PyString_CheckExact(tag_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")
│ │   */
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__40, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1179, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__32, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1179, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1179, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1178
│ │   *                     tag_object = PyUnicode_AsUTF8String(tag_object)
│ │ @@ -18286,15 +17837,15 @@
│ │   *                         raise TypeError("tag must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                 tag = PyString_AS_STRING(tag_object)
│ │   *             implicit = 0
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__41, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1181, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__33, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1181, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1181, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1177
│ │ @@ -18453,15 +18004,15 @@
│ │    /* "_yaml.pyx":1192
│ │   *                     implicit, sequence_style) == 0:
│ │   *                 raise MemoryError
│ │   *         elif event_class is MappingStartEvent:             # <<<<<<<<<<<<<<
│ │   *             anchor = NULL
│ │   *             anchor_object = event_object.anchor
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingStartEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1192, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_MappingStartEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1192, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_3 = (__pyx_v_event_class == __pyx_t_4);
│ │    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │    __pyx_t_2 = (__pyx_t_3 != 0);
│ │    if (__pyx_t_2) {
│ │  
│ │      /* "_yaml.pyx":1193
│ │ @@ -18550,15 +18101,15 @@
│ │            /* "_yaml.pyx":1200
│ │   *                 if not PyString_CheckExact(anchor_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"anchor must be a string")
│ │   */
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__42, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1200, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__30, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1200, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1200, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1199
│ │   *                     anchor_object = PyUnicode_AsUTF8String(anchor_object)
│ │ @@ -18573,15 +18124,15 @@
│ │   *                         raise TypeError("anchor must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *                 anchor = PyString_AS_STRING(anchor_object)
│ │   *             tag = NULL
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__43, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1202, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__31, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1202, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1202, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1198
│ │ @@ -18697,15 +18248,15 @@
│ │            /* "_yaml.pyx":1211
│ │   *                 if not PyString_CheckExact(tag_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")
│ │   */
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__44, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1211, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__32, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1211, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1211, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1210
│ │   *                     tag_object = PyUnicode_AsUTF8String(tag_object)
│ │ @@ -18720,15 +18271,15 @@
│ │   *                         raise TypeError("tag must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                 tag = PyString_AS_STRING(tag_object)
│ │   *             implicit = 0
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__45, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1213, __pyx_L1_error)
│ │ +          __pyx_t_4 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__33, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1213, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_4);
│ │            __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │            __PYX_ERR(0, 1213, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1209
│ │ @@ -18887,15 +18438,15 @@
│ │    /* "_yaml.pyx":1224
│ │   *                     implicit, mapping_style) == 0:
│ │   *                 raise MemoryError
│ │   *         elif event_class is SequenceEndEvent:             # <<<<<<<<<<<<<<
│ │   *             yaml_sequence_end_event_initialize(event)
│ │   *         elif event_class is MappingEndEvent:
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceEndEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1224, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_SequenceEndEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1224, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_2 = (__pyx_v_event_class == __pyx_t_4);
│ │    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │    __pyx_t_3 = (__pyx_t_2 != 0);
│ │    if (__pyx_t_3) {
│ │  
│ │      /* "_yaml.pyx":1225
│ │ @@ -18920,15 +18471,15 @@
│ │    /* "_yaml.pyx":1226
│ │   *         elif event_class is SequenceEndEvent:
│ │   *             yaml_sequence_end_event_initialize(event)
│ │   *         elif event_class is MappingEndEvent:             # <<<<<<<<<<<<<<
│ │   *             yaml_mapping_end_event_initialize(event)
│ │   *         else:
│ │   */
│ │ -  __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingEndEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1226, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_MappingEndEvent); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1226, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_4);
│ │    __pyx_t_3 = (__pyx_v_event_class == __pyx_t_4);
│ │    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │    __pyx_t_2 = (__pyx_t_3 != 0);
│ │    if (__pyx_t_2) {
│ │  
│ │      /* "_yaml.pyx":1227
│ │ @@ -18964,15 +18515,15 @@
│ │        /* "_yaml.pyx":1230
│ │   *         else:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise TypeError("invalid event %s" % event_object)             # <<<<<<<<<<<<<<
│ │   *             else:
│ │   *                 raise TypeError(u"invalid event %s" % event_object)
│ │   */
│ │ -      __pyx_t_4 = __Pyx_PyString_Format(__pyx_kp_s_invalid_event_s, __pyx_v_event_object); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1230, __pyx_L1_error)
│ │ +      __pyx_t_4 = __Pyx_PyString_FormatSafe(__pyx_kp_s_invalid_event_s, __pyx_v_event_object); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1230, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_4);
│ │        __pyx_t_8 = __Pyx_PyObject_CallOneArg(__pyx_builtin_TypeError, __pyx_t_4); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 1230, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_8);
│ │        __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │        __Pyx_Raise(__pyx_t_8, 0, 0, 0);
│ │        __Pyx_DECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │        __PYX_ERR(0, 1230, __pyx_L1_error)
│ │ @@ -18990,15 +18541,15 @@
│ │   *                 raise TypeError("invalid event %s" % event_object)
│ │   *             else:
│ │   *                 raise TypeError(u"invalid event %s" % event_object)             # <<<<<<<<<<<<<<
│ │   *         return 1
│ │   * 
│ │   */
│ │      /*else*/ {
│ │ -      __pyx_t_8 = PyUnicode_Format(__pyx_kp_u_invalid_event_s, __pyx_v_event_object); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 1232, __pyx_L1_error)
│ │ +      __pyx_t_8 = __Pyx_PyUnicode_FormatSafe(__pyx_kp_u_invalid_event_s, __pyx_v_event_object); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 1232, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_8);
│ │        __pyx_t_4 = __Pyx_PyObject_CallOneArg(__pyx_builtin_TypeError, __pyx_t_8); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1232, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_4);
│ │        __Pyx_DECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │        __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │        __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │        __PYX_ERR(0, 1232, __pyx_L1_error)
│ │ @@ -19176,14 +18727,15 @@
│ │    PyObject *__pyx_r = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    int __pyx_t_1;
│ │    int __pyx_t_2;
│ │    int __pyx_t_3;
│ │    PyObject *__pyx_t_4 = NULL;
│ │    PyObject *__pyx_t_5 = NULL;
│ │ +  PyObject *__pyx_t_6 = NULL;
│ │    __Pyx_RefNannySetupContext("open", 0);
│ │  
│ │    /* "_yaml.pyx":1245
│ │   *         cdef yaml_event_t event
│ │   *         cdef yaml_encoding_t encoding
│ │   *         if self.closed == -1:             # <<<<<<<<<<<<<<
│ │   *             if self.use_encoding == u'utf-16-le' or self.use_encoding == 'utf-16-le':
│ │ @@ -19399,22 +18951,14 @@
│ │   *         cdef yaml_event_t event
│ │   *         cdef yaml_encoding_t encoding
│ │   *         if self.closed == -1:             # <<<<<<<<<<<<<<
│ │   *             if self.use_encoding == u'utf-16-le' or self.use_encoding == 'utf-16-le':
│ │   *                 encoding = YAML_UTF16LE_ENCODING
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":1261
│ │ - *                 raise error
│ │ - *             self.closed = 0
│ │ - *         elif self.closed == 1:             # <<<<<<<<<<<<<<
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 raise SerializerError("serializer is closed")
│ │ - */
│ │      case 1:
│ │  
│ │      /* "_yaml.pyx":1262
│ │   *             self.closed = 0
│ │   *         elif self.closed == 1:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 raise SerializerError("serializer is closed")
│ │ @@ -19426,21 +18970,33 @@
│ │        /* "_yaml.pyx":1263
│ │   *         elif self.closed == 1:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise SerializerError("serializer is closed")             # <<<<<<<<<<<<<<
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is closed")
│ │   */
│ │ -      __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1263, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_4);
│ │ -      __pyx_t_5 = __Pyx_PyObject_Call(__pyx_t_4, __pyx_tuple__46, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1263, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_5, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1263, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_5);
│ │ -      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -      __Pyx_Raise(__pyx_t_5, 0, 0, 0);
│ │ +      __pyx_t_6 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_5))) {
│ │ +        __pyx_t_6 = PyMethod_GET_SELF(__pyx_t_5);
│ │ +        if (likely(__pyx_t_6)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_5);
│ │ +          __Pyx_INCREF(__pyx_t_6);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_5, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_4 = (__pyx_t_6) ? __Pyx_PyObject_Call2Args(__pyx_t_5, __pyx_t_6, __pyx_kp_s_serializer_is_closed) : __Pyx_PyObject_CallOneArg(__pyx_t_5, __pyx_kp_s_serializer_is_closed);
│ │ +      __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ +      if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1263, __pyx_L1_error)
│ │ +      __Pyx_GOTREF(__pyx_t_4);
│ │        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ +      __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │ +      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │        __PYX_ERR(0, 1263, __pyx_L1_error)
│ │  
│ │        /* "_yaml.pyx":1262
│ │   *             self.closed = 0
│ │   *         elif self.closed == 1:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 raise SerializerError("serializer is closed")
│ │ @@ -19452,17 +19008,29 @@
│ │   *                 raise SerializerError("serializer is closed")
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is closed")             # <<<<<<<<<<<<<<
│ │   *         else:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   */
│ │      /*else*/ {
│ │ -      __pyx_t_5 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1265, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_5, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1265, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_5);
│ │ -      __pyx_t_4 = __Pyx_PyObject_Call(__pyx_t_5, __pyx_tuple__47, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1265, __pyx_L1_error)
│ │ +      __pyx_t_6 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_5))) {
│ │ +        __pyx_t_6 = PyMethod_GET_SELF(__pyx_t_5);
│ │ +        if (likely(__pyx_t_6)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_5);
│ │ +          __Pyx_INCREF(__pyx_t_6);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_5, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_4 = (__pyx_t_6) ? __Pyx_PyObject_Call2Args(__pyx_t_5, __pyx_t_6, __pyx_kp_u_serializer_is_closed) : __Pyx_PyObject_CallOneArg(__pyx_t_5, __pyx_kp_u_serializer_is_closed);
│ │ +      __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ +      if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1265, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_4);
│ │        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │        __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │        __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │        __PYX_ERR(0, 1265, __pyx_L1_error)
│ │      }
│ │  
│ │ @@ -19489,21 +19057,33 @@
│ │        /* "_yaml.pyx":1268
│ │   *         else:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise SerializerError("serializer is already opened")             # <<<<<<<<<<<<<<
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is already opened")
│ │   */
│ │ -      __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1268, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_4);
│ │ -      __pyx_t_5 = __Pyx_PyObject_Call(__pyx_t_4, __pyx_tuple__48, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1268, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_5, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1268, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_5);
│ │ -      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -      __Pyx_Raise(__pyx_t_5, 0, 0, 0);
│ │ +      __pyx_t_6 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_5))) {
│ │ +        __pyx_t_6 = PyMethod_GET_SELF(__pyx_t_5);
│ │ +        if (likely(__pyx_t_6)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_5);
│ │ +          __Pyx_INCREF(__pyx_t_6);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_5, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_4 = (__pyx_t_6) ? __Pyx_PyObject_Call2Args(__pyx_t_5, __pyx_t_6, __pyx_kp_s_serializer_is_already_opened) : __Pyx_PyObject_CallOneArg(__pyx_t_5, __pyx_kp_s_serializer_is_already_opened);
│ │ +      __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ +      if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1268, __pyx_L1_error)
│ │ +      __Pyx_GOTREF(__pyx_t_4);
│ │        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ +      __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │ +      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │        __PYX_ERR(0, 1268, __pyx_L1_error)
│ │  
│ │        /* "_yaml.pyx":1267
│ │   *                 raise SerializerError(u"serializer is closed")
│ │   *         else:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 raise SerializerError("serializer is already opened")
│ │ @@ -19515,17 +19095,29 @@
│ │   *                 raise SerializerError("serializer is already opened")
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is already opened")             # <<<<<<<<<<<<<<
│ │   * 
│ │   *     def close(self):
│ │   */
│ │      /*else*/ {
│ │ -      __pyx_t_5 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1270, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_5, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1270, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_5);
│ │ -      __pyx_t_4 = __Pyx_PyObject_Call(__pyx_t_5, __pyx_tuple__49, NULL); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1270, __pyx_L1_error)
│ │ +      __pyx_t_6 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_5))) {
│ │ +        __pyx_t_6 = PyMethod_GET_SELF(__pyx_t_5);
│ │ +        if (likely(__pyx_t_6)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_5);
│ │ +          __Pyx_INCREF(__pyx_t_6);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_5, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_4 = (__pyx_t_6) ? __Pyx_PyObject_Call2Args(__pyx_t_5, __pyx_t_6, __pyx_kp_u_serializer_is_already_opened) : __Pyx_PyObject_CallOneArg(__pyx_t_5, __pyx_kp_u_serializer_is_already_opened);
│ │ +      __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ +      if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1270, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_4);
│ │        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │        __Pyx_Raise(__pyx_t_4, 0, 0, 0);
│ │        __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │        __PYX_ERR(0, 1270, __pyx_L1_error)
│ │      }
│ │      break;
│ │ @@ -19541,14 +19133,15 @@
│ │  
│ │    /* function exit code */
│ │    __pyx_r = Py_None; __Pyx_INCREF(Py_None);
│ │    goto __pyx_L0;
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_4);
│ │    __Pyx_XDECREF(__pyx_t_5);
│ │ +  __Pyx_XDECREF(__pyx_t_6);
│ │    __Pyx_AddTraceback("_yaml.CEmitter.open", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = NULL;
│ │    __pyx_L0:;
│ │    __Pyx_XDECREF(__pyx_v_error);
│ │    __Pyx_XGIVEREF(__pyx_r);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │ @@ -19579,15 +19172,16 @@
│ │    yaml_event_t __pyx_v_event;
│ │    PyObject *__pyx_v_error = NULL;
│ │    PyObject *__pyx_r = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    int __pyx_t_1;
│ │    PyObject *__pyx_t_2 = NULL;
│ │    PyObject *__pyx_t_3 = NULL;
│ │ -  int __pyx_t_4;
│ │ +  PyObject *__pyx_t_4 = NULL;
│ │ +  int __pyx_t_5;
│ │    __Pyx_RefNannySetupContext("close", 0);
│ │  
│ │    /* "_yaml.pyx":1274
│ │   *     def close(self):
│ │   *         cdef yaml_event_t event
│ │   *         if self.closed == -1:             # <<<<<<<<<<<<<<
│ │   *             if PY_MAJOR_VERSION < 3:
│ │ @@ -19609,21 +19203,33 @@
│ │        /* "_yaml.pyx":1276
│ │   *         if self.closed == -1:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise SerializerError("serializer is not opened")             # <<<<<<<<<<<<<<
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is not opened")
│ │   */
│ │ -      __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1276, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_2);
│ │ -      __pyx_t_3 = __Pyx_PyObject_Call(__pyx_t_2, __pyx_tuple__50, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1276, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1276, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │ -      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ -      __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │ +      __pyx_t_4 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_3))) {
│ │ +        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_3);
│ │ +        if (likely(__pyx_t_4)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │ +          __Pyx_INCREF(__pyx_t_4);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_3, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_2 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_kp_s_serializer_is_not_opened) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_kp_s_serializer_is_not_opened);
│ │ +      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +      if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1276, __pyx_L1_error)
│ │ +      __Pyx_GOTREF(__pyx_t_2);
│ │        __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │ +      __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │ +      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │        __PYX_ERR(0, 1276, __pyx_L1_error)
│ │  
│ │        /* "_yaml.pyx":1275
│ │   *         cdef yaml_event_t event
│ │   *         if self.closed == -1:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 raise SerializerError("serializer is not opened")
│ │ @@ -19635,17 +19241,29 @@
│ │   *                 raise SerializerError("serializer is not opened")
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is not opened")             # <<<<<<<<<<<<<<
│ │   *         elif self.closed == 0:
│ │   *             yaml_stream_end_event_initialize(&event)
│ │   */
│ │      /*else*/ {
│ │ -      __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1278, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1278, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │ -      __pyx_t_2 = __Pyx_PyObject_Call(__pyx_t_3, __pyx_tuple__51, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1278, __pyx_L1_error)
│ │ +      __pyx_t_4 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_3))) {
│ │ +        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_3);
│ │ +        if (likely(__pyx_t_4)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │ +          __Pyx_INCREF(__pyx_t_4);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_3, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_2 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_kp_u_serializer_is_not_opened) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_kp_u_serializer_is_not_opened);
│ │ +      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +      if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1278, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_2);
│ │        __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │        __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │        __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │        __PYX_ERR(0, 1278, __pyx_L1_error)
│ │      }
│ │  
│ │ @@ -19653,22 +19271,14 @@
│ │   *     def close(self):
│ │   *         cdef yaml_event_t event
│ │   *         if self.closed == -1:             # <<<<<<<<<<<<<<
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise SerializerError("serializer is not opened")
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":1279
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is not opened")
│ │ - *         elif self.closed == 0:             # <<<<<<<<<<<<<<
│ │ - *             yaml_stream_end_event_initialize(&event)
│ │ - *             if yaml_emitter_emit(&self.emitter, &event) == 0:
│ │ - */
│ │      case 0:
│ │  
│ │      /* "_yaml.pyx":1280
│ │   *                 raise SerializerError(u"serializer is not opened")
│ │   *         elif self.closed == 0:
│ │   *             yaml_stream_end_event_initialize(&event)             # <<<<<<<<<<<<<<
│ │   *             if yaml_emitter_emit(&self.emitter, &event) == 0:
│ │ @@ -19679,16 +19289,16 @@
│ │      /* "_yaml.pyx":1281
│ │   *         elif self.closed == 0:
│ │   *             yaml_stream_end_event_initialize(&event)
│ │   *             if yaml_emitter_emit(&self.emitter, &event) == 0:             # <<<<<<<<<<<<<<
│ │   *                 error = self._emitter_error()
│ │   *                 raise error
│ │   */
│ │ -    __pyx_t_4 = yaml_emitter_emit((&__pyx_v_self->emitter), (&__pyx_v_event)); if (unlikely(PyErr_Occurred())) __PYX_ERR(0, 1281, __pyx_L1_error)
│ │ -    __pyx_t_1 = ((__pyx_t_4 == 0) != 0);
│ │ +    __pyx_t_5 = yaml_emitter_emit((&__pyx_v_self->emitter), (&__pyx_v_event)); if (unlikely(PyErr_Occurred())) __PYX_ERR(0, 1281, __pyx_L1_error)
│ │ +    __pyx_t_1 = ((__pyx_t_5 == 0) != 0);
│ │      if (unlikely(__pyx_t_1)) {
│ │  
│ │        /* "_yaml.pyx":1282
│ │   *             yaml_stream_end_event_initialize(&event)
│ │   *             if yaml_emitter_emit(&self.emitter, &event) == 0:
│ │   *                 error = self._emitter_error()             # <<<<<<<<<<<<<<
│ │   *                 raise error
│ │ @@ -19748,14 +19358,15 @@
│ │  
│ │    /* function exit code */
│ │    __pyx_r = Py_None; __Pyx_INCREF(Py_None);
│ │    goto __pyx_L0;
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_2);
│ │    __Pyx_XDECREF(__pyx_t_3);
│ │ +  __Pyx_XDECREF(__pyx_t_4);
│ │    __Pyx_AddTraceback("_yaml.CEmitter.close", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = NULL;
│ │    __pyx_L0:;
│ │    __Pyx_XDECREF(__pyx_v_error);
│ │    __Pyx_XGIVEREF(__pyx_r);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │ @@ -19794,18 +19405,19 @@
│ │    PyObject *__pyx_v_prefix = NULL;
│ │    PyObject *__pyx_v_error = NULL;
│ │    PyObject *__pyx_r = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    int __pyx_t_1;
│ │    PyObject *__pyx_t_2 = NULL;
│ │    PyObject *__pyx_t_3 = NULL;
│ │ -  int __pyx_t_4;
│ │ -  Py_ssize_t __pyx_t_5;
│ │ -  PyObject *(*__pyx_t_6)(PyObject *);
│ │ -  int __pyx_t_7;
│ │ +  PyObject *__pyx_t_4 = NULL;
│ │ +  int __pyx_t_5;
│ │ +  Py_ssize_t __pyx_t_6;
│ │ +  PyObject *(*__pyx_t_7)(PyObject *);
│ │ +  int __pyx_t_8;
│ │    __Pyx_RefNannySetupContext("serialize", 0);
│ │  
│ │    /* "_yaml.pyx":1293
│ │   *         cdef yaml_tag_directive_t *tag_directives_start
│ │   *         cdef yaml_tag_directive_t *tag_directives_end
│ │   *         if self.closed == -1:             # <<<<<<<<<<<<<<
│ │   *             if PY_MAJOR_VERSION < 3:
│ │ @@ -19827,21 +19439,33 @@
│ │        /* "_yaml.pyx":1295
│ │   *         if self.closed == -1:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise SerializerError("serializer is not opened")             # <<<<<<<<<<<<<<
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is not opened")
│ │   */
│ │ -      __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1295, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_2);
│ │ -      __pyx_t_3 = __Pyx_PyObject_Call(__pyx_t_2, __pyx_tuple__52, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1295, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1295, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │ -      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ -      __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │ +      __pyx_t_4 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_3))) {
│ │ +        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_3);
│ │ +        if (likely(__pyx_t_4)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │ +          __Pyx_INCREF(__pyx_t_4);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_3, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_2 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_kp_s_serializer_is_not_opened) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_kp_s_serializer_is_not_opened);
│ │ +      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +      if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1295, __pyx_L1_error)
│ │ +      __Pyx_GOTREF(__pyx_t_2);
│ │        __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │ +      __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │ +      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │        __PYX_ERR(0, 1295, __pyx_L1_error)
│ │  
│ │        /* "_yaml.pyx":1294
│ │   *         cdef yaml_tag_directive_t *tag_directives_end
│ │   *         if self.closed == -1:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 raise SerializerError("serializer is not opened")
│ │ @@ -19853,17 +19477,29 @@
│ │   *                 raise SerializerError("serializer is not opened")
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is not opened")             # <<<<<<<<<<<<<<
│ │   *         elif self.closed == 1:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   */
│ │      /*else*/ {
│ │ -      __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1297, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1297, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │ -      __pyx_t_2 = __Pyx_PyObject_Call(__pyx_t_3, __pyx_tuple__53, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1297, __pyx_L1_error)
│ │ +      __pyx_t_4 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_3))) {
│ │ +        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_3);
│ │ +        if (likely(__pyx_t_4)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │ +          __Pyx_INCREF(__pyx_t_4);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_3, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_2 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_kp_u_serializer_is_not_opened) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_kp_u_serializer_is_not_opened);
│ │ +      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +      if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1297, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_2);
│ │        __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │        __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │        __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │        __PYX_ERR(0, 1297, __pyx_L1_error)
│ │      }
│ │  
│ │ @@ -19871,22 +19507,14 @@
│ │   *         cdef yaml_tag_directive_t *tag_directives_start
│ │   *         cdef yaml_tag_directive_t *tag_directives_end
│ │   *         if self.closed == -1:             # <<<<<<<<<<<<<<
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise SerializerError("serializer is not opened")
│ │   */
│ │      break;
│ │ -
│ │ -    /* "_yaml.pyx":1298
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is not opened")
│ │ - *         elif self.closed == 1:             # <<<<<<<<<<<<<<
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 raise SerializerError("serializer is closed")
│ │ - */
│ │      case 1:
│ │  
│ │      /* "_yaml.pyx":1299
│ │   *                 raise SerializerError(u"serializer is not opened")
│ │   *         elif self.closed == 1:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 raise SerializerError("serializer is closed")
│ │ @@ -19898,21 +19526,33 @@
│ │        /* "_yaml.pyx":1300
│ │   *         elif self.closed == 1:
│ │   *             if PY_MAJOR_VERSION < 3:
│ │   *                 raise SerializerError("serializer is closed")             # <<<<<<<<<<<<<<
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is closed")
│ │   */
│ │ -      __pyx_t_2 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1300, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_2);
│ │ -      __pyx_t_3 = __Pyx_PyObject_Call(__pyx_t_2, __pyx_tuple__54, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1300, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1300, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │ -      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ -      __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │ +      __pyx_t_4 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_3))) {
│ │ +        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_3);
│ │ +        if (likely(__pyx_t_4)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │ +          __Pyx_INCREF(__pyx_t_4);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_3, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_2 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_kp_s_serializer_is_closed) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_kp_s_serializer_is_closed);
│ │ +      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +      if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1300, __pyx_L1_error)
│ │ +      __Pyx_GOTREF(__pyx_t_2);
│ │        __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │ +      __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │ +      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │        __PYX_ERR(0, 1300, __pyx_L1_error)
│ │  
│ │        /* "_yaml.pyx":1299
│ │   *                 raise SerializerError(u"serializer is not opened")
│ │   *         elif self.closed == 1:
│ │   *             if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                 raise SerializerError("serializer is closed")
│ │ @@ -19924,17 +19564,29 @@
│ │   *                 raise SerializerError("serializer is closed")
│ │   *             else:
│ │   *                 raise SerializerError(u"serializer is closed")             # <<<<<<<<<<<<<<
│ │   *         cache = []
│ │   *         version_directive = NULL
│ │   */
│ │      /*else*/ {
│ │ -      __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1302, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1302, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_3);
│ │ -      __pyx_t_2 = __Pyx_PyObject_Call(__pyx_t_3, __pyx_tuple__55, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1302, __pyx_L1_error)
│ │ +      __pyx_t_4 = NULL;
│ │ +      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_3))) {
│ │ +        __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_3);
│ │ +        if (likely(__pyx_t_4)) {
│ │ +          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │ +          __Pyx_INCREF(__pyx_t_4);
│ │ +          __Pyx_INCREF(function);
│ │ +          __Pyx_DECREF_SET(__pyx_t_3, function);
│ │ +        }
│ │ +      }
│ │ +      __pyx_t_2 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_kp_u_serializer_is_closed) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_kp_u_serializer_is_closed);
│ │ +      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +      if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1302, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_2);
│ │        __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │        __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │        __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │        __PYX_ERR(0, 1302, __pyx_L1_error)
│ │      }
│ │  
│ │ @@ -19985,30 +19637,30 @@
│ │   *         if self.use_version:
│ │   *             version_directive_value.major = self.use_version[0]             # <<<<<<<<<<<<<<
│ │   *             version_directive_value.minor = self.use_version[1]
│ │   *             version_directive = &version_directive_value
│ │   */
│ │      __pyx_t_2 = __Pyx_GetItemInt(__pyx_v_self->use_version, 0, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1306, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │ -    __pyx_t_4 = __Pyx_PyInt_As_int(__pyx_t_2); if (unlikely((__pyx_t_4 == (int)-1) && PyErr_Occurred())) __PYX_ERR(0, 1306, __pyx_L1_error)
│ │ +    __pyx_t_5 = __Pyx_PyInt_As_int(__pyx_t_2); if (unlikely((__pyx_t_5 == (int)-1) && PyErr_Occurred())) __PYX_ERR(0, 1306, __pyx_L1_error)
│ │      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ -    __pyx_v_version_directive_value.major = __pyx_t_4;
│ │ +    __pyx_v_version_directive_value.major = __pyx_t_5;
│ │  
│ │      /* "_yaml.pyx":1307
│ │   *         if self.use_version:
│ │   *             version_directive_value.major = self.use_version[0]
│ │   *             version_directive_value.minor = self.use_version[1]             # <<<<<<<<<<<<<<
│ │   *             version_directive = &version_directive_value
│ │   *         tag_directives_start = NULL
│ │   */
│ │      __pyx_t_2 = __Pyx_GetItemInt(__pyx_v_self->use_version, 1, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1307, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │ -    __pyx_t_4 = __Pyx_PyInt_As_int(__pyx_t_2); if (unlikely((__pyx_t_4 == (int)-1) && PyErr_Occurred())) __PYX_ERR(0, 1307, __pyx_L1_error)
│ │ +    __pyx_t_5 = __Pyx_PyInt_As_int(__pyx_t_2); if (unlikely((__pyx_t_5 == (int)-1) && PyErr_Occurred())) __PYX_ERR(0, 1307, __pyx_L1_error)
│ │      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ -    __pyx_v_version_directive_value.minor = __pyx_t_4;
│ │ +    __pyx_v_version_directive_value.minor = __pyx_t_5;
│ │  
│ │      /* "_yaml.pyx":1308
│ │   *             version_directive_value.major = self.use_version[0]
│ │   *             version_directive_value.minor = self.use_version[1]
│ │   *             version_directive = &version_directive_value             # <<<<<<<<<<<<<<
│ │   *         tag_directives_start = NULL
│ │   *         tag_directives_end = NULL
│ │ @@ -20057,17 +19709,17 @@
│ │   *         if self.use_tags:
│ │   *             if len(self.use_tags) > 128:             # <<<<<<<<<<<<<<
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │   *                     raise ValueError("too many tags")
│ │   */
│ │      __pyx_t_2 = __pyx_v_self->use_tags;
│ │      __Pyx_INCREF(__pyx_t_2);
│ │ -    __pyx_t_5 = PyObject_Length(__pyx_t_2); if (unlikely(__pyx_t_5 == ((Py_ssize_t)-1))) __PYX_ERR(0, 1312, __pyx_L1_error)
│ │ +    __pyx_t_6 = PyObject_Length(__pyx_t_2); if (unlikely(__pyx_t_6 == ((Py_ssize_t)-1))) __PYX_ERR(0, 1312, __pyx_L1_error)
│ │      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ -    __pyx_t_1 = ((__pyx_t_5 > 0x80) != 0);
│ │ +    __pyx_t_1 = ((__pyx_t_6 > 0x80) != 0);
│ │      if (__pyx_t_1) {
│ │  
│ │        /* "_yaml.pyx":1313
│ │   *         if self.use_tags:
│ │   *             if len(self.use_tags) > 128:
│ │   *                 if PY_MAJOR_VERSION < 3:             # <<<<<<<<<<<<<<
│ │   *                     raise ValueError("too many tags")
│ │ @@ -20079,15 +19731,15 @@
│ │          /* "_yaml.pyx":1314
│ │   *             if len(self.use_tags) > 128:
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │   *                     raise ValueError("too many tags")             # <<<<<<<<<<<<<<
│ │   *                 else:
│ │   *                     raise ValueError(u"too many tags")
│ │   */
│ │ -        __pyx_t_2 = __Pyx_PyObject_Call(__pyx_builtin_ValueError, __pyx_tuple__56, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1314, __pyx_L1_error)
│ │ +        __pyx_t_2 = __Pyx_PyObject_Call(__pyx_builtin_ValueError, __pyx_tuple__24, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1314, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_2);
│ │          __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │          __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │          __PYX_ERR(0, 1314, __pyx_L1_error)
│ │  
│ │          /* "_yaml.pyx":1313
│ │   *         if self.use_tags:
│ │ @@ -20102,15 +19754,15 @@
│ │   *                     raise ValueError("too many tags")
│ │   *                 else:
│ │   *                     raise ValueError(u"too many tags")             # <<<<<<<<<<<<<<
│ │   *             tag_directives_start = tag_directives_value
│ │   *             tag_directives_end = tag_directives_value
│ │   */
│ │        /*else*/ {
│ │ -        __pyx_t_2 = __Pyx_PyObject_Call(__pyx_builtin_ValueError, __pyx_tuple__57, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1316, __pyx_L1_error)
│ │ +        __pyx_t_2 = __Pyx_PyObject_Call(__pyx_builtin_ValueError, __pyx_tuple__25, NULL); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1316, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_2);
│ │          __Pyx_Raise(__pyx_t_2, 0, 0, 0);
│ │          __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │          __PYX_ERR(0, 1316, __pyx_L1_error)
│ │        }
│ │  
│ │        /* "_yaml.pyx":1312
│ │ @@ -20144,42 +19796,42 @@
│ │   *             tag_directives_start = tag_directives_value
│ │   *             tag_directives_end = tag_directives_value
│ │   *             for handle in self.use_tags:             # <<<<<<<<<<<<<<
│ │   *                 prefix = self.use_tags[handle]
│ │   *                 if PyUnicode_CheckExact(handle):
│ │   */
│ │      if (likely(PyList_CheckExact(__pyx_v_self->use_tags)) || PyTuple_CheckExact(__pyx_v_self->use_tags)) {
│ │ -      __pyx_t_2 = __pyx_v_self->use_tags; __Pyx_INCREF(__pyx_t_2); __pyx_t_5 = 0;
│ │ -      __pyx_t_6 = NULL;
│ │ +      __pyx_t_2 = __pyx_v_self->use_tags; __Pyx_INCREF(__pyx_t_2); __pyx_t_6 = 0;
│ │ +      __pyx_t_7 = NULL;
│ │      } else {
│ │ -      __pyx_t_5 = -1; __pyx_t_2 = PyObject_GetIter(__pyx_v_self->use_tags); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │ +      __pyx_t_6 = -1; __pyx_t_2 = PyObject_GetIter(__pyx_v_self->use_tags); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_2);
│ │ -      __pyx_t_6 = Py_TYPE(__pyx_t_2)->tp_iternext; if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │ +      __pyx_t_7 = Py_TYPE(__pyx_t_2)->tp_iternext; if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │      }
│ │      for (;;) {
│ │ -      if (likely(!__pyx_t_6)) {
│ │ +      if (likely(!__pyx_t_7)) {
│ │          if (likely(PyList_CheckExact(__pyx_t_2))) {
│ │ -          if (__pyx_t_5 >= PyList_GET_SIZE(__pyx_t_2)) break;
│ │ +          if (__pyx_t_6 >= PyList_GET_SIZE(__pyx_t_2)) break;
│ │            #if CYTHON_ASSUME_SAFE_MACROS && !CYTHON_AVOID_BORROWED_REFS
│ │ -          __pyx_t_3 = PyList_GET_ITEM(__pyx_t_2, __pyx_t_5); __Pyx_INCREF(__pyx_t_3); __pyx_t_5++; if (unlikely(0 < 0)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │ +          __pyx_t_3 = PyList_GET_ITEM(__pyx_t_2, __pyx_t_6); __Pyx_INCREF(__pyx_t_3); __pyx_t_6++; if (unlikely(0 < 0)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │            #else
│ │ -          __pyx_t_3 = PySequence_ITEM(__pyx_t_2, __pyx_t_5); __pyx_t_5++; if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │ +          __pyx_t_3 = PySequence_ITEM(__pyx_t_2, __pyx_t_6); __pyx_t_6++; if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_3);
│ │            #endif
│ │          } else {
│ │ -          if (__pyx_t_5 >= PyTuple_GET_SIZE(__pyx_t_2)) break;
│ │ +          if (__pyx_t_6 >= PyTuple_GET_SIZE(__pyx_t_2)) break;
│ │            #if CYTHON_ASSUME_SAFE_MACROS && !CYTHON_AVOID_BORROWED_REFS
│ │ -          __pyx_t_3 = PyTuple_GET_ITEM(__pyx_t_2, __pyx_t_5); __Pyx_INCREF(__pyx_t_3); __pyx_t_5++; if (unlikely(0 < 0)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │ +          __pyx_t_3 = PyTuple_GET_ITEM(__pyx_t_2, __pyx_t_6); __Pyx_INCREF(__pyx_t_3); __pyx_t_6++; if (unlikely(0 < 0)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │            #else
│ │ -          __pyx_t_3 = PySequence_ITEM(__pyx_t_2, __pyx_t_5); __pyx_t_5++; if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │ +          __pyx_t_3 = PySequence_ITEM(__pyx_t_2, __pyx_t_6); __pyx_t_6++; if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1319, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_3);
│ │            #endif
│ │          }
│ │        } else {
│ │ -        __pyx_t_3 = __pyx_t_6(__pyx_t_2);
│ │ +        __pyx_t_3 = __pyx_t_7(__pyx_t_2);
│ │          if (unlikely(!__pyx_t_3)) {
│ │            PyObject* exc_type = PyErr_Occurred();
│ │            if (exc_type) {
│ │              if (likely(__Pyx_PyErr_GivenExceptionMatches(exc_type, PyExc_StopIteration))) PyErr_Clear();
│ │              else __PYX_ERR(0, 1319, __pyx_L1_error)
│ │            }
│ │            break;
│ │ @@ -20226,15 +19878,15 @@
│ │          /* "_yaml.pyx":1323
│ │   *                 if PyUnicode_CheckExact(handle):
│ │   *                     handle = PyUnicode_AsUTF8String(handle)
│ │   *                     cache.append(handle)             # <<<<<<<<<<<<<<
│ │   *                 if not PyString_CheckExact(handle):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   */
│ │ -        __pyx_t_7 = __Pyx_PyList_Append(__pyx_v_cache, __pyx_v_handle); if (unlikely(__pyx_t_7 == ((int)-1))) __PYX_ERR(0, 1323, __pyx_L1_error)
│ │ +        __pyx_t_8 = __Pyx_PyList_Append(__pyx_v_cache, __pyx_v_handle); if (unlikely(__pyx_t_8 == ((int)-1))) __PYX_ERR(0, 1323, __pyx_L1_error)
│ │  
│ │          /* "_yaml.pyx":1321
│ │   *             for handle in self.use_tags:
│ │   *                 prefix = self.use_tags[handle]
│ │   *                 if PyUnicode_CheckExact(handle):             # <<<<<<<<<<<<<<
│ │   *                     handle = PyUnicode_AsUTF8String(handle)
│ │   *                     cache.append(handle)
│ │ @@ -20264,15 +19916,15 @@
│ │            /* "_yaml.pyx":1326
│ │   *                 if not PyString_CheckExact(handle):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("tag handle must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"tag handle must be a string")
│ │   */
│ │ -          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__58, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1326, __pyx_L1_error)
│ │ +          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__26, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1326, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_3);
│ │            __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │            __PYX_ERR(0, 1326, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1325
│ │   *                     cache.append(handle)
│ │ @@ -20287,15 +19939,15 @@
│ │   *                         raise TypeError("tag handle must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"tag handle must be a string")             # <<<<<<<<<<<<<<
│ │   *                 tag_directives_end.handle = PyString_AS_STRING(handle)
│ │   *                 if PyUnicode_CheckExact(prefix):
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__59, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1328, __pyx_L1_error)
│ │ +          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__27, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1328, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_3);
│ │            __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │            __PYX_ERR(0, 1328, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1324
│ │ @@ -20341,15 +19993,15 @@
│ │          /* "_yaml.pyx":1332
│ │   *                 if PyUnicode_CheckExact(prefix):
│ │   *                     prefix = PyUnicode_AsUTF8String(prefix)
│ │   *                     cache.append(prefix)             # <<<<<<<<<<<<<<
│ │   *                 if not PyString_CheckExact(prefix):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   */
│ │ -        __pyx_t_7 = __Pyx_PyList_Append(__pyx_v_cache, __pyx_v_prefix); if (unlikely(__pyx_t_7 == ((int)-1))) __PYX_ERR(0, 1332, __pyx_L1_error)
│ │ +        __pyx_t_8 = __Pyx_PyList_Append(__pyx_v_cache, __pyx_v_prefix); if (unlikely(__pyx_t_8 == ((int)-1))) __PYX_ERR(0, 1332, __pyx_L1_error)
│ │  
│ │          /* "_yaml.pyx":1330
│ │   *                         raise TypeError(u"tag handle must be a string")
│ │   *                 tag_directives_end.handle = PyString_AS_STRING(handle)
│ │   *                 if PyUnicode_CheckExact(prefix):             # <<<<<<<<<<<<<<
│ │   *                     prefix = PyUnicode_AsUTF8String(prefix)
│ │   *                     cache.append(prefix)
│ │ @@ -20379,15 +20031,15 @@
│ │            /* "_yaml.pyx":1335
│ │   *                 if not PyString_CheckExact(prefix):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("tag prefix must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"tag prefix must be a string")
│ │   */
│ │ -          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__60, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1335, __pyx_L1_error)
│ │ +          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__28, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1335, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_3);
│ │            __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │            __PYX_ERR(0, 1335, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1334
│ │   *                     cache.append(prefix)
│ │ @@ -20402,15 +20054,15 @@
│ │   *                         raise TypeError("tag prefix must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"tag prefix must be a string")             # <<<<<<<<<<<<<<
│ │   *                 tag_directives_end.prefix = PyString_AS_STRING(prefix)
│ │   *                 tag_directives_end = tag_directives_end+1
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__61, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1337, __pyx_L1_error)
│ │ +          __pyx_t_3 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__29, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1337, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_3);
│ │            __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │            __PYX_ERR(0, 1337, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1333
│ │ @@ -20498,16 +20150,16 @@
│ │    /* "_yaml.pyx":1344
│ │   *                 self.document_start_implicit) == 0:
│ │   *             raise MemoryError
│ │   *         if yaml_emitter_emit(&self.emitter, &event) == 0:             # <<<<<<<<<<<<<<
│ │   *             error = self._emitter_error()
│ │   *             raise error
│ │   */
│ │ -  __pyx_t_4 = yaml_emitter_emit((&__pyx_v_self->emitter), (&__pyx_v_event)); if (unlikely(PyErr_Occurred())) __PYX_ERR(0, 1344, __pyx_L1_error)
│ │ -  __pyx_t_1 = ((__pyx_t_4 == 0) != 0);
│ │ +  __pyx_t_5 = yaml_emitter_emit((&__pyx_v_self->emitter), (&__pyx_v_event)); if (unlikely(PyErr_Occurred())) __PYX_ERR(0, 1344, __pyx_L1_error)
│ │ +  __pyx_t_1 = ((__pyx_t_5 == 0) != 0);
│ │    if (unlikely(__pyx_t_1)) {
│ │  
│ │      /* "_yaml.pyx":1345
│ │   *             raise MemoryError
│ │   *         if yaml_emitter_emit(&self.emitter, &event) == 0:
│ │   *             error = self._emitter_error()             # <<<<<<<<<<<<<<
│ │   *             raise error
│ │ @@ -20540,24 +20192,24 @@
│ │    /* "_yaml.pyx":1347
│ │   *             error = self._emitter_error()
│ │   *             raise error
│ │   *         self._anchor_node(node)             # <<<<<<<<<<<<<<
│ │   *         self._serialize_node(node, None, None)
│ │   *         yaml_document_end_event_initialize(&event, self.document_end_implicit)
│ │   */
│ │ -  __pyx_t_4 = ((struct __pyx_vtabstruct_5_yaml_CEmitter *)__pyx_v_self->__pyx_vtab)->_anchor_node(__pyx_v_self, __pyx_v_node); if (unlikely(__pyx_t_4 == ((int)0))) __PYX_ERR(0, 1347, __pyx_L1_error)
│ │ +  __pyx_t_5 = ((struct __pyx_vtabstruct_5_yaml_CEmitter *)__pyx_v_self->__pyx_vtab)->_anchor_node(__pyx_v_self, __pyx_v_node); if (unlikely(__pyx_t_5 == ((int)0))) __PYX_ERR(0, 1347, __pyx_L1_error)
│ │  
│ │    /* "_yaml.pyx":1348
│ │   *             raise error
│ │   *         self._anchor_node(node)
│ │   *         self._serialize_node(node, None, None)             # <<<<<<<<<<<<<<
│ │   *         yaml_document_end_event_initialize(&event, self.document_end_implicit)
│ │   *         if yaml_emitter_emit(&self.emitter, &event) == 0:
│ │   */
│ │ -  __pyx_t_4 = ((struct __pyx_vtabstruct_5_yaml_CEmitter *)__pyx_v_self->__pyx_vtab)->_serialize_node(__pyx_v_self, __pyx_v_node, Py_None, Py_None); if (unlikely(__pyx_t_4 == ((int)0))) __PYX_ERR(0, 1348, __pyx_L1_error)
│ │ +  __pyx_t_5 = ((struct __pyx_vtabstruct_5_yaml_CEmitter *)__pyx_v_self->__pyx_vtab)->_serialize_node(__pyx_v_self, __pyx_v_node, Py_None, Py_None); if (unlikely(__pyx_t_5 == ((int)0))) __PYX_ERR(0, 1348, __pyx_L1_error)
│ │  
│ │    /* "_yaml.pyx":1349
│ │   *         self._anchor_node(node)
│ │   *         self._serialize_node(node, None, None)
│ │   *         yaml_document_end_event_initialize(&event, self.document_end_implicit)             # <<<<<<<<<<<<<<
│ │   *         if yaml_emitter_emit(&self.emitter, &event) == 0:
│ │   *             error = self._emitter_error()
│ │ @@ -20567,16 +20219,16 @@
│ │    /* "_yaml.pyx":1350
│ │   *         self._serialize_node(node, None, None)
│ │   *         yaml_document_end_event_initialize(&event, self.document_end_implicit)
│ │   *         if yaml_emitter_emit(&self.emitter, &event) == 0:             # <<<<<<<<<<<<<<
│ │   *             error = self._emitter_error()
│ │   *             raise error
│ │   */
│ │ -  __pyx_t_4 = yaml_emitter_emit((&__pyx_v_self->emitter), (&__pyx_v_event)); if (unlikely(PyErr_Occurred())) __PYX_ERR(0, 1350, __pyx_L1_error)
│ │ -  __pyx_t_1 = ((__pyx_t_4 == 0) != 0);
│ │ +  __pyx_t_5 = yaml_emitter_emit((&__pyx_v_self->emitter), (&__pyx_v_event)); if (unlikely(PyErr_Occurred())) __PYX_ERR(0, 1350, __pyx_L1_error)
│ │ +  __pyx_t_1 = ((__pyx_t_5 == 0) != 0);
│ │    if (unlikely(__pyx_t_1)) {
│ │  
│ │      /* "_yaml.pyx":1351
│ │   *         yaml_document_end_event_initialize(&event, self.document_end_implicit)
│ │   *         if yaml_emitter_emit(&self.emitter, &event) == 0:
│ │   *             error = self._emitter_error()             # <<<<<<<<<<<<<<
│ │   *             raise error
│ │ @@ -20655,14 +20307,15 @@
│ │  
│ │    /* function exit code */
│ │    __pyx_r = Py_None; __Pyx_INCREF(Py_None);
│ │    goto __pyx_L0;
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_2);
│ │    __Pyx_XDECREF(__pyx_t_3);
│ │ +  __Pyx_XDECREF(__pyx_t_4);
│ │    __Pyx_AddTraceback("_yaml.CEmitter.serialize", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = NULL;
│ │    __pyx_L0:;
│ │    __Pyx_XDECREF(__pyx_v_cache);
│ │    __Pyx_XDECREF(__pyx_v_handle);
│ │    __Pyx_XDECREF(__pyx_v_prefix);
│ │    __Pyx_XDECREF(__pyx_v_error);
│ │ @@ -20792,15 +20445,15 @@
│ │      /* "_yaml.pyx":1365
│ │   *             self.anchors[node] = None
│ │   *             node_class = node.__class__
│ │   *             if node_class is SequenceNode:             # <<<<<<<<<<<<<<
│ │   *                 for item in node.value:
│ │   *                     self._anchor_node(item)
│ │   */
│ │ -    __pyx_t_4 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1365, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_4, __pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_4)) __PYX_ERR(0, 1365, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __pyx_t_1 = (__pyx_v_node_class == __pyx_t_4);
│ │      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │      __pyx_t_2 = (__pyx_t_1 != 0);
│ │      if (__pyx_t_2) {
│ │  
│ │        /* "_yaml.pyx":1366
│ │ @@ -20887,15 +20540,15 @@
│ │      /* "_yaml.pyx":1368
│ │   *                 for item in node.value:
│ │   *                     self._anchor_node(item)
│ │   *             elif node_class is MappingNode:             # <<<<<<<<<<<<<<
│ │   *                 for key, value in node.value:
│ │   *                     self._anchor_node(key)
│ │   */
│ │ -    __pyx_t_3 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingNode); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1368, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_3, __pyx_n_s_MappingNode); if (unlikely(!__pyx_t_3)) __PYX_ERR(0, 1368, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │      __pyx_t_2 = (__pyx_v_node_class == __pyx_t_3);
│ │      __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │      __pyx_t_1 = (__pyx_t_2 != 0);
│ │      if (__pyx_t_1) {
│ │  
│ │        /* "_yaml.pyx":1369
│ │ @@ -21206,15 +20859,15 @@
│ │          /* "_yaml.pyx":1394
│ │   *             if not PyString_CheckExact(anchor_object):
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │   *                     raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *                 else:
│ │   *                     raise TypeError(u"anchor must be a string")
│ │   */
│ │ -        __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__62, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1394, __pyx_L1_error)
│ │ +        __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__30, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1394, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_1);
│ │          __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │          __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │          __PYX_ERR(0, 1394, __pyx_L1_error)
│ │  
│ │          /* "_yaml.pyx":1393
│ │   *                 anchor_object = PyUnicode_AsUTF8String(anchor_object)
│ │ @@ -21229,15 +20882,15 @@
│ │   *                     raise TypeError("anchor must be a string")
│ │   *                 else:
│ │   *                     raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │   *             anchor = PyString_AS_STRING(anchor_object)
│ │   *         if node in self.serialized_nodes:
│ │   */
│ │        /*else*/ {
│ │ -        __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__63, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1396, __pyx_L1_error)
│ │ +        __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__31, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1396, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_1);
│ │          __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │          __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │          __PYX_ERR(0, 1396, __pyx_L1_error)
│ │        }
│ │  
│ │        /* "_yaml.pyx":1392
│ │ @@ -21439,15 +21092,15 @@
│ │      /* "_yaml.pyx":1408
│ │   *             self.serialized_nodes[node] = True
│ │   *             self.descend_resolver(parent, index)
│ │   *             if node_class is ScalarNode:             # <<<<<<<<<<<<<<
│ │   *                 plain_implicit = 0
│ │   *                 quoted_implicit = 0
│ │   */
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1408, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1408, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_2 = (__pyx_v_node_class == __pyx_t_1);
│ │      __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │      __pyx_t_3 = (__pyx_t_2 != 0);
│ │      if (__pyx_t_3) {
│ │  
│ │        /* "_yaml.pyx":1409
│ │ @@ -21485,15 +21138,15 @@
│ │   *                 tag_object = node.tag
│ │   *                 if self.resolve(ScalarNode, node.value, (True, False)) == tag_object:             # <<<<<<<<<<<<<<
│ │   *                     plain_implicit = 1
│ │   *                 if self.resolve(ScalarNode, node.value, (False, True)) == tag_object:
│ │   */
│ │        __pyx_t_5 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_resolve); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_5);
│ │ -      __pyx_t_7 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_7, __pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_7);
│ │        __pyx_t_6 = __Pyx_PyObject_GetAttrStr(__pyx_v_node, __pyx_n_s_value); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_6);
│ │        __pyx_t_8 = NULL;
│ │        __pyx_t_4 = 0;
│ │        if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_5))) {
│ │          __pyx_t_8 = PyMethod_GET_SELF(__pyx_t_5);
│ │ @@ -21503,25 +21156,25 @@
│ │            __Pyx_INCREF(function);
│ │            __Pyx_DECREF_SET(__pyx_t_5, function);
│ │            __pyx_t_4 = 1;
│ │          }
│ │        }
│ │        #if CYTHON_FAST_PYCALL
│ │        if (PyFunction_Check(__pyx_t_5)) {
│ │ -        PyObject *__pyx_temp[4] = {__pyx_t_8, __pyx_t_7, __pyx_t_6, __pyx_tuple__64};
│ │ +        PyObject *__pyx_temp[4] = {__pyx_t_8, __pyx_t_7, __pyx_t_6, __pyx_tuple__36};
│ │          __pyx_t_1 = __Pyx_PyFunction_FastCall(__pyx_t_5, __pyx_temp+1-__pyx_t_4, 3+__pyx_t_4); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │          __Pyx_XDECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │          __Pyx_GOTREF(__pyx_t_1);
│ │          __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │          __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │        } else
│ │        #endif
│ │        #if CYTHON_FAST_PYCCALL
│ │        if (__Pyx_PyFastCFunction_Check(__pyx_t_5)) {
│ │ -        PyObject *__pyx_temp[4] = {__pyx_t_8, __pyx_t_7, __pyx_t_6, __pyx_tuple__64};
│ │ +        PyObject *__pyx_temp[4] = {__pyx_t_8, __pyx_t_7, __pyx_t_6, __pyx_tuple__36};
│ │          __pyx_t_1 = __Pyx_PyCFunction_FastCall(__pyx_t_5, __pyx_temp+1-__pyx_t_4, 3+__pyx_t_4); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │          __Pyx_XDECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │          __Pyx_GOTREF(__pyx_t_1);
│ │          __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │          __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │        } else
│ │        #endif
│ │ @@ -21531,17 +21184,17 @@
│ │          if (__pyx_t_8) {
│ │            __Pyx_GIVEREF(__pyx_t_8); PyTuple_SET_ITEM(__pyx_t_9, 0, __pyx_t_8); __pyx_t_8 = NULL;
│ │          }
│ │          __Pyx_GIVEREF(__pyx_t_7);
│ │          PyTuple_SET_ITEM(__pyx_t_9, 0+__pyx_t_4, __pyx_t_7);
│ │          __Pyx_GIVEREF(__pyx_t_6);
│ │          PyTuple_SET_ITEM(__pyx_t_9, 1+__pyx_t_4, __pyx_t_6);
│ │ -        __Pyx_INCREF(__pyx_tuple__64);
│ │ -        __Pyx_GIVEREF(__pyx_tuple__64);
│ │ -        PyTuple_SET_ITEM(__pyx_t_9, 2+__pyx_t_4, __pyx_tuple__64);
│ │ +        __Pyx_INCREF(__pyx_tuple__36);
│ │ +        __Pyx_GIVEREF(__pyx_tuple__36);
│ │ +        PyTuple_SET_ITEM(__pyx_t_9, 2+__pyx_t_4, __pyx_tuple__36);
│ │          __pyx_t_7 = 0;
│ │          __pyx_t_6 = 0;
│ │          __pyx_t_1 = __Pyx_PyObject_Call(__pyx_t_5, __pyx_t_9, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_1);
│ │          __Pyx_DECREF(__pyx_t_9); __pyx_t_9 = 0;
│ │        }
│ │        __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ @@ -21574,15 +21227,15 @@
│ │   *                     plain_implicit = 1
│ │   *                 if self.resolve(ScalarNode, node.value, (False, True)) == tag_object:             # <<<<<<<<<<<<<<
│ │   *                     quoted_implicit = 1
│ │   *                 tag = NULL
│ │   */
│ │        __pyx_t_1 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_resolve); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_1);
│ │ -      __pyx_t_9 = __Pyx_GetModuleGlobalName(__pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_9)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_9, __pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_9)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_9);
│ │        __pyx_t_6 = __Pyx_PyObject_GetAttrStr(__pyx_v_node, __pyx_n_s_value); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_6);
│ │        __pyx_t_7 = NULL;
│ │        __pyx_t_4 = 0;
│ │        if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_1))) {
│ │          __pyx_t_7 = PyMethod_GET_SELF(__pyx_t_1);
│ │ @@ -21592,25 +21245,25 @@
│ │            __Pyx_INCREF(function);
│ │            __Pyx_DECREF_SET(__pyx_t_1, function);
│ │            __pyx_t_4 = 1;
│ │          }
│ │        }
│ │        #if CYTHON_FAST_PYCALL
│ │        if (PyFunction_Check(__pyx_t_1)) {
│ │ -        PyObject *__pyx_temp[4] = {__pyx_t_7, __pyx_t_9, __pyx_t_6, __pyx_tuple__65};
│ │ +        PyObject *__pyx_temp[4] = {__pyx_t_7, __pyx_t_9, __pyx_t_6, __pyx_tuple__37};
│ │          __pyx_t_5 = __Pyx_PyFunction_FastCall(__pyx_t_1, __pyx_temp+1-__pyx_t_4, 3+__pyx_t_4); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │          __Pyx_XDECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │          __Pyx_GOTREF(__pyx_t_5);
│ │          __Pyx_DECREF(__pyx_t_9); __pyx_t_9 = 0;
│ │          __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │        } else
│ │        #endif
│ │        #if CYTHON_FAST_PYCCALL
│ │        if (__Pyx_PyFastCFunction_Check(__pyx_t_1)) {
│ │ -        PyObject *__pyx_temp[4] = {__pyx_t_7, __pyx_t_9, __pyx_t_6, __pyx_tuple__65};
│ │ +        PyObject *__pyx_temp[4] = {__pyx_t_7, __pyx_t_9, __pyx_t_6, __pyx_tuple__37};
│ │          __pyx_t_5 = __Pyx_PyCFunction_FastCall(__pyx_t_1, __pyx_temp+1-__pyx_t_4, 3+__pyx_t_4); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │          __Pyx_XDECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │          __Pyx_GOTREF(__pyx_t_5);
│ │          __Pyx_DECREF(__pyx_t_9); __pyx_t_9 = 0;
│ │          __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │        } else
│ │        #endif
│ │ @@ -21620,17 +21273,17 @@
│ │          if (__pyx_t_7) {
│ │            __Pyx_GIVEREF(__pyx_t_7); PyTuple_SET_ITEM(__pyx_t_8, 0, __pyx_t_7); __pyx_t_7 = NULL;
│ │          }
│ │          __Pyx_GIVEREF(__pyx_t_9);
│ │          PyTuple_SET_ITEM(__pyx_t_8, 0+__pyx_t_4, __pyx_t_9);
│ │          __Pyx_GIVEREF(__pyx_t_6);
│ │          PyTuple_SET_ITEM(__pyx_t_8, 1+__pyx_t_4, __pyx_t_6);
│ │ -        __Pyx_INCREF(__pyx_tuple__65);
│ │ -        __Pyx_GIVEREF(__pyx_tuple__65);
│ │ -        PyTuple_SET_ITEM(__pyx_t_8, 2+__pyx_t_4, __pyx_tuple__65);
│ │ +        __Pyx_INCREF(__pyx_tuple__37);
│ │ +        __Pyx_GIVEREF(__pyx_tuple__37);
│ │ +        PyTuple_SET_ITEM(__pyx_t_8, 2+__pyx_t_4, __pyx_tuple__37);
│ │          __pyx_t_9 = 0;
│ │          __pyx_t_6 = 0;
│ │          __pyx_t_5 = __Pyx_PyObject_Call(__pyx_t_1, __pyx_t_8, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │          __Pyx_GOTREF(__pyx_t_5);
│ │          __Pyx_DECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │        }
│ │        __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │ @@ -21732,15 +21385,15 @@
│ │              /* "_yaml.pyx":1422
│ │   *                     if not PyString_CheckExact(tag_object):
│ │   *                         if PY_MAJOR_VERSION < 3:
│ │   *                             raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                         else:
│ │   *                             raise TypeError(u"tag must be a string")
│ │   */
│ │ -            __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__66, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1422, __pyx_L1_error)
│ │ +            __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__32, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1422, __pyx_L1_error)
│ │              __Pyx_GOTREF(__pyx_t_1);
│ │              __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │              __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │              __PYX_ERR(0, 1422, __pyx_L1_error)
│ │  
│ │              /* "_yaml.pyx":1421
│ │   *                         tag_object = PyUnicode_AsUTF8String(tag_object)
│ │ @@ -21755,15 +21408,15 @@
│ │   *                             raise TypeError("tag must be a string")
│ │   *                         else:
│ │   *                             raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                     tag = PyString_AS_STRING(tag_object)
│ │   *                 value_object = node.value
│ │   */
│ │            /*else*/ {
│ │ -            __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__67, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1424, __pyx_L1_error)
│ │ +            __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__33, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1424, __pyx_L1_error)
│ │              __Pyx_GOTREF(__pyx_t_1);
│ │              __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │              __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │              __PYX_ERR(0, 1424, __pyx_L1_error)
│ │            }
│ │  
│ │            /* "_yaml.pyx":1420
│ │ @@ -21859,15 +21512,15 @@
│ │            /* "_yaml.pyx":1431
│ │   *                 if not PyString_CheckExact(value_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("value must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"value must be a string")
│ │   */
│ │ -          __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__68, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1431, __pyx_L1_error)
│ │ +          __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__34, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1431, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_1);
│ │            __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │            __PYX_ERR(0, 1431, __pyx_L1_error)
│ │  
│ │            /* "_yaml.pyx":1430
│ │   *                     value_object = PyUnicode_AsUTF8String(value_object)
│ │ @@ -21882,15 +21535,15 @@
│ │   *                         raise TypeError("value must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"value must be a string")             # <<<<<<<<<<<<<<
│ │   *                 value = PyString_AS_STRING(value_object)
│ │   *                 length = PyString_GET_SIZE(value_object)
│ │   */
│ │          /*else*/ {
│ │ -          __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__69, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1433, __pyx_L1_error)
│ │ +          __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__35, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1433, __pyx_L1_error)
│ │            __Pyx_GOTREF(__pyx_t_1);
│ │            __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │            __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │            __PYX_ERR(0, 1433, __pyx_L1_error)
│ │          }
│ │  
│ │          /* "_yaml.pyx":1429
│ │ @@ -22180,15 +21833,15 @@
│ │      /* "_yaml.pyx":1452
│ │   *                     error = self._emitter_error()
│ │   *                     raise error
│ │   *             elif node_class is SequenceNode:             # <<<<<<<<<<<<<<
│ │   *                 implicit = 0
│ │   *                 tag_object = node.tag
│ │   */
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1452, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1452, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_2 = (__pyx_v_node_class == __pyx_t_1);
│ │      __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │      __pyx_t_3 = (__pyx_t_2 != 0);
│ │      if (__pyx_t_3) {
│ │  
│ │        /* "_yaml.pyx":1453
│ │ @@ -22217,15 +21870,15 @@
│ │   *                 tag_object = node.tag
│ │   *                 if self.resolve(SequenceNode, node.value, True) == tag_object:             # <<<<<<<<<<<<<<
│ │   *                     implicit = 1
│ │   *                 tag = NULL
│ │   */
│ │        __pyx_t_5 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_resolve); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1455, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_5);
│ │ -      __pyx_t_8 = __Pyx_GetModuleGlobalName(__pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 1455, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_8, __pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_8)) __PYX_ERR(0, 1455, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_8);
│ │        __pyx_t_6 = __Pyx_PyObject_GetAttrStr(__pyx_v_node, __pyx_n_s_value); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 1455, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_6);
│ │        __pyx_t_9 = NULL;
│ │        __pyx_t_4 = 0;
│ │        if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_5))) {
│ │          __pyx_t_9 = PyMethod_GET_SELF(__pyx_t_5);
│ │ @@ -22375,15 +22028,15 @@
│ │              /* "_yaml.pyx":1463
│ │   *                     if not PyString_CheckExact(tag_object):
│ │   *                         if PY_MAJOR_VERSION < 3:
│ │   *                             raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                         else:
│ │   *                             raise TypeError(u"tag must be a string")
│ │   */
│ │ -            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__70, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1463, __pyx_L1_error)
│ │ +            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__32, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1463, __pyx_L1_error)
│ │              __Pyx_GOTREF(__pyx_t_5);
│ │              __Pyx_Raise(__pyx_t_5, 0, 0, 0);
│ │              __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │              __PYX_ERR(0, 1463, __pyx_L1_error)
│ │  
│ │              /* "_yaml.pyx":1462
│ │   *                         tag_object = PyUnicode_AsUTF8String(tag_object)
│ │ @@ -22398,15 +22051,15 @@
│ │   *                             raise TypeError("tag must be a string")
│ │   *                         else:
│ │   *                             raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                     tag = PyString_AS_STRING(tag_object)
│ │   *                 sequence_style = YAML_BLOCK_SEQUENCE_STYLE
│ │   */
│ │            /*else*/ {
│ │ -            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__71, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1465, __pyx_L1_error)
│ │ +            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__33, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1465, __pyx_L1_error)
│ │              __Pyx_GOTREF(__pyx_t_5);
│ │              __Pyx_Raise(__pyx_t_5, 0, 0, 0);
│ │              __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │              __PYX_ERR(0, 1465, __pyx_L1_error)
│ │            }
│ │  
│ │            /* "_yaml.pyx":1461
│ │ @@ -22710,15 +22363,15 @@
│ │      /* "_yaml.pyx":1484
│ │   *                     error = self._emitter_error()
│ │   *                     raise error
│ │   *             elif node_class is MappingNode:             # <<<<<<<<<<<<<<
│ │   *                 implicit = 0
│ │   *                 tag_object = node.tag
│ │   */
│ │ -    __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1484, __pyx_L1_error)
│ │ +    __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_MappingNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1484, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __pyx_t_2 = (__pyx_v_node_class == __pyx_t_1);
│ │      __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │      __pyx_t_3 = (__pyx_t_2 != 0);
│ │      if (__pyx_t_3) {
│ │  
│ │        /* "_yaml.pyx":1485
│ │ @@ -22747,15 +22400,15 @@
│ │   *                 tag_object = node.tag
│ │   *                 if self.resolve(MappingNode, node.value, True) == tag_object:             # <<<<<<<<<<<<<<
│ │   *                     implicit = 1
│ │   *                 tag = NULL
│ │   */
│ │        __pyx_t_5 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v_self), __pyx_n_s_resolve); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1487, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_5);
│ │ -      __pyx_t_7 = __Pyx_GetModuleGlobalName(__pyx_n_s_MappingNode); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 1487, __pyx_L1_error)
│ │ +      __Pyx_GetModuleGlobalName(__pyx_t_7, __pyx_n_s_MappingNode); if (unlikely(!__pyx_t_7)) __PYX_ERR(0, 1487, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_7);
│ │        __pyx_t_6 = __Pyx_PyObject_GetAttrStr(__pyx_v_node, __pyx_n_s_value); if (unlikely(!__pyx_t_6)) __PYX_ERR(0, 1487, __pyx_L1_error)
│ │        __Pyx_GOTREF(__pyx_t_6);
│ │        __pyx_t_8 = NULL;
│ │        __pyx_t_4 = 0;
│ │        if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_5))) {
│ │          __pyx_t_8 = PyMethod_GET_SELF(__pyx_t_5);
│ │ @@ -22905,15 +22558,15 @@
│ │              /* "_yaml.pyx":1495
│ │   *                     if not PyString_CheckExact(tag_object):
│ │   *                         if PY_MAJOR_VERSION < 3:
│ │   *                             raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                         else:
│ │   *                             raise TypeError(u"tag must be a string")
│ │   */
│ │ -            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__72, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1495, __pyx_L1_error)
│ │ +            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__32, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1495, __pyx_L1_error)
│ │              __Pyx_GOTREF(__pyx_t_5);
│ │              __Pyx_Raise(__pyx_t_5, 0, 0, 0);
│ │              __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │              __PYX_ERR(0, 1495, __pyx_L1_error)
│ │  
│ │              /* "_yaml.pyx":1494
│ │   *                         tag_object = PyUnicode_AsUTF8String(tag_object)
│ │ @@ -22928,15 +22581,15 @@
│ │   *                             raise TypeError("tag must be a string")
│ │   *                         else:
│ │   *                             raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                     tag = PyString_AS_STRING(tag_object)
│ │   *                 mapping_style = YAML_BLOCK_MAPPING_STYLE
│ │   */
│ │            /*else*/ {
│ │ -            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__73, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1497, __pyx_L1_error)
│ │ +            __pyx_t_5 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__33, NULL); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1497, __pyx_L1_error)
│ │              __Pyx_GOTREF(__pyx_t_5);
│ │              __Pyx_Raise(__pyx_t_5, 0, 0, 0);
│ │              __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │              __PYX_ERR(0, 1497, __pyx_L1_error)
│ │            }
│ │  
│ │            /* "_yaml.pyx":1493
│ │ @@ -23288,20 +22941,17 @@
│ │        if (likely(__pyx_t_6)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_5);
│ │          __Pyx_INCREF(__pyx_t_6);
│ │          __Pyx_INCREF(function);
│ │          __Pyx_DECREF_SET(__pyx_t_5, function);
│ │        }
│ │      }
│ │ -    if (__pyx_t_6) {
│ │ -      __pyx_t_1 = __Pyx_PyObject_CallOneArg(__pyx_t_5, __pyx_t_6); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1515, __pyx_L1_error)
│ │ -      __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ -    } else {
│ │ -      __pyx_t_1 = __Pyx_PyObject_CallNoArg(__pyx_t_5); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1515, __pyx_L1_error)
│ │ -    }
│ │ +    __pyx_t_1 = (__pyx_t_6) ? __Pyx_PyObject_CallOneArg(__pyx_t_5, __pyx_t_6) : __Pyx_PyObject_CallNoArg(__pyx_t_5);
│ │ +    __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ +    if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1515, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_1);
│ │      __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │      __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    }
│ │    __pyx_L7:;
│ │  
│ │    /* "_yaml.pyx":1516
│ │ @@ -23373,15 +23023,15 @@
│ │  
│ │    /* "(tree fragment)":2
│ │   * def __reduce_cython__(self):
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")             # <<<<<<<<<<<<<<
│ │   * def __setstate_cython__(self, __pyx_state):
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")
│ │   */
│ │ -  __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__74, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 2, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__38, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 2, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __PYX_ERR(1, 2, __pyx_L1_error)
│ │  
│ │    /* "(tree fragment)":1
│ │   * def __reduce_cython__(self):             # <<<<<<<<<<<<<<
│ │ @@ -23426,15 +23076,15 @@
│ │    __Pyx_RefNannySetupContext("__setstate_cython__", 0);
│ │  
│ │    /* "(tree fragment)":4
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")
│ │   * def __setstate_cython__(self, __pyx_state):
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")             # <<<<<<<<<<<<<<
│ │   */
│ │ -  __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__75, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_PyObject_Call(__pyx_builtin_TypeError, __pyx_tuple__39, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_Raise(__pyx_t_1, 0, 0, 0);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __PYX_ERR(1, 4, __pyx_L1_error)
│ │  
│ │    /* "(tree fragment)":3
│ │   * def __reduce_cython__(self):
│ │ @@ -23466,15 +23116,14 @@
│ │    PyObject *__pyx_v_value = NULL;
│ │    int __pyx_r;
│ │    __Pyx_RefNannyDeclarations
│ │    PyObject *__pyx_t_1 = NULL;
│ │    int __pyx_t_2;
│ │    PyObject *__pyx_t_3 = NULL;
│ │    PyObject *__pyx_t_4 = NULL;
│ │ -  PyObject *__pyx_t_5 = NULL;
│ │    __Pyx_RefNannySetupContext("output_handler", 0);
│ │  
│ │    /* "_yaml.pyx":1520
│ │   * cdef int output_handler(void *data, char *buffer, size_t size) except 0:
│ │   *     cdef CEmitter emitter
│ │   *     emitter = <CEmitter>data             # <<<<<<<<<<<<<<
│ │   *     if emitter.dump_unicode == 0:
│ │ @@ -23547,46 +23196,18 @@
│ │      if (likely(__pyx_t_4)) {
│ │        PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_3);
│ │        __Pyx_INCREF(__pyx_t_4);
│ │        __Pyx_INCREF(function);
│ │        __Pyx_DECREF_SET(__pyx_t_3, function);
│ │      }
│ │    }
│ │ -  if (!__pyx_t_4) {
│ │ -    __pyx_t_1 = __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_v_value); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1525, __pyx_L1_error)
│ │ -    __Pyx_GOTREF(__pyx_t_1);
│ │ -  } else {
│ │ -    #if CYTHON_FAST_PYCALL
│ │ -    if (PyFunction_Check(__pyx_t_3)) {
│ │ -      PyObject *__pyx_temp[2] = {__pyx_t_4, __pyx_v_value};
│ │ -      __pyx_t_1 = __Pyx_PyFunction_FastCall(__pyx_t_3, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1525, __pyx_L1_error)
│ │ -      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -      __Pyx_GOTREF(__pyx_t_1);
│ │ -    } else
│ │ -    #endif
│ │ -    #if CYTHON_FAST_PYCCALL
│ │ -    if (__Pyx_PyFastCFunction_Check(__pyx_t_3)) {
│ │ -      PyObject *__pyx_temp[2] = {__pyx_t_4, __pyx_v_value};
│ │ -      __pyx_t_1 = __Pyx_PyCFunction_FastCall(__pyx_t_3, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1525, __pyx_L1_error)
│ │ -      __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -      __Pyx_GOTREF(__pyx_t_1);
│ │ -    } else
│ │ -    #endif
│ │ -    {
│ │ -      __pyx_t_5 = PyTuple_New(1+1); if (unlikely(!__pyx_t_5)) __PYX_ERR(0, 1525, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_5);
│ │ -      __Pyx_GIVEREF(__pyx_t_4); PyTuple_SET_ITEM(__pyx_t_5, 0, __pyx_t_4); __pyx_t_4 = NULL;
│ │ -      __Pyx_INCREF(__pyx_v_value);
│ │ -      __Pyx_GIVEREF(__pyx_v_value);
│ │ -      PyTuple_SET_ITEM(__pyx_t_5, 0+1, __pyx_v_value);
│ │ -      __pyx_t_1 = __Pyx_PyObject_Call(__pyx_t_3, __pyx_t_5, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1525, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_1);
│ │ -      __Pyx_DECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -    }
│ │ -  }
│ │ +  __pyx_t_1 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_3, __pyx_t_4, __pyx_v_value) : __Pyx_PyObject_CallOneArg(__pyx_t_3, __pyx_v_value);
│ │ +  __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +  if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 1525, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │  
│ │    /* "_yaml.pyx":1526
│ │   *         value = PyUnicode_DecodeUTF8(buffer, size, 'strict')
│ │   *     emitter.stream.write(value)
│ │   *     return 1             # <<<<<<<<<<<<<<
│ │ @@ -23604,33 +23225,32 @@
│ │   */
│ │  
│ │    /* function exit code */
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_1);
│ │    __Pyx_XDECREF(__pyx_t_3);
│ │    __Pyx_XDECREF(__pyx_t_4);
│ │ -  __Pyx_XDECREF(__pyx_t_5);
│ │    __Pyx_AddTraceback("_yaml.output_handler", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = 0;
│ │    __pyx_L0:;
│ │    __Pyx_XDECREF((PyObject *)__pyx_v_emitter);
│ │    __Pyx_XDECREF(__pyx_v_value);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │  }
│ │  
│ │  /* "(tree fragment)":1
│ │   * def __pyx_unpickle_Mark(__pyx_type, long __pyx_checksum, __pyx_state):             # <<<<<<<<<<<<<<
│ │ - *     if __pyx_checksum != 0x3fa45b6:
│ │ - *         from pickle import PickleError as __pyx_PickleError
│ │ + *     cdef object __pyx_PickleError
│ │ + *     cdef object __pyx_result
│ │   */
│ │  
│ │  /* Python wrapper */
│ │  static PyObject *__pyx_pw_5_yaml_5__pyx_unpickle_Mark(PyObject *__pyx_self, PyObject *__pyx_args, PyObject *__pyx_kwds); /*proto*/
│ │ -static PyMethodDef __pyx_mdef_5_yaml_5__pyx_unpickle_Mark = {"__pyx_unpickle_Mark", (PyCFunction)__pyx_pw_5_yaml_5__pyx_unpickle_Mark, METH_VARARGS|METH_KEYWORDS, 0};
│ │ +static PyMethodDef __pyx_mdef_5_yaml_5__pyx_unpickle_Mark = {"__pyx_unpickle_Mark", (PyCFunction)(void*)(PyCFunctionWithKeywords)__pyx_pw_5_yaml_5__pyx_unpickle_Mark, METH_VARARGS|METH_KEYWORDS, 0};
│ │  static PyObject *__pyx_pw_5_yaml_5__pyx_unpickle_Mark(PyObject *__pyx_self, PyObject *__pyx_args, PyObject *__pyx_kwds) {
│ │    PyObject *__pyx_v___pyx_type = 0;
│ │    long __pyx_v___pyx_checksum;
│ │    PyObject *__pyx_v___pyx_state = 0;
│ │    PyObject *__pyx_r = 0;
│ │    __Pyx_RefNannyDeclarations
│ │    __Pyx_RefNannySetupContext("__pyx_unpickle_Mark (wrapper)", 0);
│ │ @@ -23694,252 +23314,194 @@
│ │  
│ │    /* function exit code */
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │  }
│ │  
│ │  static PyObject *__pyx_pf_5_yaml_4__pyx_unpickle_Mark(CYTHON_UNUSED PyObject *__pyx_self, PyObject *__pyx_v___pyx_type, long __pyx_v___pyx_checksum, PyObject *__pyx_v___pyx_state) {
│ │ -  PyObject *__pyx_v___pyx_PickleError = NULL;
│ │ -  PyObject *__pyx_v___pyx_result = NULL;
│ │ +  PyObject *__pyx_v___pyx_PickleError = 0;
│ │ +  PyObject *__pyx_v___pyx_result = 0;
│ │    PyObject *__pyx_r = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    int __pyx_t_1;
│ │    PyObject *__pyx_t_2 = NULL;
│ │    PyObject *__pyx_t_3 = NULL;
│ │    PyObject *__pyx_t_4 = NULL;
│ │    PyObject *__pyx_t_5 = NULL;
│ │ -  PyObject *__pyx_t_6 = NULL;
│ │ -  int __pyx_t_7;
│ │ +  int __pyx_t_6;
│ │    __Pyx_RefNannySetupContext("__pyx_unpickle_Mark", 0);
│ │  
│ │ -  /* "(tree fragment)":2
│ │ - * def __pyx_unpickle_Mark(__pyx_type, long __pyx_checksum, __pyx_state):
│ │ +  /* "(tree fragment)":4
│ │ + *     cdef object __pyx_PickleError
│ │ + *     cdef object __pyx_result
│ │   *     if __pyx_checksum != 0x3fa45b6:             # <<<<<<<<<<<<<<
│ │   *         from pickle import PickleError as __pyx_PickleError
│ │   *         raise __pyx_PickleError("Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))" % __pyx_checksum)
│ │   */
│ │    __pyx_t_1 = ((__pyx_v___pyx_checksum != 0x3fa45b6) != 0);
│ │    if (__pyx_t_1) {
│ │  
│ │ -    /* "(tree fragment)":3
│ │ - * def __pyx_unpickle_Mark(__pyx_type, long __pyx_checksum, __pyx_state):
│ │ +    /* "(tree fragment)":5
│ │ + *     cdef object __pyx_result
│ │   *     if __pyx_checksum != 0x3fa45b6:
│ │   *         from pickle import PickleError as __pyx_PickleError             # <<<<<<<<<<<<<<
│ │   *         raise __pyx_PickleError("Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))" % __pyx_checksum)
│ │   *     __pyx_result = Mark.__new__(__pyx_type)
│ │   */
│ │ -    __pyx_t_2 = PyList_New(1); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 3, __pyx_L1_error)
│ │ +    __pyx_t_2 = PyList_New(1); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │      __Pyx_INCREF(__pyx_n_s_PickleError);
│ │      __Pyx_GIVEREF(__pyx_n_s_PickleError);
│ │      PyList_SET_ITEM(__pyx_t_2, 0, __pyx_n_s_PickleError);
│ │ -    __pyx_t_3 = __Pyx_Import(__pyx_n_s_pickle, __pyx_t_2, -1); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 3, __pyx_L1_error)
│ │ +    __pyx_t_3 = __Pyx_Import(__pyx_n_s_pickle, __pyx_t_2, -1); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ -    __pyx_t_2 = __Pyx_ImportFrom(__pyx_t_3, __pyx_n_s_PickleError); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 3, __pyx_L1_error)
│ │ +    __pyx_t_2 = __Pyx_ImportFrom(__pyx_t_3, __pyx_n_s_PickleError); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │      __Pyx_INCREF(__pyx_t_2);
│ │      __pyx_v___pyx_PickleError = __pyx_t_2;
│ │      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │      __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │  
│ │ -    /* "(tree fragment)":4
│ │ +    /* "(tree fragment)":6
│ │   *     if __pyx_checksum != 0x3fa45b6:
│ │   *         from pickle import PickleError as __pyx_PickleError
│ │   *         raise __pyx_PickleError("Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))" % __pyx_checksum)             # <<<<<<<<<<<<<<
│ │   *     __pyx_result = Mark.__new__(__pyx_type)
│ │   *     if __pyx_state is not None:
│ │   */
│ │ -    __pyx_t_2 = __Pyx_PyInt_From_long(__pyx_v___pyx_checksum); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ +    __pyx_t_2 = __Pyx_PyInt_From_long(__pyx_v___pyx_checksum); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 6, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_2);
│ │ -    __pyx_t_4 = __Pyx_PyString_Format(__pyx_kp_s_Incompatible_checksums_s_vs_0x3f, __pyx_t_2); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ +    __pyx_t_4 = __Pyx_PyString_Format(__pyx_kp_s_Incompatible_checksums_s_vs_0x3f, __pyx_t_2); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 6, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_4);
│ │      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │      __Pyx_INCREF(__pyx_v___pyx_PickleError);
│ │      __pyx_t_2 = __pyx_v___pyx_PickleError; __pyx_t_5 = NULL;
│ │      if (CYTHON_UNPACK_METHODS && unlikely(PyMethod_Check(__pyx_t_2))) {
│ │        __pyx_t_5 = PyMethod_GET_SELF(__pyx_t_2);
│ │        if (likely(__pyx_t_5)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_2);
│ │          __Pyx_INCREF(__pyx_t_5);
│ │          __Pyx_INCREF(function);
│ │          __Pyx_DECREF_SET(__pyx_t_2, function);
│ │        }
│ │      }
│ │ -    if (!__pyx_t_5) {
│ │ -      __pyx_t_3 = __Pyx_PyObject_CallOneArg(__pyx_t_2, __pyx_t_4); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ -      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -      __Pyx_GOTREF(__pyx_t_3);
│ │ -    } else {
│ │ -      #if CYTHON_FAST_PYCALL
│ │ -      if (PyFunction_Check(__pyx_t_2)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_5, __pyx_t_4};
│ │ -        __pyx_t_3 = __Pyx_PyFunction_FastCall(__pyx_t_2, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_3);
│ │ -        __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -      } else
│ │ -      #endif
│ │ -      #if CYTHON_FAST_PYCCALL
│ │ -      if (__Pyx_PyFastCFunction_Check(__pyx_t_2)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_5, __pyx_t_4};
│ │ -        __pyx_t_3 = __Pyx_PyCFunction_FastCall(__pyx_t_2, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_3);
│ │ -        __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -      } else
│ │ -      #endif
│ │ -      {
│ │ -        __pyx_t_6 = PyTuple_New(1+1); if (unlikely(!__pyx_t_6)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_6);
│ │ -        __Pyx_GIVEREF(__pyx_t_5); PyTuple_SET_ITEM(__pyx_t_6, 0, __pyx_t_5); __pyx_t_5 = NULL;
│ │ -        __Pyx_GIVEREF(__pyx_t_4);
│ │ -        PyTuple_SET_ITEM(__pyx_t_6, 0+1, __pyx_t_4);
│ │ -        __pyx_t_4 = 0;
│ │ -        __pyx_t_3 = __Pyx_PyObject_Call(__pyx_t_2, __pyx_t_6, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_3);
│ │ -        __Pyx_DECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ -      }
│ │ -    }
│ │ +    __pyx_t_3 = (__pyx_t_5) ? __Pyx_PyObject_Call2Args(__pyx_t_2, __pyx_t_5, __pyx_t_4) : __Pyx_PyObject_CallOneArg(__pyx_t_2, __pyx_t_4);
│ │ +    __Pyx_XDECREF(__pyx_t_5); __pyx_t_5 = 0;
│ │ +    __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +    if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 6, __pyx_L1_error)
│ │ +    __Pyx_GOTREF(__pyx_t_3);
│ │      __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │      __Pyx_Raise(__pyx_t_3, 0, 0, 0);
│ │      __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │ -    __PYX_ERR(1, 4, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 6, __pyx_L1_error)
│ │  
│ │ -    /* "(tree fragment)":2
│ │ - * def __pyx_unpickle_Mark(__pyx_type, long __pyx_checksum, __pyx_state):
│ │ +    /* "(tree fragment)":4
│ │ + *     cdef object __pyx_PickleError
│ │ + *     cdef object __pyx_result
│ │   *     if __pyx_checksum != 0x3fa45b6:             # <<<<<<<<<<<<<<
│ │   *         from pickle import PickleError as __pyx_PickleError
│ │   *         raise __pyx_PickleError("Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))" % __pyx_checksum)
│ │   */
│ │    }
│ │  
│ │ -  /* "(tree fragment)":5
│ │ +  /* "(tree fragment)":7
│ │   *         from pickle import PickleError as __pyx_PickleError
│ │   *         raise __pyx_PickleError("Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))" % __pyx_checksum)
│ │   *     __pyx_result = Mark.__new__(__pyx_type)             # <<<<<<<<<<<<<<
│ │   *     if __pyx_state is not None:
│ │   *         __pyx_unpickle_Mark__set_state(<Mark> __pyx_result, __pyx_state)
│ │   */
│ │ -  __pyx_t_2 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_ptype_5_yaml_Mark), __pyx_n_s_new); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │ +  __pyx_t_2 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_ptype_5_yaml_Mark), __pyx_n_s_new); if (unlikely(!__pyx_t_2)) __PYX_ERR(1, 7, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │ -  __pyx_t_6 = NULL;
│ │ +  __pyx_t_4 = NULL;
│ │    if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_2))) {
│ │ -    __pyx_t_6 = PyMethod_GET_SELF(__pyx_t_2);
│ │ -    if (likely(__pyx_t_6)) {
│ │ +    __pyx_t_4 = PyMethod_GET_SELF(__pyx_t_2);
│ │ +    if (likely(__pyx_t_4)) {
│ │        PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_2);
│ │ -      __Pyx_INCREF(__pyx_t_6);
│ │ +      __Pyx_INCREF(__pyx_t_4);
│ │        __Pyx_INCREF(function);
│ │        __Pyx_DECREF_SET(__pyx_t_2, function);
│ │      }
│ │    }
│ │ -  if (!__pyx_t_6) {
│ │ -    __pyx_t_3 = __Pyx_PyObject_CallOneArg(__pyx_t_2, __pyx_v___pyx_type); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │ -    __Pyx_GOTREF(__pyx_t_3);
│ │ -  } else {
│ │ -    #if CYTHON_FAST_PYCALL
│ │ -    if (PyFunction_Check(__pyx_t_2)) {
│ │ -      PyObject *__pyx_temp[2] = {__pyx_t_6, __pyx_v___pyx_type};
│ │ -      __pyx_t_3 = __Pyx_PyFunction_FastCall(__pyx_t_2, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │ -      __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ -      __Pyx_GOTREF(__pyx_t_3);
│ │ -    } else
│ │ -    #endif
│ │ -    #if CYTHON_FAST_PYCCALL
│ │ -    if (__Pyx_PyFastCFunction_Check(__pyx_t_2)) {
│ │ -      PyObject *__pyx_temp[2] = {__pyx_t_6, __pyx_v___pyx_type};
│ │ -      __pyx_t_3 = __Pyx_PyCFunction_FastCall(__pyx_t_2, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │ -      __Pyx_XDECREF(__pyx_t_6); __pyx_t_6 = 0;
│ │ -      __Pyx_GOTREF(__pyx_t_3);
│ │ -    } else
│ │ -    #endif
│ │ -    {
│ │ -      __pyx_t_4 = PyTuple_New(1+1); if (unlikely(!__pyx_t_4)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_4);
│ │ -      __Pyx_GIVEREF(__pyx_t_6); PyTuple_SET_ITEM(__pyx_t_4, 0, __pyx_t_6); __pyx_t_6 = NULL;
│ │ -      __Pyx_INCREF(__pyx_v___pyx_type);
│ │ -      __Pyx_GIVEREF(__pyx_v___pyx_type);
│ │ -      PyTuple_SET_ITEM(__pyx_t_4, 0+1, __pyx_v___pyx_type);
│ │ -      __pyx_t_3 = __Pyx_PyObject_Call(__pyx_t_2, __pyx_t_4, NULL); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 5, __pyx_L1_error)
│ │ -      __Pyx_GOTREF(__pyx_t_3);
│ │ -      __Pyx_DECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ -    }
│ │ -  }
│ │ +  __pyx_t_3 = (__pyx_t_4) ? __Pyx_PyObject_Call2Args(__pyx_t_2, __pyx_t_4, __pyx_v___pyx_type) : __Pyx_PyObject_CallOneArg(__pyx_t_2, __pyx_v___pyx_type);
│ │ +  __Pyx_XDECREF(__pyx_t_4); __pyx_t_4 = 0;
│ │ +  if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 7, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_t_3);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │    __pyx_v___pyx_result = __pyx_t_3;
│ │    __pyx_t_3 = 0;
│ │  
│ │ -  /* "(tree fragment)":6
│ │ +  /* "(tree fragment)":8
│ │   *         raise __pyx_PickleError("Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))" % __pyx_checksum)
│ │   *     __pyx_result = Mark.__new__(__pyx_type)
│ │   *     if __pyx_state is not None:             # <<<<<<<<<<<<<<
│ │   *         __pyx_unpickle_Mark__set_state(<Mark> __pyx_result, __pyx_state)
│ │   *     return __pyx_result
│ │   */
│ │    __pyx_t_1 = (__pyx_v___pyx_state != Py_None);
│ │ -  __pyx_t_7 = (__pyx_t_1 != 0);
│ │ -  if (__pyx_t_7) {
│ │ +  __pyx_t_6 = (__pyx_t_1 != 0);
│ │ +  if (__pyx_t_6) {
│ │  
│ │ -    /* "(tree fragment)":7
│ │ +    /* "(tree fragment)":9
│ │   *     __pyx_result = Mark.__new__(__pyx_type)
│ │   *     if __pyx_state is not None:
│ │   *         __pyx_unpickle_Mark__set_state(<Mark> __pyx_result, __pyx_state)             # <<<<<<<<<<<<<<
│ │   *     return __pyx_result
│ │   * cdef __pyx_unpickle_Mark__set_state(Mark __pyx_result, tuple __pyx_state):
│ │   */
│ │ -    if (!(likely(PyTuple_CheckExact(__pyx_v___pyx_state))||((__pyx_v___pyx_state) == Py_None)||(PyErr_Format(PyExc_TypeError, "Expected %.16s, got %.200s", "tuple", Py_TYPE(__pyx_v___pyx_state)->tp_name), 0))) __PYX_ERR(1, 7, __pyx_L1_error)
│ │ -    __pyx_t_3 = __pyx_f_5_yaml___pyx_unpickle_Mark__set_state(((struct __pyx_obj_5_yaml_Mark *)__pyx_v___pyx_result), ((PyObject*)__pyx_v___pyx_state)); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 7, __pyx_L1_error)
│ │ +    if (!(likely(PyTuple_CheckExact(__pyx_v___pyx_state))||((__pyx_v___pyx_state) == Py_None)||(PyErr_Format(PyExc_TypeError, "Expected %.16s, got %.200s", "tuple", Py_TYPE(__pyx_v___pyx_state)->tp_name), 0))) __PYX_ERR(1, 9, __pyx_L1_error)
│ │ +    __pyx_t_3 = __pyx_f_5_yaml___pyx_unpickle_Mark__set_state(((struct __pyx_obj_5_yaml_Mark *)__pyx_v___pyx_result), ((PyObject*)__pyx_v___pyx_state)); if (unlikely(!__pyx_t_3)) __PYX_ERR(1, 9, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_3);
│ │      __Pyx_DECREF(__pyx_t_3); __pyx_t_3 = 0;
│ │  
│ │ -    /* "(tree fragment)":6
│ │ +    /* "(tree fragment)":8
│ │   *         raise __pyx_PickleError("Incompatible checksums (%s vs 0x3fa45b6 = (buffer, column, index, line, name, pointer))" % __pyx_checksum)
│ │   *     __pyx_result = Mark.__new__(__pyx_type)
│ │   *     if __pyx_state is not None:             # <<<<<<<<<<<<<<
│ │   *         __pyx_unpickle_Mark__set_state(<Mark> __pyx_result, __pyx_state)
│ │   *     return __pyx_result
│ │   */
│ │    }
│ │  
│ │ -  /* "(tree fragment)":8
│ │ +  /* "(tree fragment)":10
│ │   *     if __pyx_state is not None:
│ │   *         __pyx_unpickle_Mark__set_state(<Mark> __pyx_result, __pyx_state)
│ │   *     return __pyx_result             # <<<<<<<<<<<<<<
│ │   * cdef __pyx_unpickle_Mark__set_state(Mark __pyx_result, tuple __pyx_state):
│ │   *     __pyx_result.buffer = __pyx_state[0]; __pyx_result.column = __pyx_state[1]; __pyx_result.index = __pyx_state[2]; __pyx_result.line = __pyx_state[3]; __pyx_result.name = __pyx_state[4]; __pyx_result.pointer = __pyx_state[5]
│ │   */
│ │    __Pyx_XDECREF(__pyx_r);
│ │    __Pyx_INCREF(__pyx_v___pyx_result);
│ │    __pyx_r = __pyx_v___pyx_result;
│ │    goto __pyx_L0;
│ │  
│ │    /* "(tree fragment)":1
│ │   * def __pyx_unpickle_Mark(__pyx_type, long __pyx_checksum, __pyx_state):             # <<<<<<<<<<<<<<
│ │ - *     if __pyx_checksum != 0x3fa45b6:
│ │ - *         from pickle import PickleError as __pyx_PickleError
│ │ + *     cdef object __pyx_PickleError
│ │ + *     cdef object __pyx_result
│ │   */
│ │  
│ │    /* function exit code */
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_2);
│ │    __Pyx_XDECREF(__pyx_t_3);
│ │    __Pyx_XDECREF(__pyx_t_4);
│ │    __Pyx_XDECREF(__pyx_t_5);
│ │ -  __Pyx_XDECREF(__pyx_t_6);
│ │    __Pyx_AddTraceback("_yaml.__pyx_unpickle_Mark", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = NULL;
│ │    __pyx_L0:;
│ │    __Pyx_XDECREF(__pyx_v___pyx_PickleError);
│ │    __Pyx_XDECREF(__pyx_v___pyx_result);
│ │    __Pyx_XGIVEREF(__pyx_r);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │  }
│ │  
│ │ -/* "(tree fragment)":9
│ │ +/* "(tree fragment)":11
│ │   *         __pyx_unpickle_Mark__set_state(<Mark> __pyx_result, __pyx_state)
│ │   *     return __pyx_result
│ │   * cdef __pyx_unpickle_Mark__set_state(Mark __pyx_result, tuple __pyx_state):             # <<<<<<<<<<<<<<
│ │   *     __pyx_result.buffer = __pyx_state[0]; __pyx_result.column = __pyx_state[1]; __pyx_result.index = __pyx_state[2]; __pyx_result.line = __pyx_state[3]; __pyx_result.name = __pyx_state[4]; __pyx_result.pointer = __pyx_state[5]
│ │   *     if len(__pyx_state) > 6 and hasattr(__pyx_result, '__dict__'):
│ │   */
│ │  
│ │ @@ -23951,181 +23513,150 @@
│ │    int __pyx_t_3;
│ │    Py_ssize_t __pyx_t_4;
│ │    int __pyx_t_5;
│ │    int __pyx_t_6;
│ │    PyObject *__pyx_t_7 = NULL;
│ │    PyObject *__pyx_t_8 = NULL;
│ │    PyObject *__pyx_t_9 = NULL;
│ │ -  PyObject *__pyx_t_10 = NULL;
│ │    __Pyx_RefNannySetupContext("__pyx_unpickle_Mark__set_state", 0);
│ │  
│ │ -  /* "(tree fragment)":10
│ │ +  /* "(tree fragment)":12
│ │   *     return __pyx_result
│ │   * cdef __pyx_unpickle_Mark__set_state(Mark __pyx_result, tuple __pyx_state):
│ │   *     __pyx_result.buffer = __pyx_state[0]; __pyx_result.column = __pyx_state[1]; __pyx_result.index = __pyx_state[2]; __pyx_result.line = __pyx_state[3]; __pyx_result.name = __pyx_state[4]; __pyx_result.pointer = __pyx_state[5]             # <<<<<<<<<<<<<<
│ │   *     if len(__pyx_state) > 6 and hasattr(__pyx_result, '__dict__'):
│ │   *         __pyx_result.__dict__.update(__pyx_state[6])
│ │   */
│ │    if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │      PyErr_SetString(PyExc_TypeError, "'NoneType' object is not subscriptable");
│ │ -    __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 12, __pyx_L1_error)
│ │    }
│ │ -  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 0, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 0, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_GIVEREF(__pyx_t_1);
│ │    __Pyx_GOTREF(__pyx_v___pyx_result->buffer);
│ │    __Pyx_DECREF(__pyx_v___pyx_result->buffer);
│ │    __pyx_v___pyx_result->buffer = __pyx_t_1;
│ │    __pyx_t_1 = 0;
│ │    if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │      PyErr_SetString(PyExc_TypeError, "'NoneType' object is not subscriptable");
│ │ -    __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 12, __pyx_L1_error)
│ │    }
│ │ -  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 1, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 1, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │ -  __pyx_t_2 = __Pyx_PyInt_As_int(__pyx_t_1); if (unlikely((__pyx_t_2 == (int)-1) && PyErr_Occurred())) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_2 = __Pyx_PyInt_As_int(__pyx_t_1); if (unlikely((__pyx_t_2 == (int)-1) && PyErr_Occurred())) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_v___pyx_result->column = __pyx_t_2;
│ │    if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │      PyErr_SetString(PyExc_TypeError, "'NoneType' object is not subscriptable");
│ │ -    __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 12, __pyx_L1_error)
│ │    }
│ │ -  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 2, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 2, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │ -  __pyx_t_2 = __Pyx_PyInt_As_int(__pyx_t_1); if (unlikely((__pyx_t_2 == (int)-1) && PyErr_Occurred())) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_2 = __Pyx_PyInt_As_int(__pyx_t_1); if (unlikely((__pyx_t_2 == (int)-1) && PyErr_Occurred())) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_v___pyx_result->index = __pyx_t_2;
│ │    if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │      PyErr_SetString(PyExc_TypeError, "'NoneType' object is not subscriptable");
│ │ -    __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 12, __pyx_L1_error)
│ │    }
│ │ -  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 3, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 3, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │ -  __pyx_t_2 = __Pyx_PyInt_As_int(__pyx_t_1); if (unlikely((__pyx_t_2 == (int)-1) && PyErr_Occurred())) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_2 = __Pyx_PyInt_As_int(__pyx_t_1); if (unlikely((__pyx_t_2 == (int)-1) && PyErr_Occurred())) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_v___pyx_result->line = __pyx_t_2;
│ │    if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │      PyErr_SetString(PyExc_TypeError, "'NoneType' object is not subscriptable");
│ │ -    __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 12, __pyx_L1_error)
│ │    }
│ │ -  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 4, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 4, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_GIVEREF(__pyx_t_1);
│ │    __Pyx_GOTREF(__pyx_v___pyx_result->name);
│ │    __Pyx_DECREF(__pyx_v___pyx_result->name);
│ │    __pyx_v___pyx_result->name = __pyx_t_1;
│ │    __pyx_t_1 = 0;
│ │    if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │      PyErr_SetString(PyExc_TypeError, "'NoneType' object is not subscriptable");
│ │ -    __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 12, __pyx_L1_error)
│ │    }
│ │ -  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 5, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 10, __pyx_L1_error)
│ │ +  __pyx_t_1 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 5, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_GIVEREF(__pyx_t_1);
│ │    __Pyx_GOTREF(__pyx_v___pyx_result->pointer);
│ │    __Pyx_DECREF(__pyx_v___pyx_result->pointer);
│ │    __pyx_v___pyx_result->pointer = __pyx_t_1;
│ │    __pyx_t_1 = 0;
│ │  
│ │ -  /* "(tree fragment)":11
│ │ +  /* "(tree fragment)":13
│ │   * cdef __pyx_unpickle_Mark__set_state(Mark __pyx_result, tuple __pyx_state):
│ │   *     __pyx_result.buffer = __pyx_state[0]; __pyx_result.column = __pyx_state[1]; __pyx_result.index = __pyx_state[2]; __pyx_result.line = __pyx_state[3]; __pyx_result.name = __pyx_state[4]; __pyx_result.pointer = __pyx_state[5]
│ │   *     if len(__pyx_state) > 6 and hasattr(__pyx_result, '__dict__'):             # <<<<<<<<<<<<<<
│ │   *         __pyx_result.__dict__.update(__pyx_state[6])
│ │   */
│ │    if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │      PyErr_SetString(PyExc_TypeError, "object of type 'NoneType' has no len()");
│ │ -    __PYX_ERR(1, 11, __pyx_L1_error)
│ │ +    __PYX_ERR(1, 13, __pyx_L1_error)
│ │    }
│ │ -  __pyx_t_4 = PyTuple_GET_SIZE(__pyx_v___pyx_state); if (unlikely(__pyx_t_4 == ((Py_ssize_t)-1))) __PYX_ERR(1, 11, __pyx_L1_error)
│ │ +  __pyx_t_4 = PyTuple_GET_SIZE(__pyx_v___pyx_state); if (unlikely(__pyx_t_4 == ((Py_ssize_t)-1))) __PYX_ERR(1, 13, __pyx_L1_error)
│ │    __pyx_t_5 = ((__pyx_t_4 > 6) != 0);
│ │    if (__pyx_t_5) {
│ │    } else {
│ │      __pyx_t_3 = __pyx_t_5;
│ │      goto __pyx_L4_bool_binop_done;
│ │    }
│ │ -  __pyx_t_5 = __Pyx_HasAttr(((PyObject *)__pyx_v___pyx_result), __pyx_n_s_dict); if (unlikely(__pyx_t_5 == ((int)-1))) __PYX_ERR(1, 11, __pyx_L1_error)
│ │ +  __pyx_t_5 = __Pyx_HasAttr(((PyObject *)__pyx_v___pyx_result), __pyx_n_s_dict); if (unlikely(__pyx_t_5 == ((int)-1))) __PYX_ERR(1, 13, __pyx_L1_error)
│ │    __pyx_t_6 = (__pyx_t_5 != 0);
│ │    __pyx_t_3 = __pyx_t_6;
│ │    __pyx_L4_bool_binop_done:;
│ │    if (__pyx_t_3) {
│ │  
│ │ -    /* "(tree fragment)":12
│ │ +    /* "(tree fragment)":14
│ │   *     __pyx_result.buffer = __pyx_state[0]; __pyx_result.column = __pyx_state[1]; __pyx_result.index = __pyx_state[2]; __pyx_result.line = __pyx_state[3]; __pyx_result.name = __pyx_state[4]; __pyx_result.pointer = __pyx_state[5]
│ │   *     if len(__pyx_state) > 6 and hasattr(__pyx_result, '__dict__'):
│ │   *         __pyx_result.__dict__.update(__pyx_state[6])             # <<<<<<<<<<<<<<
│ │   */
│ │ -    __pyx_t_7 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v___pyx_result), __pyx_n_s_dict); if (unlikely(!__pyx_t_7)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ +    __pyx_t_7 = __Pyx_PyObject_GetAttrStr(((PyObject *)__pyx_v___pyx_result), __pyx_n_s_dict); if (unlikely(!__pyx_t_7)) __PYX_ERR(1, 14, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_7);
│ │ -    __pyx_t_8 = __Pyx_PyObject_GetAttrStr(__pyx_t_7, __pyx_n_s_update); if (unlikely(!__pyx_t_8)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ +    __pyx_t_8 = __Pyx_PyObject_GetAttrStr(__pyx_t_7, __pyx_n_s_update); if (unlikely(!__pyx_t_8)) __PYX_ERR(1, 14, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_8);
│ │      __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │      if (unlikely(__pyx_v___pyx_state == Py_None)) {
│ │        PyErr_SetString(PyExc_TypeError, "'NoneType' object is not subscriptable");
│ │ -      __PYX_ERR(1, 12, __pyx_L1_error)
│ │ +      __PYX_ERR(1, 14, __pyx_L1_error)
│ │      }
│ │ -    __pyx_t_7 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 6, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_7)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ +    __pyx_t_7 = __Pyx_GetItemInt_Tuple(__pyx_v___pyx_state, 6, long, 1, __Pyx_PyInt_From_long, 0, 0, 1); if (unlikely(!__pyx_t_7)) __PYX_ERR(1, 14, __pyx_L1_error)
│ │      __Pyx_GOTREF(__pyx_t_7);
│ │      __pyx_t_9 = NULL;
│ │      if (CYTHON_UNPACK_METHODS && likely(PyMethod_Check(__pyx_t_8))) {
│ │        __pyx_t_9 = PyMethod_GET_SELF(__pyx_t_8);
│ │        if (likely(__pyx_t_9)) {
│ │          PyObject* function = PyMethod_GET_FUNCTION(__pyx_t_8);
│ │          __Pyx_INCREF(__pyx_t_9);
│ │          __Pyx_INCREF(function);
│ │          __Pyx_DECREF_SET(__pyx_t_8, function);
│ │        }
│ │      }
│ │ -    if (!__pyx_t_9) {
│ │ -      __pyx_t_1 = __Pyx_PyObject_CallOneArg(__pyx_t_8, __pyx_t_7); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ -      __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ -      __Pyx_GOTREF(__pyx_t_1);
│ │ -    } else {
│ │ -      #if CYTHON_FAST_PYCALL
│ │ -      if (PyFunction_Check(__pyx_t_8)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_9, __pyx_t_7};
│ │ -        __pyx_t_1 = __Pyx_PyFunction_FastCall(__pyx_t_8, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_9); __pyx_t_9 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_1);
│ │ -        __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ -      } else
│ │ -      #endif
│ │ -      #if CYTHON_FAST_PYCCALL
│ │ -      if (__Pyx_PyFastCFunction_Check(__pyx_t_8)) {
│ │ -        PyObject *__pyx_temp[2] = {__pyx_t_9, __pyx_t_7};
│ │ -        __pyx_t_1 = __Pyx_PyCFunction_FastCall(__pyx_t_8, __pyx_temp+1-1, 1+1); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ -        __Pyx_XDECREF(__pyx_t_9); __pyx_t_9 = 0;
│ │ -        __Pyx_GOTREF(__pyx_t_1);
│ │ -        __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ -      } else
│ │ -      #endif
│ │ -      {
│ │ -        __pyx_t_10 = PyTuple_New(1+1); if (unlikely(!__pyx_t_10)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_10);
│ │ -        __Pyx_GIVEREF(__pyx_t_9); PyTuple_SET_ITEM(__pyx_t_10, 0, __pyx_t_9); __pyx_t_9 = NULL;
│ │ -        __Pyx_GIVEREF(__pyx_t_7);
│ │ -        PyTuple_SET_ITEM(__pyx_t_10, 0+1, __pyx_t_7);
│ │ -        __pyx_t_7 = 0;
│ │ -        __pyx_t_1 = __Pyx_PyObject_Call(__pyx_t_8, __pyx_t_10, NULL); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 12, __pyx_L1_error)
│ │ -        __Pyx_GOTREF(__pyx_t_1);
│ │ -        __Pyx_DECREF(__pyx_t_10); __pyx_t_10 = 0;
│ │ -      }
│ │ -    }
│ │ +    __pyx_t_1 = (__pyx_t_9) ? __Pyx_PyObject_Call2Args(__pyx_t_8, __pyx_t_9, __pyx_t_7) : __Pyx_PyObject_CallOneArg(__pyx_t_8, __pyx_t_7);
│ │ +    __Pyx_XDECREF(__pyx_t_9); __pyx_t_9 = 0;
│ │ +    __Pyx_DECREF(__pyx_t_7); __pyx_t_7 = 0;
│ │ +    if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 14, __pyx_L1_error)
│ │ +    __Pyx_GOTREF(__pyx_t_1);
│ │      __Pyx_DECREF(__pyx_t_8); __pyx_t_8 = 0;
│ │      __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │  
│ │ -    /* "(tree fragment)":11
│ │ +    /* "(tree fragment)":13
│ │   * cdef __pyx_unpickle_Mark__set_state(Mark __pyx_result, tuple __pyx_state):
│ │   *     __pyx_result.buffer = __pyx_state[0]; __pyx_result.column = __pyx_state[1]; __pyx_result.index = __pyx_state[2]; __pyx_result.line = __pyx_state[3]; __pyx_result.name = __pyx_state[4]; __pyx_result.pointer = __pyx_state[5]
│ │   *     if len(__pyx_state) > 6 and hasattr(__pyx_result, '__dict__'):             # <<<<<<<<<<<<<<
│ │   *         __pyx_result.__dict__.update(__pyx_state[6])
│ │   */
│ │    }
│ │  
│ │ -  /* "(tree fragment)":9
│ │ +  /* "(tree fragment)":11
│ │   *         __pyx_unpickle_Mark__set_state(<Mark> __pyx_result, __pyx_state)
│ │   *     return __pyx_result
│ │   * cdef __pyx_unpickle_Mark__set_state(Mark __pyx_result, tuple __pyx_state):             # <<<<<<<<<<<<<<
│ │   *     __pyx_result.buffer = __pyx_state[0]; __pyx_result.column = __pyx_state[1]; __pyx_result.index = __pyx_state[2]; __pyx_result.line = __pyx_state[3]; __pyx_result.name = __pyx_state[4]; __pyx_result.pointer = __pyx_state[5]
│ │   *     if len(__pyx_state) > 6 and hasattr(__pyx_result, '__dict__'):
│ │   */
│ │  
│ │ @@ -24133,15 +23664,14 @@
│ │    __pyx_r = Py_None; __Pyx_INCREF(Py_None);
│ │    goto __pyx_L0;
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_1);
│ │    __Pyx_XDECREF(__pyx_t_7);
│ │    __Pyx_XDECREF(__pyx_t_8);
│ │    __Pyx_XDECREF(__pyx_t_9);
│ │ -  __Pyx_XDECREF(__pyx_t_10);
│ │    __Pyx_AddTraceback("_yaml.__pyx_unpickle_Mark__set_state", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │    __pyx_r = 0;
│ │    __pyx_L0:;
│ │    __Pyx_XGIVEREF(__pyx_r);
│ │    __Pyx_RefNannyFinishContext();
│ │    return __pyx_r;
│ │  }
│ │ @@ -24400,19 +23930,19 @@
│ │  }
│ │  
│ │  static PyMethodDef __pyx_methods_5_yaml_CParser[] = {
│ │    {"dispose", (PyCFunction)__pyx_pw_5_yaml_7CParser_5dispose, METH_NOARGS, 0},
│ │    {"raw_scan", (PyCFunction)__pyx_pw_5_yaml_7CParser_7raw_scan, METH_NOARGS, 0},
│ │    {"get_token", (PyCFunction)__pyx_pw_5_yaml_7CParser_9get_token, METH_NOARGS, 0},
│ │    {"peek_token", (PyCFunction)__pyx_pw_5_yaml_7CParser_11peek_token, METH_NOARGS, 0},
│ │ -  {"check_token", (PyCFunction)__pyx_pw_5_yaml_7CParser_13check_token, METH_VARARGS|METH_KEYWORDS, 0},
│ │ +  {"check_token", (PyCFunction)(void*)(PyCFunctionWithKeywords)__pyx_pw_5_yaml_7CParser_13check_token, METH_VARARGS|METH_KEYWORDS, 0},
│ │    {"raw_parse", (PyCFunction)__pyx_pw_5_yaml_7CParser_15raw_parse, METH_NOARGS, 0},
│ │    {"get_event", (PyCFunction)__pyx_pw_5_yaml_7CParser_17get_event, METH_NOARGS, 0},
│ │    {"peek_event", (PyCFunction)__pyx_pw_5_yaml_7CParser_19peek_event, METH_NOARGS, 0},
│ │ -  {"check_event", (PyCFunction)__pyx_pw_5_yaml_7CParser_21check_event, METH_VARARGS|METH_KEYWORDS, 0},
│ │ +  {"check_event", (PyCFunction)(void*)(PyCFunctionWithKeywords)__pyx_pw_5_yaml_7CParser_21check_event, METH_VARARGS|METH_KEYWORDS, 0},
│ │    {"check_node", (PyCFunction)__pyx_pw_5_yaml_7CParser_23check_node, METH_NOARGS, 0},
│ │    {"get_node", (PyCFunction)__pyx_pw_5_yaml_7CParser_25get_node, METH_NOARGS, 0},
│ │    {"get_single_node", (PyCFunction)__pyx_pw_5_yaml_7CParser_27get_single_node, METH_NOARGS, 0},
│ │    {"__reduce_cython__", (PyCFunction)__pyx_pw_5_yaml_7CParser_29__reduce_cython__, METH_NOARGS, 0},
│ │    {"__setstate_cython__", (PyCFunction)__pyx_pw_5_yaml_7CParser_31__setstate_cython__, METH_O, 0},
│ │    {0, 0, 0, 0}
│ │  };
│ │ @@ -24669,24 +24199,35 @@
│ │      NULL, /* m_reload */
│ │    #endif
│ │      NULL, /* m_traverse */
│ │      NULL, /* m_clear */
│ │      NULL /* m_free */
│ │  };
│ │  #endif
│ │ +#ifndef CYTHON_SMALL_CODE
│ │ +#if defined(__clang__)
│ │ +    #define CYTHON_SMALL_CODE
│ │ +#elif defined(__GNUC__) && (__GNUC__ > 4 || (__GNUC__ == 4 && __GNUC_MINOR__ >= 3))
│ │ +    #define CYTHON_SMALL_CODE __attribute__((cold))
│ │ +#else
│ │ +    #define CYTHON_SMALL_CODE
│ │ +#endif
│ │ +#endif
│ │  
│ │  static __Pyx_StringTabEntry __pyx_string_tab[] = {
│ │    {&__pyx_n_s_AliasEvent, __pyx_k_AliasEvent, sizeof(__pyx_k_AliasEvent), 0, 0, 1, 1},
│ │    {&__pyx_n_s_AliasToken, __pyx_k_AliasToken, sizeof(__pyx_k_AliasToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_AnchorToken, __pyx_k_AnchorToken, sizeof(__pyx_k_AnchorToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_AttributeError, __pyx_k_AttributeError, sizeof(__pyx_k_AttributeError), 0, 0, 1, 1},
│ │    {&__pyx_n_s_BlockEndToken, __pyx_k_BlockEndToken, sizeof(__pyx_k_BlockEndToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_BlockEntryToken, __pyx_k_BlockEntryToken, sizeof(__pyx_k_BlockEntryToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_BlockMappingStartToken, __pyx_k_BlockMappingStartToken, sizeof(__pyx_k_BlockMappingStartToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_BlockSequenceStartToken, __pyx_k_BlockSequenceStartToken, sizeof(__pyx_k_BlockSequenceStartToken), 0, 0, 1, 1},
│ │ +  {&__pyx_n_s_CEmitter, __pyx_k_CEmitter, sizeof(__pyx_k_CEmitter), 0, 0, 1, 1},
│ │ +  {&__pyx_n_s_CParser, __pyx_k_CParser, sizeof(__pyx_k_CParser), 0, 0, 1, 1},
│ │    {&__pyx_n_s_ComposerError, __pyx_k_ComposerError, sizeof(__pyx_k_ComposerError), 0, 0, 1, 1},
│ │    {&__pyx_n_s_ConstructorError, __pyx_k_ConstructorError, sizeof(__pyx_k_ConstructorError), 0, 0, 1, 1},
│ │    {&__pyx_n_s_DirectiveToken, __pyx_k_DirectiveToken, sizeof(__pyx_k_DirectiveToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_DocumentEndEvent, __pyx_k_DocumentEndEvent, sizeof(__pyx_k_DocumentEndEvent), 0, 0, 1, 1},
│ │    {&__pyx_n_s_DocumentEndToken, __pyx_k_DocumentEndToken, sizeof(__pyx_k_DocumentEndToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_DocumentStartEvent, __pyx_k_DocumentStartEvent, sizeof(__pyx_k_DocumentStartEvent), 0, 0, 1, 1},
│ │    {&__pyx_n_s_DocumentStartToken, __pyx_k_DocumentStartToken, sizeof(__pyx_k_DocumentStartToken), 0, 0, 1, 1},
│ │ @@ -24697,14 +24238,15 @@
│ │    {&__pyx_n_s_FlowSequenceEndToken, __pyx_k_FlowSequenceEndToken, sizeof(__pyx_k_FlowSequenceEndToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_FlowSequenceStartToken, __pyx_k_FlowSequenceStartToken, sizeof(__pyx_k_FlowSequenceStartToken), 0, 0, 1, 1},
│ │    {&__pyx_kp_s_Incompatible_checksums_s_vs_0x3f, __pyx_k_Incompatible_checksums_s_vs_0x3f, sizeof(__pyx_k_Incompatible_checksums_s_vs_0x3f), 0, 0, 1, 0},
│ │    {&__pyx_n_s_KeyToken, __pyx_k_KeyToken, sizeof(__pyx_k_KeyToken), 0, 0, 1, 1},
│ │    {&__pyx_n_s_MappingEndEvent, __pyx_k_MappingEndEvent, sizeof(__pyx_k_MappingEndEvent), 0, 0, 1, 1},
│ │    {&__pyx_n_s_MappingNode, __pyx_k_MappingNode, sizeof(__pyx_k_MappingNode), 0, 0, 1, 1},
│ │    {&__pyx_n_s_MappingStartEvent, __pyx_k_MappingStartEvent, sizeof(__pyx_k_MappingStartEvent), 0, 0, 1, 1},
│ │ +  {&__pyx_n_s_Mark, __pyx_k_Mark, sizeof(__pyx_k_Mark), 0, 0, 1, 1},
│ │    {&__pyx_n_s_MemoryError, __pyx_k_MemoryError, sizeof(__pyx_k_MemoryError), 0, 0, 1, 1},
│ │    {&__pyx_n_s_ParserError, __pyx_k_ParserError, sizeof(__pyx_k_ParserError), 0, 0, 1, 1},
│ │    {&__pyx_n_s_PickleError, __pyx_k_PickleError, sizeof(__pyx_k_PickleError), 0, 0, 1, 1},
│ │    {&__pyx_kp_s_Pickling_of_struct_members_such, __pyx_k_Pickling_of_struct_members_such, sizeof(__pyx_k_Pickling_of_struct_members_such), 0, 0, 1, 0},
│ │    {&__pyx_n_s_ReaderError, __pyx_k_ReaderError, sizeof(__pyx_k_ReaderError), 0, 0, 1, 1},
│ │    {&__pyx_n_s_RepresenterError, __pyx_k_RepresenterError, sizeof(__pyx_k_RepresenterError), 0, 0, 1, 1},
│ │    {&__pyx_n_s_ScalarEvent, __pyx_k_ScalarEvent, sizeof(__pyx_k_ScalarEvent), 0, 0, 1, 1},
│ │ @@ -24820,16 +24362,16 @@
│ │    {&__pyx_n_s_reader, __pyx_k_reader, sizeof(__pyx_k_reader), 0, 0, 1, 1},
│ │    {&__pyx_n_s_reduce, __pyx_k_reduce, sizeof(__pyx_k_reduce), 0, 0, 1, 1},
│ │    {&__pyx_n_s_reduce_cython, __pyx_k_reduce_cython, sizeof(__pyx_k_reduce_cython), 0, 0, 1, 1},
│ │    {&__pyx_n_s_reduce_ex, __pyx_k_reduce_ex, sizeof(__pyx_k_reduce_ex), 0, 0, 1, 1},
│ │    {&__pyx_n_s_representer, __pyx_k_representer, sizeof(__pyx_k_representer), 0, 0, 1, 1},
│ │    {&__pyx_n_s_resolve, __pyx_k_resolve, sizeof(__pyx_k_resolve), 0, 0, 1, 1},
│ │    {&__pyx_n_s_scanner, __pyx_k_scanner, sizeof(__pyx_k_scanner), 0, 0, 1, 1},
│ │ -  {&__pyx_kp_s_second_occurence, __pyx_k_second_occurence, sizeof(__pyx_k_second_occurence), 0, 0, 1, 0},
│ │ -  {&__pyx_kp_u_second_occurence, __pyx_k_second_occurence, sizeof(__pyx_k_second_occurence), 0, 1, 0, 0},
│ │ +  {&__pyx_kp_s_second_occurrence, __pyx_k_second_occurrence, sizeof(__pyx_k_second_occurrence), 0, 0, 1, 0},
│ │ +  {&__pyx_kp_u_second_occurrence, __pyx_k_second_occurrence, sizeof(__pyx_k_second_occurrence), 0, 1, 0, 0},
│ │    {&__pyx_kp_s_self_parsed_event_cannot_be_conv, __pyx_k_self_parsed_event_cannot_be_conv, sizeof(__pyx_k_self_parsed_event_cannot_be_conv), 0, 0, 1, 0},
│ │    {&__pyx_n_s_serializer, __pyx_k_serializer, sizeof(__pyx_k_serializer), 0, 0, 1, 1},
│ │    {&__pyx_kp_s_serializer_is_already_opened, __pyx_k_serializer_is_already_opened, sizeof(__pyx_k_serializer_is_already_opened), 0, 0, 1, 0},
│ │    {&__pyx_kp_u_serializer_is_already_opened, __pyx_k_serializer_is_already_opened, sizeof(__pyx_k_serializer_is_already_opened), 0, 1, 0, 0},
│ │    {&__pyx_kp_s_serializer_is_closed, __pyx_k_serializer_is_closed, sizeof(__pyx_k_serializer_is_closed), 0, 0, 1, 0},
│ │    {&__pyx_kp_u_serializer_is_closed, __pyx_k_serializer_is_closed, sizeof(__pyx_k_serializer_is_closed), 0, 1, 0, 0},
│ │    {&__pyx_kp_s_serializer_is_not_opened, __pyx_k_serializer_is_not_opened, sizeof(__pyx_k_serializer_is_not_opened), 0, 0, 1, 0},
│ │ @@ -24870,25 +24412,25 @@
│ │    {&__pyx_n_s_version, __pyx_k_version, sizeof(__pyx_k_version), 0, 0, 1, 1},
│ │    {&__pyx_n_s_width, __pyx_k_width, sizeof(__pyx_k_width), 0, 0, 1, 1},
│ │    {&__pyx_n_s_write, __pyx_k_write, sizeof(__pyx_k_write), 0, 0, 1, 1},
│ │    {&__pyx_n_s_yaml, __pyx_k_yaml, sizeof(__pyx_k_yaml), 0, 0, 1, 1},
│ │    {&__pyx_n_s_yaml_2, __pyx_k_yaml_2, sizeof(__pyx_k_yaml_2), 0, 0, 1, 1},
│ │    {0, 0, 0, 0, 0, 0, 0}
│ │  };
│ │ -static int __Pyx_InitCachedBuiltins(void) {
│ │ +static CYTHON_SMALL_CODE int __Pyx_InitCachedBuiltins(void) {
│ │    __pyx_builtin_MemoryError = __Pyx_GetBuiltinName(__pyx_n_s_MemoryError); if (!__pyx_builtin_MemoryError) __PYX_ERR(0, 265, __pyx_L1_error)
│ │    __pyx_builtin_AttributeError = __Pyx_GetBuiltinName(__pyx_n_s_AttributeError); if (!__pyx_builtin_AttributeError) __PYX_ERR(0, 270, __pyx_L1_error)
│ │    __pyx_builtin_TypeError = __Pyx_GetBuiltinName(__pyx_n_s_TypeError); if (!__pyx_builtin_TypeError) __PYX_ERR(0, 301, __pyx_L1_error)
│ │    __pyx_builtin_ValueError = __Pyx_GetBuiltinName(__pyx_n_s_ValueError); if (!__pyx_builtin_ValueError) __PYX_ERR(0, 356, __pyx_L1_error)
│ │    return 0;
│ │    __pyx_L1_error:;
│ │    return -1;
│ │  }
│ │  
│ │ -static int __Pyx_InitCachedConstants(void) {
│ │ +static CYTHON_SMALL_CODE int __Pyx_InitCachedConstants(void) {
│ │    __Pyx_RefNannyDeclarations
│ │    __Pyx_RefNannySetupContext("__Pyx_InitCachedConstants", 0);
│ │  
│ │    /* "_yaml.pyx":301
│ │   *             if PyString_CheckExact(stream) == 0:
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │   *                     raise TypeError("a string or stream input is required")             # <<<<<<<<<<<<<<
│ │ @@ -25123,552 +24665,156 @@
│ │   *             anchor = PyString_AS_STRING(anchor_object)
│ │   *             if yaml_alias_event_initialize(event, anchor) == 0:
│ │   */
│ │    __pyx_tuple__31 = PyTuple_Pack(1, __pyx_kp_u_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__31)) __PYX_ERR(0, 1105, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_tuple__31);
│ │    __Pyx_GIVEREF(__pyx_tuple__31);
│ │  
│ │ -  /* "_yaml.pyx":1117
│ │ - *                 if not PyString_CheckExact(anchor_object):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"anchor must be a string")
│ │ - */
│ │ -  __pyx_tuple__32 = PyTuple_Pack(1, __pyx_kp_s_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__32)) __PYX_ERR(0, 1117, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__32);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__32);
│ │ -
│ │ -  /* "_yaml.pyx":1119
│ │ - *                         raise TypeError("anchor must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 anchor = PyString_AS_STRING(anchor_object)
│ │ - *             tag = NULL
│ │ - */
│ │ -  __pyx_tuple__33 = PyTuple_Pack(1, __pyx_kp_u_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__33)) __PYX_ERR(0, 1119, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__33);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__33);
│ │ -
│ │    /* "_yaml.pyx":1128
│ │   *                 if not PyString_CheckExact(tag_object):
│ │   *                     if PY_MAJOR_VERSION < 3:
│ │   *                         raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")
│ │   */
│ │ -  __pyx_tuple__34 = PyTuple_Pack(1, __pyx_kp_s_tag_must_be_a_string); if (unlikely(!__pyx_tuple__34)) __PYX_ERR(0, 1128, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__34);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__34);
│ │ +  __pyx_tuple__32 = PyTuple_Pack(1, __pyx_kp_s_tag_must_be_a_string); if (unlikely(!__pyx_tuple__32)) __PYX_ERR(0, 1128, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__32);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__32);
│ │  
│ │    /* "_yaml.pyx":1130
│ │   *                         raise TypeError("tag must be a string")
│ │   *                     else:
│ │   *                         raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │   *                 tag = PyString_AS_STRING(tag_object)
│ │   *             value_object = event_object.value
│ │   */
│ │ -  __pyx_tuple__35 = PyTuple_Pack(1, __pyx_kp_u_tag_must_be_a_string); if (unlikely(!__pyx_tuple__35)) __PYX_ERR(0, 1130, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__35);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__35);
│ │ +  __pyx_tuple__33 = PyTuple_Pack(1, __pyx_kp_u_tag_must_be_a_string); if (unlikely(!__pyx_tuple__33)) __PYX_ERR(0, 1130, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__33);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__33);
│ │  
│ │    /* "_yaml.pyx":1137
│ │   *             if not PyString_CheckExact(value_object):
│ │   *                 if PY_MAJOR_VERSION < 3:
│ │   *                     raise TypeError("value must be a string")             # <<<<<<<<<<<<<<
│ │   *                 else:
│ │   *                     raise TypeError(u"value must be a string")
│ │   */
│ │ -  __pyx_tuple__36 = PyTuple_Pack(1, __pyx_kp_s_value_must_be_a_string); if (unlikely(!__pyx_tuple__36)) __PYX_ERR(0, 1137, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__36);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__36);
│ │ +  __pyx_tuple__34 = PyTuple_Pack(1, __pyx_kp_s_value_must_be_a_string); if (unlikely(!__pyx_tuple__34)) __PYX_ERR(0, 1137, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__34);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__34);
│ │  
│ │    /* "_yaml.pyx":1139
│ │   *                     raise TypeError("value must be a string")
│ │   *                 else:
│ │   *                     raise TypeError(u"value must be a string")             # <<<<<<<<<<<<<<
│ │   *             value = PyString_AS_STRING(value_object)
│ │   *             length = PyString_GET_SIZE(value_object)
│ │   */
│ │ -  __pyx_tuple__37 = PyTuple_Pack(1, __pyx_kp_u_value_must_be_a_string); if (unlikely(!__pyx_tuple__37)) __PYX_ERR(0, 1139, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__37);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__37);
│ │ -
│ │ -  /* "_yaml.pyx":1168
│ │ - *                 if not PyString_CheckExact(anchor_object):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"anchor must be a string")
│ │ - */
│ │ -  __pyx_tuple__38 = PyTuple_Pack(1, __pyx_kp_s_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__38)) __PYX_ERR(0, 1168, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__38);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__38);
│ │ -
│ │ -  /* "_yaml.pyx":1170
│ │ - *                         raise TypeError("anchor must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 anchor = PyString_AS_STRING(anchor_object)
│ │ - *             tag = NULL
│ │ - */
│ │ -  __pyx_tuple__39 = PyTuple_Pack(1, __pyx_kp_u_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__39)) __PYX_ERR(0, 1170, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__39);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__39);
│ │ -
│ │ -  /* "_yaml.pyx":1179
│ │ - *                 if not PyString_CheckExact(tag_object):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag must be a string")
│ │ - */
│ │ -  __pyx_tuple__40 = PyTuple_Pack(1, __pyx_kp_s_tag_must_be_a_string); if (unlikely(!__pyx_tuple__40)) __PYX_ERR(0, 1179, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__40);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__40);
│ │ -
│ │ -  /* "_yaml.pyx":1181
│ │ - *                         raise TypeError("tag must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 tag = PyString_AS_STRING(tag_object)
│ │ - *             implicit = 0
│ │ - */
│ │ -  __pyx_tuple__41 = PyTuple_Pack(1, __pyx_kp_u_tag_must_be_a_string); if (unlikely(!__pyx_tuple__41)) __PYX_ERR(0, 1181, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__41);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__41);
│ │ -
│ │ -  /* "_yaml.pyx":1200
│ │ - *                 if not PyString_CheckExact(anchor_object):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"anchor must be a string")
│ │ - */
│ │ -  __pyx_tuple__42 = PyTuple_Pack(1, __pyx_kp_s_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__42)) __PYX_ERR(0, 1200, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__42);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__42);
│ │ -
│ │ -  /* "_yaml.pyx":1202
│ │ - *                         raise TypeError("anchor must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 anchor = PyString_AS_STRING(anchor_object)
│ │ - *             tag = NULL
│ │ - */
│ │ -  __pyx_tuple__43 = PyTuple_Pack(1, __pyx_kp_u_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__43)) __PYX_ERR(0, 1202, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__43);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__43);
│ │ -
│ │ -  /* "_yaml.pyx":1211
│ │ - *                 if not PyString_CheckExact(tag_object):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag must be a string")
│ │ - */
│ │ -  __pyx_tuple__44 = PyTuple_Pack(1, __pyx_kp_s_tag_must_be_a_string); if (unlikely(!__pyx_tuple__44)) __PYX_ERR(0, 1211, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__44);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__44);
│ │ -
│ │ -  /* "_yaml.pyx":1213
│ │ - *                         raise TypeError("tag must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 tag = PyString_AS_STRING(tag_object)
│ │ - *             implicit = 0
│ │ - */
│ │ -  __pyx_tuple__45 = PyTuple_Pack(1, __pyx_kp_u_tag_must_be_a_string); if (unlikely(!__pyx_tuple__45)) __PYX_ERR(0, 1213, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__45);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__45);
│ │ -
│ │ -  /* "_yaml.pyx":1263
│ │ - *         elif self.closed == 1:
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 raise SerializerError("serializer is closed")             # <<<<<<<<<<<<<<
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is closed")
│ │ - */
│ │ -  __pyx_tuple__46 = PyTuple_Pack(1, __pyx_kp_s_serializer_is_closed); if (unlikely(!__pyx_tuple__46)) __PYX_ERR(0, 1263, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__46);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__46);
│ │ -
│ │ -  /* "_yaml.pyx":1265
│ │ - *                 raise SerializerError("serializer is closed")
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is closed")             # <<<<<<<<<<<<<<
│ │ - *         else:
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - */
│ │ -  __pyx_tuple__47 = PyTuple_Pack(1, __pyx_kp_u_serializer_is_closed); if (unlikely(!__pyx_tuple__47)) __PYX_ERR(0, 1265, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__47);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__47);
│ │ -
│ │ -  /* "_yaml.pyx":1268
│ │ - *         else:
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 raise SerializerError("serializer is already opened")             # <<<<<<<<<<<<<<
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is already opened")
│ │ - */
│ │ -  __pyx_tuple__48 = PyTuple_Pack(1, __pyx_kp_s_serializer_is_already_opened); if (unlikely(!__pyx_tuple__48)) __PYX_ERR(0, 1268, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__48);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__48);
│ │ -
│ │ -  /* "_yaml.pyx":1270
│ │ - *                 raise SerializerError("serializer is already opened")
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is already opened")             # <<<<<<<<<<<<<<
│ │ - * 
│ │ - *     def close(self):
│ │ - */
│ │ -  __pyx_tuple__49 = PyTuple_Pack(1, __pyx_kp_u_serializer_is_already_opened); if (unlikely(!__pyx_tuple__49)) __PYX_ERR(0, 1270, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__49);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__49);
│ │ -
│ │ -  /* "_yaml.pyx":1276
│ │ - *         if self.closed == -1:
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 raise SerializerError("serializer is not opened")             # <<<<<<<<<<<<<<
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is not opened")
│ │ - */
│ │ -  __pyx_tuple__50 = PyTuple_Pack(1, __pyx_kp_s_serializer_is_not_opened); if (unlikely(!__pyx_tuple__50)) __PYX_ERR(0, 1276, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__50);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__50);
│ │ -
│ │ -  /* "_yaml.pyx":1278
│ │ - *                 raise SerializerError("serializer is not opened")
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is not opened")             # <<<<<<<<<<<<<<
│ │ - *         elif self.closed == 0:
│ │ - *             yaml_stream_end_event_initialize(&event)
│ │ - */
│ │ -  __pyx_tuple__51 = PyTuple_Pack(1, __pyx_kp_u_serializer_is_not_opened); if (unlikely(!__pyx_tuple__51)) __PYX_ERR(0, 1278, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__51);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__51);
│ │ -
│ │ -  /* "_yaml.pyx":1295
│ │ - *         if self.closed == -1:
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 raise SerializerError("serializer is not opened")             # <<<<<<<<<<<<<<
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is not opened")
│ │ - */
│ │ -  __pyx_tuple__52 = PyTuple_Pack(1, __pyx_kp_s_serializer_is_not_opened); if (unlikely(!__pyx_tuple__52)) __PYX_ERR(0, 1295, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__52);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__52);
│ │ -
│ │ -  /* "_yaml.pyx":1297
│ │ - *                 raise SerializerError("serializer is not opened")
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is not opened")             # <<<<<<<<<<<<<<
│ │ - *         elif self.closed == 1:
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - */
│ │ -  __pyx_tuple__53 = PyTuple_Pack(1, __pyx_kp_u_serializer_is_not_opened); if (unlikely(!__pyx_tuple__53)) __PYX_ERR(0, 1297, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__53);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__53);
│ │ -
│ │ -  /* "_yaml.pyx":1300
│ │ - *         elif self.closed == 1:
│ │ - *             if PY_MAJOR_VERSION < 3:
│ │ - *                 raise SerializerError("serializer is closed")             # <<<<<<<<<<<<<<
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is closed")
│ │ - */
│ │ -  __pyx_tuple__54 = PyTuple_Pack(1, __pyx_kp_s_serializer_is_closed); if (unlikely(!__pyx_tuple__54)) __PYX_ERR(0, 1300, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__54);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__54);
│ │ -
│ │ -  /* "_yaml.pyx":1302
│ │ - *                 raise SerializerError("serializer is closed")
│ │ - *             else:
│ │ - *                 raise SerializerError(u"serializer is closed")             # <<<<<<<<<<<<<<
│ │ - *         cache = []
│ │ - *         version_directive = NULL
│ │ - */
│ │ -  __pyx_tuple__55 = PyTuple_Pack(1, __pyx_kp_u_serializer_is_closed); if (unlikely(!__pyx_tuple__55)) __PYX_ERR(0, 1302, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__55);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__55);
│ │ -
│ │ -  /* "_yaml.pyx":1314
│ │ - *             if len(self.use_tags) > 128:
│ │ - *                 if PY_MAJOR_VERSION < 3:
│ │ - *                     raise ValueError("too many tags")             # <<<<<<<<<<<<<<
│ │ - *                 else:
│ │ - *                     raise ValueError(u"too many tags")
│ │ - */
│ │ -  __pyx_tuple__56 = PyTuple_Pack(1, __pyx_kp_s_too_many_tags); if (unlikely(!__pyx_tuple__56)) __PYX_ERR(0, 1314, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__56);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__56);
│ │ -
│ │ -  /* "_yaml.pyx":1316
│ │ - *                     raise ValueError("too many tags")
│ │ - *                 else:
│ │ - *                     raise ValueError(u"too many tags")             # <<<<<<<<<<<<<<
│ │ - *             tag_directives_start = tag_directives_value
│ │ - *             tag_directives_end = tag_directives_value
│ │ - */
│ │ -  __pyx_tuple__57 = PyTuple_Pack(1, __pyx_kp_u_too_many_tags); if (unlikely(!__pyx_tuple__57)) __PYX_ERR(0, 1316, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__57);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__57);
│ │ -
│ │ -  /* "_yaml.pyx":1326
│ │ - *                 if not PyString_CheckExact(handle):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("tag handle must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag handle must be a string")
│ │ - */
│ │ -  __pyx_tuple__58 = PyTuple_Pack(1, __pyx_kp_s_tag_handle_must_be_a_string); if (unlikely(!__pyx_tuple__58)) __PYX_ERR(0, 1326, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__58);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__58);
│ │ -
│ │ -  /* "_yaml.pyx":1328
│ │ - *                         raise TypeError("tag handle must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag handle must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 tag_directives_end.handle = PyString_AS_STRING(handle)
│ │ - *                 if PyUnicode_CheckExact(prefix):
│ │ - */
│ │ -  __pyx_tuple__59 = PyTuple_Pack(1, __pyx_kp_u_tag_handle_must_be_a_string); if (unlikely(!__pyx_tuple__59)) __PYX_ERR(0, 1328, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__59);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__59);
│ │ -
│ │ -  /* "_yaml.pyx":1335
│ │ - *                 if not PyString_CheckExact(prefix):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("tag prefix must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag prefix must be a string")
│ │ - */
│ │ -  __pyx_tuple__60 = PyTuple_Pack(1, __pyx_kp_s_tag_prefix_must_be_a_string); if (unlikely(!__pyx_tuple__60)) __PYX_ERR(0, 1335, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__60);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__60);
│ │ -
│ │ -  /* "_yaml.pyx":1337
│ │ - *                         raise TypeError("tag prefix must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"tag prefix must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 tag_directives_end.prefix = PyString_AS_STRING(prefix)
│ │ - *                 tag_directives_end = tag_directives_end+1
│ │ - */
│ │ -  __pyx_tuple__61 = PyTuple_Pack(1, __pyx_kp_u_tag_prefix_must_be_a_string); if (unlikely(!__pyx_tuple__61)) __PYX_ERR(0, 1337, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__61);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__61);
│ │ -
│ │ -  /* "_yaml.pyx":1394
│ │ - *             if not PyString_CheckExact(anchor_object):
│ │ - *                 if PY_MAJOR_VERSION < 3:
│ │ - *                     raise TypeError("anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 else:
│ │ - *                     raise TypeError(u"anchor must be a string")
│ │ - */
│ │ -  __pyx_tuple__62 = PyTuple_Pack(1, __pyx_kp_s_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__62)) __PYX_ERR(0, 1394, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__62);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__62);
│ │ -
│ │ -  /* "_yaml.pyx":1396
│ │ - *                     raise TypeError("anchor must be a string")
│ │ - *                 else:
│ │ - *                     raise TypeError(u"anchor must be a string")             # <<<<<<<<<<<<<<
│ │ - *             anchor = PyString_AS_STRING(anchor_object)
│ │ - *         if node in self.serialized_nodes:
│ │ - */
│ │ -  __pyx_tuple__63 = PyTuple_Pack(1, __pyx_kp_u_anchor_must_be_a_string); if (unlikely(!__pyx_tuple__63)) __PYX_ERR(0, 1396, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__63);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__63);
│ │ +  __pyx_tuple__35 = PyTuple_Pack(1, __pyx_kp_u_value_must_be_a_string); if (unlikely(!__pyx_tuple__35)) __PYX_ERR(0, 1139, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__35);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__35);
│ │  
│ │    /* "_yaml.pyx":1412
│ │   *                 quoted_implicit = 0
│ │   *                 tag_object = node.tag
│ │   *                 if self.resolve(ScalarNode, node.value, (True, False)) == tag_object:             # <<<<<<<<<<<<<<
│ │   *                     plain_implicit = 1
│ │   *                 if self.resolve(ScalarNode, node.value, (False, True)) == tag_object:
│ │   */
│ │ -  __pyx_tuple__64 = PyTuple_Pack(2, Py_True, Py_False); if (unlikely(!__pyx_tuple__64)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__64);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__64);
│ │ +  __pyx_tuple__36 = PyTuple_Pack(2, Py_True, Py_False); if (unlikely(!__pyx_tuple__36)) __PYX_ERR(0, 1412, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__36);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__36);
│ │  
│ │    /* "_yaml.pyx":1414
│ │   *                 if self.resolve(ScalarNode, node.value, (True, False)) == tag_object:
│ │   *                     plain_implicit = 1
│ │   *                 if self.resolve(ScalarNode, node.value, (False, True)) == tag_object:             # <<<<<<<<<<<<<<
│ │   *                     quoted_implicit = 1
│ │   *                 tag = NULL
│ │   */
│ │ -  __pyx_tuple__65 = PyTuple_Pack(2, Py_False, Py_True); if (unlikely(!__pyx_tuple__65)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__65);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__65);
│ │ -
│ │ -  /* "_yaml.pyx":1422
│ │ - *                     if not PyString_CheckExact(tag_object):
│ │ - *                         if PY_MAJOR_VERSION < 3:
│ │ - *                             raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                         else:
│ │ - *                             raise TypeError(u"tag must be a string")
│ │ - */
│ │ -  __pyx_tuple__66 = PyTuple_Pack(1, __pyx_kp_s_tag_must_be_a_string); if (unlikely(!__pyx_tuple__66)) __PYX_ERR(0, 1422, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__66);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__66);
│ │ -
│ │ -  /* "_yaml.pyx":1424
│ │ - *                             raise TypeError("tag must be a string")
│ │ - *                         else:
│ │ - *                             raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     tag = PyString_AS_STRING(tag_object)
│ │ - *                 value_object = node.value
│ │ - */
│ │ -  __pyx_tuple__67 = PyTuple_Pack(1, __pyx_kp_u_tag_must_be_a_string); if (unlikely(!__pyx_tuple__67)) __PYX_ERR(0, 1424, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__67);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__67);
│ │ -
│ │ -  /* "_yaml.pyx":1431
│ │ - *                 if not PyString_CheckExact(value_object):
│ │ - *                     if PY_MAJOR_VERSION < 3:
│ │ - *                         raise TypeError("value must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     else:
│ │ - *                         raise TypeError(u"value must be a string")
│ │ - */
│ │ -  __pyx_tuple__68 = PyTuple_Pack(1, __pyx_kp_s_value_must_be_a_string); if (unlikely(!__pyx_tuple__68)) __PYX_ERR(0, 1431, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__68);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__68);
│ │ -
│ │ -  /* "_yaml.pyx":1433
│ │ - *                         raise TypeError("value must be a string")
│ │ - *                     else:
│ │ - *                         raise TypeError(u"value must be a string")             # <<<<<<<<<<<<<<
│ │ - *                 value = PyString_AS_STRING(value_object)
│ │ - *                 length = PyString_GET_SIZE(value_object)
│ │ - */
│ │ -  __pyx_tuple__69 = PyTuple_Pack(1, __pyx_kp_u_value_must_be_a_string); if (unlikely(!__pyx_tuple__69)) __PYX_ERR(0, 1433, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__69);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__69);
│ │ -
│ │ -  /* "_yaml.pyx":1463
│ │ - *                     if not PyString_CheckExact(tag_object):
│ │ - *                         if PY_MAJOR_VERSION < 3:
│ │ - *                             raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                         else:
│ │ - *                             raise TypeError(u"tag must be a string")
│ │ - */
│ │ -  __pyx_tuple__70 = PyTuple_Pack(1, __pyx_kp_s_tag_must_be_a_string); if (unlikely(!__pyx_tuple__70)) __PYX_ERR(0, 1463, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__70);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__70);
│ │ -
│ │ -  /* "_yaml.pyx":1465
│ │ - *                             raise TypeError("tag must be a string")
│ │ - *                         else:
│ │ - *                             raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     tag = PyString_AS_STRING(tag_object)
│ │ - *                 sequence_style = YAML_BLOCK_SEQUENCE_STYLE
│ │ - */
│ │ -  __pyx_tuple__71 = PyTuple_Pack(1, __pyx_kp_u_tag_must_be_a_string); if (unlikely(!__pyx_tuple__71)) __PYX_ERR(0, 1465, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__71);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__71);
│ │ -
│ │ -  /* "_yaml.pyx":1495
│ │ - *                     if not PyString_CheckExact(tag_object):
│ │ - *                         if PY_MAJOR_VERSION < 3:
│ │ - *                             raise TypeError("tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                         else:
│ │ - *                             raise TypeError(u"tag must be a string")
│ │ - */
│ │ -  __pyx_tuple__72 = PyTuple_Pack(1, __pyx_kp_s_tag_must_be_a_string); if (unlikely(!__pyx_tuple__72)) __PYX_ERR(0, 1495, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__72);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__72);
│ │ -
│ │ -  /* "_yaml.pyx":1497
│ │ - *                             raise TypeError("tag must be a string")
│ │ - *                         else:
│ │ - *                             raise TypeError(u"tag must be a string")             # <<<<<<<<<<<<<<
│ │ - *                     tag = PyString_AS_STRING(tag_object)
│ │ - *                 mapping_style = YAML_BLOCK_MAPPING_STYLE
│ │ - */
│ │ -  __pyx_tuple__73 = PyTuple_Pack(1, __pyx_kp_u_tag_must_be_a_string); if (unlikely(!__pyx_tuple__73)) __PYX_ERR(0, 1497, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__73);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__73);
│ │ +  __pyx_tuple__37 = PyTuple_Pack(2, Py_False, Py_True); if (unlikely(!__pyx_tuple__37)) __PYX_ERR(0, 1414, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__37);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__37);
│ │  
│ │    /* "(tree fragment)":2
│ │   * def __reduce_cython__(self):
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")             # <<<<<<<<<<<<<<
│ │   * def __setstate_cython__(self, __pyx_state):
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")
│ │   */
│ │ -  __pyx_tuple__74 = PyTuple_Pack(1, __pyx_kp_s_Pickling_of_struct_members_such); if (unlikely(!__pyx_tuple__74)) __PYX_ERR(1, 2, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__74);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__74);
│ │ +  __pyx_tuple__38 = PyTuple_Pack(1, __pyx_kp_s_Pickling_of_struct_members_such); if (unlikely(!__pyx_tuple__38)) __PYX_ERR(1, 2, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__38);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__38);
│ │  
│ │    /* "(tree fragment)":4
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")
│ │   * def __setstate_cython__(self, __pyx_state):
│ │   *     raise TypeError("Pickling of struct members such as self.emitter must be explicitly requested with @auto_pickle(True)")             # <<<<<<<<<<<<<<
│ │   */
│ │ -  __pyx_tuple__75 = PyTuple_Pack(1, __pyx_kp_s_Pickling_of_struct_members_such); if (unlikely(!__pyx_tuple__75)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__75);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__75);
│ │ +  __pyx_tuple__39 = PyTuple_Pack(1, __pyx_kp_s_Pickling_of_struct_members_such); if (unlikely(!__pyx_tuple__39)) __PYX_ERR(1, 4, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__39);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__39);
│ │  
│ │    /* "_yaml.pyx":4
│ │   * import yaml
│ │   * 
│ │   * def get_version_string():             # <<<<<<<<<<<<<<
│ │   *     cdef char *value
│ │   *     value = yaml_get_version_string()
│ │   */
│ │ -  __pyx_tuple__76 = PyTuple_Pack(1, __pyx_n_s_value); if (unlikely(!__pyx_tuple__76)) __PYX_ERR(0, 4, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__76);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__76);
│ │ -  __pyx_codeobj__77 = (PyObject*)__Pyx_PyCode_New(0, 0, 1, 0, CO_OPTIMIZED|CO_NEWLOCALS, __pyx_empty_bytes, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_tuple__76, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_kp_s_ext__yaml_pyx, __pyx_n_s_get_version_string, 4, __pyx_empty_bytes); if (unlikely(!__pyx_codeobj__77)) __PYX_ERR(0, 4, __pyx_L1_error)
│ │ +  __pyx_tuple__40 = PyTuple_Pack(1, __pyx_n_s_value); if (unlikely(!__pyx_tuple__40)) __PYX_ERR(0, 4, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__40);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__40);
│ │ +  __pyx_codeobj__41 = (PyObject*)__Pyx_PyCode_New(0, 0, 1, 0, CO_OPTIMIZED|CO_NEWLOCALS, __pyx_empty_bytes, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_tuple__40, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_kp_s_ext__yaml_pyx, __pyx_n_s_get_version_string, 4, __pyx_empty_bytes); if (unlikely(!__pyx_codeobj__41)) __PYX_ERR(0, 4, __pyx_L1_error)
│ │  
│ │    /* "_yaml.pyx":12
│ │   *         return PyUnicode_FromString(value)
│ │   * 
│ │   * def get_version():             # <<<<<<<<<<<<<<
│ │   *     cdef int major, minor, patch
│ │   *     yaml_get_version(&major, &minor, &patch)
│ │   */
│ │ -  __pyx_tuple__78 = PyTuple_Pack(3, __pyx_n_s_major, __pyx_n_s_minor, __pyx_n_s_patch); if (unlikely(!__pyx_tuple__78)) __PYX_ERR(0, 12, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__78);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__78);
│ │ -  __pyx_codeobj__79 = (PyObject*)__Pyx_PyCode_New(0, 0, 3, 0, CO_OPTIMIZED|CO_NEWLOCALS, __pyx_empty_bytes, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_tuple__78, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_kp_s_ext__yaml_pyx, __pyx_n_s_get_version, 12, __pyx_empty_bytes); if (unlikely(!__pyx_codeobj__79)) __PYX_ERR(0, 12, __pyx_L1_error)
│ │ +  __pyx_tuple__42 = PyTuple_Pack(3, __pyx_n_s_major, __pyx_n_s_minor, __pyx_n_s_patch); if (unlikely(!__pyx_tuple__42)) __PYX_ERR(0, 12, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__42);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__42);
│ │ +  __pyx_codeobj__43 = (PyObject*)__Pyx_PyCode_New(0, 0, 3, 0, CO_OPTIMIZED|CO_NEWLOCALS, __pyx_empty_bytes, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_tuple__42, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_kp_s_ext__yaml_pyx, __pyx_n_s_get_version, 12, __pyx_empty_bytes); if (unlikely(!__pyx_codeobj__43)) __PYX_ERR(0, 12, __pyx_L1_error)
│ │  
│ │    /* "(tree fragment)":1
│ │   * def __pyx_unpickle_Mark(__pyx_type, long __pyx_checksum, __pyx_state):             # <<<<<<<<<<<<<<
│ │ - *     if __pyx_checksum != 0x3fa45b6:
│ │ - *         from pickle import PickleError as __pyx_PickleError
│ │ + *     cdef object __pyx_PickleError
│ │ + *     cdef object __pyx_result
│ │   */
│ │ -  __pyx_tuple__80 = PyTuple_Pack(5, __pyx_n_s_pyx_type, __pyx_n_s_pyx_checksum, __pyx_n_s_pyx_state, __pyx_n_s_pyx_PickleError, __pyx_n_s_pyx_result); if (unlikely(!__pyx_tuple__80)) __PYX_ERR(1, 1, __pyx_L1_error)
│ │ -  __Pyx_GOTREF(__pyx_tuple__80);
│ │ -  __Pyx_GIVEREF(__pyx_tuple__80);
│ │ -  __pyx_codeobj__81 = (PyObject*)__Pyx_PyCode_New(3, 0, 5, 0, CO_OPTIMIZED|CO_NEWLOCALS, __pyx_empty_bytes, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_tuple__80, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_kp_s_stringsource, __pyx_n_s_pyx_unpickle_Mark, 1, __pyx_empty_bytes); if (unlikely(!__pyx_codeobj__81)) __PYX_ERR(1, 1, __pyx_L1_error)
│ │ +  __pyx_tuple__44 = PyTuple_Pack(5, __pyx_n_s_pyx_type, __pyx_n_s_pyx_checksum, __pyx_n_s_pyx_state, __pyx_n_s_pyx_PickleError, __pyx_n_s_pyx_result); if (unlikely(!__pyx_tuple__44)) __PYX_ERR(1, 1, __pyx_L1_error)
│ │ +  __Pyx_GOTREF(__pyx_tuple__44);
│ │ +  __Pyx_GIVEREF(__pyx_tuple__44);
│ │ +  __pyx_codeobj__45 = (PyObject*)__Pyx_PyCode_New(3, 0, 5, 0, CO_OPTIMIZED|CO_NEWLOCALS, __pyx_empty_bytes, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_tuple__44, __pyx_empty_tuple, __pyx_empty_tuple, __pyx_kp_s_stringsource, __pyx_n_s_pyx_unpickle_Mark, 1, __pyx_empty_bytes); if (unlikely(!__pyx_codeobj__45)) __PYX_ERR(1, 1, __pyx_L1_error)
│ │    __Pyx_RefNannyFinishContext();
│ │    return 0;
│ │    __pyx_L1_error:;
│ │    __Pyx_RefNannyFinishContext();
│ │    return -1;
│ │  }
│ │  
│ │ -static int __Pyx_InitGlobals(void) {
│ │ +static CYTHON_SMALL_CODE int __Pyx_InitGlobals(void) {
│ │    if (__Pyx_InitStrings(__pyx_string_tab) < 0) __PYX_ERR(0, 2, __pyx_L1_error);
│ │    __pyx_int_0 = PyInt_FromLong(0); if (unlikely(!__pyx_int_0)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    __pyx_int_1 = PyInt_FromLong(1); if (unlikely(!__pyx_int_1)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    __pyx_int_66733494 = PyInt_FromLong(66733494L); if (unlikely(!__pyx_int_66733494)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    return 0;
│ │    __pyx_L1_error:;
│ │    return -1;
│ │  }
│ │  
│ │ -static int __Pyx_modinit_global_init_code(void); /*proto*/
│ │ -static int __Pyx_modinit_variable_export_code(void); /*proto*/
│ │ -static int __Pyx_modinit_function_export_code(void); /*proto*/
│ │ -static int __Pyx_modinit_type_init_code(void); /*proto*/
│ │ -static int __Pyx_modinit_type_import_code(void); /*proto*/
│ │ -static int __Pyx_modinit_variable_import_code(void); /*proto*/
│ │ -static int __Pyx_modinit_function_import_code(void); /*proto*/
│ │ +static CYTHON_SMALL_CODE int __Pyx_modinit_global_init_code(void); /*proto*/
│ │ +static CYTHON_SMALL_CODE int __Pyx_modinit_variable_export_code(void); /*proto*/
│ │ +static CYTHON_SMALL_CODE int __Pyx_modinit_function_export_code(void); /*proto*/
│ │ +static CYTHON_SMALL_CODE int __Pyx_modinit_type_init_code(void); /*proto*/
│ │ +static CYTHON_SMALL_CODE int __Pyx_modinit_type_import_code(void); /*proto*/
│ │ +static CYTHON_SMALL_CODE int __Pyx_modinit_variable_import_code(void); /*proto*/
│ │ +static CYTHON_SMALL_CODE int __Pyx_modinit_function_import_code(void); /*proto*/
│ │  
│ │  static int __Pyx_modinit_global_init_code(void) {
│ │    __Pyx_RefNannyDeclarations
│ │    __Pyx_RefNannySetupContext("__Pyx_modinit_global_init_code", 0);
│ │    /*--- Global init code ---*/
│ │    __Pyx_RefNannyFinishContext();
│ │    return 0;
│ │ @@ -25695,15 +24841,15 @@
│ │    __Pyx_RefNannySetupContext("__Pyx_modinit_type_init_code", 0);
│ │    /*--- Type init code ---*/
│ │    if (PyType_Ready(&__pyx_type_5_yaml_Mark) < 0) __PYX_ERR(0, 64, __pyx_L1_error)
│ │    __pyx_type_5_yaml_Mark.tp_print = 0;
│ │    if ((CYTHON_USE_TYPE_SLOTS && CYTHON_USE_PYTYPE_LOOKUP) && likely(!__pyx_type_5_yaml_Mark.tp_dictoffset && __pyx_type_5_yaml_Mark.tp_getattro == PyObject_GenericGetAttr)) {
│ │      __pyx_type_5_yaml_Mark.tp_getattro = __Pyx_PyObject_GenericGetAttr;
│ │    }
│ │ -  if (PyObject_SetAttrString(__pyx_m, "Mark", (PyObject *)&__pyx_type_5_yaml_Mark) < 0) __PYX_ERR(0, 64, __pyx_L1_error)
│ │ +  if (PyObject_SetAttr(__pyx_m, __pyx_n_s_Mark, (PyObject *)&__pyx_type_5_yaml_Mark) < 0) __PYX_ERR(0, 64, __pyx_L1_error)
│ │    if (__Pyx_setup_reduce((PyObject*)&__pyx_type_5_yaml_Mark) < 0) __PYX_ERR(0, 64, __pyx_L1_error)
│ │    __pyx_ptype_5_yaml_Mark = &__pyx_type_5_yaml_Mark;
│ │    __pyx_vtabptr_5_yaml_CParser = &__pyx_vtable_5_yaml_CParser;
│ │    __pyx_vtable_5_yaml_CParser._parser_error = (PyObject *(*)(struct __pyx_obj_5_yaml_CParser *))__pyx_f_5_yaml_7CParser__parser_error;
│ │    __pyx_vtable_5_yaml_CParser._scan = (PyObject *(*)(struct __pyx_obj_5_yaml_CParser *))__pyx_f_5_yaml_7CParser__scan;
│ │    __pyx_vtable_5_yaml_CParser._token_to_object = (PyObject *(*)(struct __pyx_obj_5_yaml_CParser *, yaml_token_t *))__pyx_f_5_yaml_7CParser__token_to_object;
│ │    __pyx_vtable_5_yaml_CParser._parse = (PyObject *(*)(struct __pyx_obj_5_yaml_CParser *))__pyx_f_5_yaml_7CParser__parse;
│ │ @@ -25716,29 +24862,29 @@
│ │    __pyx_vtable_5_yaml_CParser._parse_next_event = (int (*)(struct __pyx_obj_5_yaml_CParser *))__pyx_f_5_yaml_7CParser__parse_next_event;
│ │    if (PyType_Ready(&__pyx_type_5_yaml_CParser) < 0) __PYX_ERR(0, 247, __pyx_L1_error)
│ │    __pyx_type_5_yaml_CParser.tp_print = 0;
│ │    if ((CYTHON_USE_TYPE_SLOTS && CYTHON_USE_PYTYPE_LOOKUP) && likely(!__pyx_type_5_yaml_CParser.tp_dictoffset && __pyx_type_5_yaml_CParser.tp_getattro == PyObject_GenericGetAttr)) {
│ │      __pyx_type_5_yaml_CParser.tp_getattro = __Pyx_PyObject_GenericGetAttr;
│ │    }
│ │    if (__Pyx_SetVtable(__pyx_type_5_yaml_CParser.tp_dict, __pyx_vtabptr_5_yaml_CParser) < 0) __PYX_ERR(0, 247, __pyx_L1_error)
│ │ -  if (PyObject_SetAttrString(__pyx_m, "CParser", (PyObject *)&__pyx_type_5_yaml_CParser) < 0) __PYX_ERR(0, 247, __pyx_L1_error)
│ │ +  if (PyObject_SetAttr(__pyx_m, __pyx_n_s_CParser, (PyObject *)&__pyx_type_5_yaml_CParser) < 0) __PYX_ERR(0, 247, __pyx_L1_error)
│ │    if (__Pyx_setup_reduce((PyObject*)&__pyx_type_5_yaml_CParser) < 0) __PYX_ERR(0, 247, __pyx_L1_error)
│ │    __pyx_ptype_5_yaml_CParser = &__pyx_type_5_yaml_CParser;
│ │    __pyx_vtabptr_5_yaml_CEmitter = &__pyx_vtable_5_yaml_CEmitter;
│ │    __pyx_vtable_5_yaml_CEmitter._emitter_error = (PyObject *(*)(struct __pyx_obj_5_yaml_CEmitter *))__pyx_f_5_yaml_8CEmitter__emitter_error;
│ │    __pyx_vtable_5_yaml_CEmitter._object_to_event = (int (*)(struct __pyx_obj_5_yaml_CEmitter *, PyObject *, yaml_event_t *))__pyx_f_5_yaml_8CEmitter__object_to_event;
│ │    __pyx_vtable_5_yaml_CEmitter._anchor_node = (int (*)(struct __pyx_obj_5_yaml_CEmitter *, PyObject *))__pyx_f_5_yaml_8CEmitter__anchor_node;
│ │    __pyx_vtable_5_yaml_CEmitter._serialize_node = (int (*)(struct __pyx_obj_5_yaml_CEmitter *, PyObject *, PyObject *, PyObject *))__pyx_f_5_yaml_8CEmitter__serialize_node;
│ │    if (PyType_Ready(&__pyx_type_5_yaml_CEmitter) < 0) __PYX_ERR(0, 935, __pyx_L1_error)
│ │    __pyx_type_5_yaml_CEmitter.tp_print = 0;
│ │    if ((CYTHON_USE_TYPE_SLOTS && CYTHON_USE_PYTYPE_LOOKUP) && likely(!__pyx_type_5_yaml_CEmitter.tp_dictoffset && __pyx_type_5_yaml_CEmitter.tp_getattro == PyObject_GenericGetAttr)) {
│ │      __pyx_type_5_yaml_CEmitter.tp_getattro = __Pyx_PyObject_GenericGetAttr;
│ │    }
│ │    if (__Pyx_SetVtable(__pyx_type_5_yaml_CEmitter.tp_dict, __pyx_vtabptr_5_yaml_CEmitter) < 0) __PYX_ERR(0, 935, __pyx_L1_error)
│ │ -  if (PyObject_SetAttrString(__pyx_m, "CEmitter", (PyObject *)&__pyx_type_5_yaml_CEmitter) < 0) __PYX_ERR(0, 935, __pyx_L1_error)
│ │ +  if (PyObject_SetAttr(__pyx_m, __pyx_n_s_CEmitter, (PyObject *)&__pyx_type_5_yaml_CEmitter) < 0) __PYX_ERR(0, 935, __pyx_L1_error)
│ │    if (__Pyx_setup_reduce((PyObject*)&__pyx_type_5_yaml_CEmitter) < 0) __PYX_ERR(0, 935, __pyx_L1_error)
│ │    __pyx_ptype_5_yaml_CEmitter = &__pyx_type_5_yaml_CEmitter;
│ │    __Pyx_RefNannyFinishContext();
│ │    return 0;
│ │    __pyx_L1_error:;
│ │    __Pyx_RefNannyFinishContext();
│ │    return -1;
│ │ @@ -25778,93 +24924,118 @@
│ │  #else
│ │  #ifdef CYTHON_NO_PYINIT_EXPORT
│ │  #define __Pyx_PyMODINIT_FUNC PyObject *
│ │  #else
│ │  #define __Pyx_PyMODINIT_FUNC PyMODINIT_FUNC
│ │  #endif
│ │  #endif
│ │ -#ifndef CYTHON_SMALL_CODE
│ │ -#if defined(__clang__)
│ │ -    #define CYTHON_SMALL_CODE
│ │ -#elif defined(__GNUC__) && (!(defined(__cplusplus)) || (__GNUC__ > 4 || (__GNUC__ == 4 && __GNUC_MINOR__ > 4)))
│ │ -    #define CYTHON_SMALL_CODE __attribute__((optimize("Os")))
│ │ -#else
│ │ -    #define CYTHON_SMALL_CODE
│ │ -#endif
│ │ -#endif
│ │  
│ │  
│ │  #if PY_MAJOR_VERSION < 3
│ │  __Pyx_PyMODINIT_FUNC init_yaml(void) CYTHON_SMALL_CODE; /*proto*/
│ │  __Pyx_PyMODINIT_FUNC init_yaml(void)
│ │  #else
│ │  __Pyx_PyMODINIT_FUNC PyInit__yaml(void) CYTHON_SMALL_CODE; /*proto*/
│ │  __Pyx_PyMODINIT_FUNC PyInit__yaml(void)
│ │  #if CYTHON_PEP489_MULTI_PHASE_INIT
│ │  {
│ │    return PyModuleDef_Init(&__pyx_moduledef);
│ │  }
│ │ -static int __Pyx_copy_spec_to_module(PyObject *spec, PyObject *moddict, const char* from_name, const char* to_name) {
│ │ +static CYTHON_SMALL_CODE int __Pyx_check_single_interpreter(void) {
│ │ +    #if PY_VERSION_HEX >= 0x030700A1
│ │ +    static PY_INT64_T main_interpreter_id = -1;
│ │ +    PY_INT64_T current_id = PyInterpreterState_GetID(PyThreadState_Get()->interp);
│ │ +    if (main_interpreter_id == -1) {
│ │ +        main_interpreter_id = current_id;
│ │ +        return (unlikely(current_id == -1)) ? -1 : 0;
│ │ +    } else if (unlikely(main_interpreter_id != current_id))
│ │ +    #else
│ │ +    static PyInterpreterState *main_interpreter = NULL;
│ │ +    PyInterpreterState *current_interpreter = PyThreadState_Get()->interp;
│ │ +    if (!main_interpreter) {
│ │ +        main_interpreter = current_interpreter;
│ │ +    } else if (unlikely(main_interpreter != current_interpreter))
│ │ +    #endif
│ │ +    {
│ │ +        PyErr_SetString(
│ │ +            PyExc_ImportError,
│ │ +            "Interpreter change detected - this module can only be loaded into one interpreter per process.");
│ │ +        return -1;
│ │ +    }
│ │ +    return 0;
│ │ +}
│ │ +static CYTHON_SMALL_CODE int __Pyx_copy_spec_to_module(PyObject *spec, PyObject *moddict, const char* from_name, const char* to_name, int allow_none) {
│ │      PyObject *value = PyObject_GetAttrString(spec, from_name);
│ │      int result = 0;
│ │      if (likely(value)) {
│ │ -        result = PyDict_SetItemString(moddict, to_name, value);
│ │ +        if (allow_none || value != Py_None) {
│ │ +            result = PyDict_SetItemString(moddict, to_name, value);
│ │ +        }
│ │          Py_DECREF(value);
│ │      } else if (PyErr_ExceptionMatches(PyExc_AttributeError)) {
│ │          PyErr_Clear();
│ │      } else {
│ │          result = -1;
│ │      }
│ │      return result;
│ │  }
│ │ -static PyObject* __pyx_pymod_create(PyObject *spec, CYTHON_UNUSED PyModuleDef *def) {
│ │ +static CYTHON_SMALL_CODE PyObject* __pyx_pymod_create(PyObject *spec, CYTHON_UNUSED PyModuleDef *def) {
│ │      PyObject *module = NULL, *moddict, *modname;
│ │ +    if (__Pyx_check_single_interpreter())
│ │ +        return NULL;
│ │      if (__pyx_m)
│ │          return __Pyx_NewRef(__pyx_m);
│ │      modname = PyObject_GetAttrString(spec, "name");
│ │      if (unlikely(!modname)) goto bad;
│ │      module = PyModule_NewObject(modname);
│ │      Py_DECREF(modname);
│ │      if (unlikely(!module)) goto bad;
│ │      moddict = PyModule_GetDict(module);
│ │      if (unlikely(!moddict)) goto bad;
│ │ -    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "loader", "__loader__") < 0)) goto bad;
│ │ -    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "origin", "__file__") < 0)) goto bad;
│ │ -    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "parent", "__package__") < 0)) goto bad;
│ │ -    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "submodule_search_locations", "__path__") < 0)) goto bad;
│ │ +    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "loader", "__loader__", 1) < 0)) goto bad;
│ │ +    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "origin", "__file__", 1) < 0)) goto bad;
│ │ +    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "parent", "__package__", 1) < 0)) goto bad;
│ │ +    if (unlikely(__Pyx_copy_spec_to_module(spec, moddict, "submodule_search_locations", "__path__", 0) < 0)) goto bad;
│ │      return module;
│ │  bad:
│ │      Py_XDECREF(module);
│ │      return NULL;
│ │  }
│ │  
│ │  
│ │ -static int __pyx_pymod_exec__yaml(PyObject *__pyx_pyinit_module)
│ │ +static CYTHON_SMALL_CODE int __pyx_pymod_exec__yaml(PyObject *__pyx_pyinit_module)
│ │  #endif
│ │  #endif
│ │  {
│ │    PyObject *__pyx_t_1 = NULL;
│ │    PyObject *__pyx_t_2 = NULL;
│ │    __Pyx_RefNannyDeclarations
│ │    #if CYTHON_PEP489_MULTI_PHASE_INIT
│ │ -  if (__pyx_m && __pyx_m == __pyx_pyinit_module) return 0;
│ │ +  if (__pyx_m) {
│ │ +    if (__pyx_m == __pyx_pyinit_module) return 0;
│ │ +    PyErr_SetString(PyExc_RuntimeError, "Module '_yaml' has already been imported. Re-initialisation is not supported.");
│ │ +    return -1;
│ │ +  }
│ │    #elif PY_MAJOR_VERSION >= 3
│ │    if (__pyx_m) return __Pyx_NewRef(__pyx_m);
│ │    #endif
│ │    #if CYTHON_REFNANNY
│ │  __Pyx_RefNanny = __Pyx_RefNannyImportAPI("refnanny");
│ │  if (!__Pyx_RefNanny) {
│ │    PyErr_Clear();
│ │    __Pyx_RefNanny = __Pyx_RefNannyImportAPI("Cython.Runtime.refnanny");
│ │    if (!__Pyx_RefNanny)
│ │        Py_FatalError("failed to import 'refnanny' module");
│ │  }
│ │  #endif
│ │    __Pyx_RefNannySetupContext("__Pyx_PyMODINIT_FUNC PyInit__yaml(void)", 0);
│ │    if (__Pyx_check_binary_version() < 0) __PYX_ERR(0, 2, __pyx_L1_error)
│ │ +  #ifdef __Pxy_PyFrame_Initialize_Offsets
│ │ +  __Pxy_PyFrame_Initialize_Offsets();
│ │ +  #endif
│ │    __pyx_empty_tuple = PyTuple_New(0); if (unlikely(!__pyx_empty_tuple)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    __pyx_empty_bytes = PyBytes_FromStringAndSize("", 0); if (unlikely(!__pyx_empty_bytes)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    __pyx_empty_unicode = PyUnicode_FromStringAndSize("", 0); if (unlikely(!__pyx_empty_unicode)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    #ifdef __Pyx_CyFunction_USED
│ │    if (__pyx_CyFunction_init() < 0) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    #endif
│ │    #ifdef __Pyx_FusedFunction_USED
│ │ @@ -25911,15 +25082,15 @@
│ │    if (PyObject_SetAttrString(__pyx_m, "__builtins__", __pyx_b) < 0) __PYX_ERR(0, 2, __pyx_L1_error);
│ │    /*--- Initialize various global constants etc. ---*/
│ │    if (__Pyx_InitGlobals() < 0) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    #if PY_MAJOR_VERSION < 3 && (__PYX_DEFAULT_STRING_ENCODING_IS_ASCII || __PYX_DEFAULT_STRING_ENCODING_IS_DEFAULT)
│ │    if (__Pyx_init_sys_getdefaultencoding_params() < 0) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    #endif
│ │    if (__pyx_module_is_main__yaml) {
│ │ -    if (PyObject_SetAttrString(__pyx_m, "__name__", __pyx_n_s_main) < 0) __PYX_ERR(0, 2, __pyx_L1_error)
│ │ +    if (PyObject_SetAttr(__pyx_m, __pyx_n_s_name_2, __pyx_n_s_main) < 0) __PYX_ERR(0, 2, __pyx_L1_error)
│ │    }
│ │    #if PY_MAJOR_VERSION >= 3
│ │    {
│ │      PyObject *modules = PyImport_GetModuleDict(); if (unlikely(!modules)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │      if (!PyDict_GetItemString(modules, "_yaml")) {
│ │        if (unlikely(PyDict_SetItemString(modules, "_yaml", __pyx_m) < 0)) __PYX_ERR(0, 2, __pyx_L1_error)
│ │      }
│ │ @@ -25980,15 +25151,15 @@
│ │    /* "_yaml.pyx":18
│ │   * 
│ │   * #Mark = yaml.error.Mark
│ │   * YAMLError = yaml.error.YAMLError             # <<<<<<<<<<<<<<
│ │   * ReaderError = yaml.reader.ReaderError
│ │   * ScannerError = yaml.scanner.ScannerError
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 18, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 18, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_error); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 18, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_YAMLError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 18, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -25998,15 +25169,15 @@
│ │    /* "_yaml.pyx":19
│ │   * #Mark = yaml.error.Mark
│ │   * YAMLError = yaml.error.YAMLError
│ │   * ReaderError = yaml.reader.ReaderError             # <<<<<<<<<<<<<<
│ │   * ScannerError = yaml.scanner.ScannerError
│ │   * ParserError = yaml.parser.ParserError
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 19, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 19, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_reader); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 19, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ReaderError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 19, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26016,15 +25187,15 @@
│ │    /* "_yaml.pyx":20
│ │   * YAMLError = yaml.error.YAMLError
│ │   * ReaderError = yaml.reader.ReaderError
│ │   * ScannerError = yaml.scanner.ScannerError             # <<<<<<<<<<<<<<
│ │   * ParserError = yaml.parser.ParserError
│ │   * ComposerError = yaml.composer.ComposerError
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 20, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 20, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_scanner); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 20, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ScannerError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 20, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26034,15 +25205,15 @@
│ │    /* "_yaml.pyx":21
│ │   * ReaderError = yaml.reader.ReaderError
│ │   * ScannerError = yaml.scanner.ScannerError
│ │   * ParserError = yaml.parser.ParserError             # <<<<<<<<<<<<<<
│ │   * ComposerError = yaml.composer.ComposerError
│ │   * ConstructorError = yaml.constructor.ConstructorError
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 21, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 21, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_parser); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 21, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ParserError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 21, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26052,15 +25223,15 @@
│ │    /* "_yaml.pyx":22
│ │   * ScannerError = yaml.scanner.ScannerError
│ │   * ParserError = yaml.parser.ParserError
│ │   * ComposerError = yaml.composer.ComposerError             # <<<<<<<<<<<<<<
│ │   * ConstructorError = yaml.constructor.ConstructorError
│ │   * EmitterError = yaml.emitter.EmitterError
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 22, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 22, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_composer); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 22, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ComposerError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 22, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26070,15 +25241,15 @@
│ │    /* "_yaml.pyx":23
│ │   * ParserError = yaml.parser.ParserError
│ │   * ComposerError = yaml.composer.ComposerError
│ │   * ConstructorError = yaml.constructor.ConstructorError             # <<<<<<<<<<<<<<
│ │   * EmitterError = yaml.emitter.EmitterError
│ │   * SerializerError = yaml.serializer.SerializerError
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 23, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 23, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_constructor); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 23, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ConstructorError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 23, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26088,15 +25259,15 @@
│ │    /* "_yaml.pyx":24
│ │   * ComposerError = yaml.composer.ComposerError
│ │   * ConstructorError = yaml.constructor.ConstructorError
│ │   * EmitterError = yaml.emitter.EmitterError             # <<<<<<<<<<<<<<
│ │   * SerializerError = yaml.serializer.SerializerError
│ │   * RepresenterError = yaml.representer.RepresenterError
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 24, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 24, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_emitter); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 24, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_EmitterError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 24, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26106,15 +25277,15 @@
│ │    /* "_yaml.pyx":25
│ │   * ConstructorError = yaml.constructor.ConstructorError
│ │   * EmitterError = yaml.emitter.EmitterError
│ │   * SerializerError = yaml.serializer.SerializerError             # <<<<<<<<<<<<<<
│ │   * RepresenterError = yaml.representer.RepresenterError
│ │   * 
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 25, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 25, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_serializer); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 25, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_SerializerError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 25, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26124,15 +25295,15 @@
│ │    /* "_yaml.pyx":26
│ │   * EmitterError = yaml.emitter.EmitterError
│ │   * SerializerError = yaml.serializer.SerializerError
│ │   * RepresenterError = yaml.representer.RepresenterError             # <<<<<<<<<<<<<<
│ │   * 
│ │   * StreamStartToken = yaml.tokens.StreamStartToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 26, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 26, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_representer); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 26, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_RepresenterError); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 26, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26142,15 +25313,15 @@
│ │    /* "_yaml.pyx":28
│ │   * RepresenterError = yaml.representer.RepresenterError
│ │   * 
│ │   * StreamStartToken = yaml.tokens.StreamStartToken             # <<<<<<<<<<<<<<
│ │   * StreamEndToken = yaml.tokens.StreamEndToken
│ │   * DirectiveToken = yaml.tokens.DirectiveToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 28, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 28, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 28, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_StreamStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 28, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26160,15 +25331,15 @@
│ │    /* "_yaml.pyx":29
│ │   * 
│ │   * StreamStartToken = yaml.tokens.StreamStartToken
│ │   * StreamEndToken = yaml.tokens.StreamEndToken             # <<<<<<<<<<<<<<
│ │   * DirectiveToken = yaml.tokens.DirectiveToken
│ │   * DocumentStartToken = yaml.tokens.DocumentStartToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 29, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 29, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 29, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_StreamEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 29, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26178,15 +25349,15 @@
│ │    /* "_yaml.pyx":30
│ │   * StreamStartToken = yaml.tokens.StreamStartToken
│ │   * StreamEndToken = yaml.tokens.StreamEndToken
│ │   * DirectiveToken = yaml.tokens.DirectiveToken             # <<<<<<<<<<<<<<
│ │   * DocumentStartToken = yaml.tokens.DocumentStartToken
│ │   * DocumentEndToken = yaml.tokens.DocumentEndToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 30, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 30, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 30, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_DirectiveToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 30, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26196,15 +25367,15 @@
│ │    /* "_yaml.pyx":31
│ │   * StreamEndToken = yaml.tokens.StreamEndToken
│ │   * DirectiveToken = yaml.tokens.DirectiveToken
│ │   * DocumentStartToken = yaml.tokens.DocumentStartToken             # <<<<<<<<<<<<<<
│ │   * DocumentEndToken = yaml.tokens.DocumentEndToken
│ │   * BlockSequenceStartToken = yaml.tokens.BlockSequenceStartToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 31, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 31, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 31, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_DocumentStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 31, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26214,15 +25385,15 @@
│ │    /* "_yaml.pyx":32
│ │   * DirectiveToken = yaml.tokens.DirectiveToken
│ │   * DocumentStartToken = yaml.tokens.DocumentStartToken
│ │   * DocumentEndToken = yaml.tokens.DocumentEndToken             # <<<<<<<<<<<<<<
│ │   * BlockSequenceStartToken = yaml.tokens.BlockSequenceStartToken
│ │   * BlockMappingStartToken = yaml.tokens.BlockMappingStartToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 32, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 32, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 32, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_DocumentEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 32, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26232,15 +25403,15 @@
│ │    /* "_yaml.pyx":33
│ │   * DocumentStartToken = yaml.tokens.DocumentStartToken
│ │   * DocumentEndToken = yaml.tokens.DocumentEndToken
│ │   * BlockSequenceStartToken = yaml.tokens.BlockSequenceStartToken             # <<<<<<<<<<<<<<
│ │   * BlockMappingStartToken = yaml.tokens.BlockMappingStartToken
│ │   * BlockEndToken = yaml.tokens.BlockEndToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 33, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 33, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 33, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_BlockSequenceStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 33, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26250,15 +25421,15 @@
│ │    /* "_yaml.pyx":34
│ │   * DocumentEndToken = yaml.tokens.DocumentEndToken
│ │   * BlockSequenceStartToken = yaml.tokens.BlockSequenceStartToken
│ │   * BlockMappingStartToken = yaml.tokens.BlockMappingStartToken             # <<<<<<<<<<<<<<
│ │   * BlockEndToken = yaml.tokens.BlockEndToken
│ │   * FlowSequenceStartToken = yaml.tokens.FlowSequenceStartToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 34, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 34, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 34, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_BlockMappingStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 34, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26268,15 +25439,15 @@
│ │    /* "_yaml.pyx":35
│ │   * BlockSequenceStartToken = yaml.tokens.BlockSequenceStartToken
│ │   * BlockMappingStartToken = yaml.tokens.BlockMappingStartToken
│ │   * BlockEndToken = yaml.tokens.BlockEndToken             # <<<<<<<<<<<<<<
│ │   * FlowSequenceStartToken = yaml.tokens.FlowSequenceStartToken
│ │   * FlowMappingStartToken = yaml.tokens.FlowMappingStartToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 35, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 35, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 35, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_BlockEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 35, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26286,15 +25457,15 @@
│ │    /* "_yaml.pyx":36
│ │   * BlockMappingStartToken = yaml.tokens.BlockMappingStartToken
│ │   * BlockEndToken = yaml.tokens.BlockEndToken
│ │   * FlowSequenceStartToken = yaml.tokens.FlowSequenceStartToken             # <<<<<<<<<<<<<<
│ │   * FlowMappingStartToken = yaml.tokens.FlowMappingStartToken
│ │   * FlowSequenceEndToken = yaml.tokens.FlowSequenceEndToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 36, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 36, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 36, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_FlowSequenceStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 36, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26304,15 +25475,15 @@
│ │    /* "_yaml.pyx":37
│ │   * BlockEndToken = yaml.tokens.BlockEndToken
│ │   * FlowSequenceStartToken = yaml.tokens.FlowSequenceStartToken
│ │   * FlowMappingStartToken = yaml.tokens.FlowMappingStartToken             # <<<<<<<<<<<<<<
│ │   * FlowSequenceEndToken = yaml.tokens.FlowSequenceEndToken
│ │   * FlowMappingEndToken = yaml.tokens.FlowMappingEndToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 37, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 37, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 37, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_FlowMappingStartToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 37, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26322,15 +25493,15 @@
│ │    /* "_yaml.pyx":38
│ │   * FlowSequenceStartToken = yaml.tokens.FlowSequenceStartToken
│ │   * FlowMappingStartToken = yaml.tokens.FlowMappingStartToken
│ │   * FlowSequenceEndToken = yaml.tokens.FlowSequenceEndToken             # <<<<<<<<<<<<<<
│ │   * FlowMappingEndToken = yaml.tokens.FlowMappingEndToken
│ │   * KeyToken = yaml.tokens.KeyToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 38, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 38, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 38, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_FlowSequenceEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 38, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26340,15 +25511,15 @@
│ │    /* "_yaml.pyx":39
│ │   * FlowMappingStartToken = yaml.tokens.FlowMappingStartToken
│ │   * FlowSequenceEndToken = yaml.tokens.FlowSequenceEndToken
│ │   * FlowMappingEndToken = yaml.tokens.FlowMappingEndToken             # <<<<<<<<<<<<<<
│ │   * KeyToken = yaml.tokens.KeyToken
│ │   * ValueToken = yaml.tokens.ValueToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 39, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 39, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 39, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_FlowMappingEndToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 39, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26358,15 +25529,15 @@
│ │    /* "_yaml.pyx":40
│ │   * FlowSequenceEndToken = yaml.tokens.FlowSequenceEndToken
│ │   * FlowMappingEndToken = yaml.tokens.FlowMappingEndToken
│ │   * KeyToken = yaml.tokens.KeyToken             # <<<<<<<<<<<<<<
│ │   * ValueToken = yaml.tokens.ValueToken
│ │   * BlockEntryToken = yaml.tokens.BlockEntryToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 40, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 40, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 40, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_KeyToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 40, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26376,15 +25547,15 @@
│ │    /* "_yaml.pyx":41
│ │   * FlowMappingEndToken = yaml.tokens.FlowMappingEndToken
│ │   * KeyToken = yaml.tokens.KeyToken
│ │   * ValueToken = yaml.tokens.ValueToken             # <<<<<<<<<<<<<<
│ │   * BlockEntryToken = yaml.tokens.BlockEntryToken
│ │   * FlowEntryToken = yaml.tokens.FlowEntryToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 41, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 41, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 41, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ValueToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 41, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26394,15 +25565,15 @@
│ │    /* "_yaml.pyx":42
│ │   * KeyToken = yaml.tokens.KeyToken
│ │   * ValueToken = yaml.tokens.ValueToken
│ │   * BlockEntryToken = yaml.tokens.BlockEntryToken             # <<<<<<<<<<<<<<
│ │   * FlowEntryToken = yaml.tokens.FlowEntryToken
│ │   * AliasToken = yaml.tokens.AliasToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 42, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 42, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 42, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_BlockEntryToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 42, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26412,15 +25583,15 @@
│ │    /* "_yaml.pyx":43
│ │   * ValueToken = yaml.tokens.ValueToken
│ │   * BlockEntryToken = yaml.tokens.BlockEntryToken
│ │   * FlowEntryToken = yaml.tokens.FlowEntryToken             # <<<<<<<<<<<<<<
│ │   * AliasToken = yaml.tokens.AliasToken
│ │   * AnchorToken = yaml.tokens.AnchorToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 43, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 43, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 43, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_FlowEntryToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 43, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26430,15 +25601,15 @@
│ │    /* "_yaml.pyx":44
│ │   * BlockEntryToken = yaml.tokens.BlockEntryToken
│ │   * FlowEntryToken = yaml.tokens.FlowEntryToken
│ │   * AliasToken = yaml.tokens.AliasToken             # <<<<<<<<<<<<<<
│ │   * AnchorToken = yaml.tokens.AnchorToken
│ │   * TagToken = yaml.tokens.TagToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 44, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 44, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 44, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_AliasToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 44, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26448,15 +25619,15 @@
│ │    /* "_yaml.pyx":45
│ │   * FlowEntryToken = yaml.tokens.FlowEntryToken
│ │   * AliasToken = yaml.tokens.AliasToken
│ │   * AnchorToken = yaml.tokens.AnchorToken             # <<<<<<<<<<<<<<
│ │   * TagToken = yaml.tokens.TagToken
│ │   * ScalarToken = yaml.tokens.ScalarToken
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 45, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 45, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 45, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_AnchorToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 45, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26466,15 +25637,15 @@
│ │    /* "_yaml.pyx":46
│ │   * AliasToken = yaml.tokens.AliasToken
│ │   * AnchorToken = yaml.tokens.AnchorToken
│ │   * TagToken = yaml.tokens.TagToken             # <<<<<<<<<<<<<<
│ │   * ScalarToken = yaml.tokens.ScalarToken
│ │   * 
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 46, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 46, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 46, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_TagToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 46, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26484,15 +25655,15 @@
│ │    /* "_yaml.pyx":47
│ │   * AnchorToken = yaml.tokens.AnchorToken
│ │   * TagToken = yaml.tokens.TagToken
│ │   * ScalarToken = yaml.tokens.ScalarToken             # <<<<<<<<<<<<<<
│ │   * 
│ │   * StreamStartEvent = yaml.events.StreamStartEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 47, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 47, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_tokens); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 47, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ScalarToken); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 47, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26502,15 +25673,15 @@
│ │    /* "_yaml.pyx":49
│ │   * ScalarToken = yaml.tokens.ScalarToken
│ │   * 
│ │   * StreamStartEvent = yaml.events.StreamStartEvent             # <<<<<<<<<<<<<<
│ │   * StreamEndEvent = yaml.events.StreamEndEvent
│ │   * DocumentStartEvent = yaml.events.DocumentStartEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 49, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 49, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 49, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_StreamStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 49, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26520,15 +25691,15 @@
│ │    /* "_yaml.pyx":50
│ │   * 
│ │   * StreamStartEvent = yaml.events.StreamStartEvent
│ │   * StreamEndEvent = yaml.events.StreamEndEvent             # <<<<<<<<<<<<<<
│ │   * DocumentStartEvent = yaml.events.DocumentStartEvent
│ │   * DocumentEndEvent = yaml.events.DocumentEndEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 50, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 50, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 50, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_StreamEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 50, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26538,15 +25709,15 @@
│ │    /* "_yaml.pyx":51
│ │   * StreamStartEvent = yaml.events.StreamStartEvent
│ │   * StreamEndEvent = yaml.events.StreamEndEvent
│ │   * DocumentStartEvent = yaml.events.DocumentStartEvent             # <<<<<<<<<<<<<<
│ │   * DocumentEndEvent = yaml.events.DocumentEndEvent
│ │   * AliasEvent = yaml.events.AliasEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 51, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 51, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 51, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_DocumentStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 51, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26556,15 +25727,15 @@
│ │    /* "_yaml.pyx":52
│ │   * StreamEndEvent = yaml.events.StreamEndEvent
│ │   * DocumentStartEvent = yaml.events.DocumentStartEvent
│ │   * DocumentEndEvent = yaml.events.DocumentEndEvent             # <<<<<<<<<<<<<<
│ │   * AliasEvent = yaml.events.AliasEvent
│ │   * ScalarEvent = yaml.events.ScalarEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 52, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 52, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 52, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_DocumentEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 52, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26574,15 +25745,15 @@
│ │    /* "_yaml.pyx":53
│ │   * DocumentStartEvent = yaml.events.DocumentStartEvent
│ │   * DocumentEndEvent = yaml.events.DocumentEndEvent
│ │   * AliasEvent = yaml.events.AliasEvent             # <<<<<<<<<<<<<<
│ │   * ScalarEvent = yaml.events.ScalarEvent
│ │   * SequenceStartEvent = yaml.events.SequenceStartEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 53, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 53, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 53, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_AliasEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 53, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26592,15 +25763,15 @@
│ │    /* "_yaml.pyx":54
│ │   * DocumentEndEvent = yaml.events.DocumentEndEvent
│ │   * AliasEvent = yaml.events.AliasEvent
│ │   * ScalarEvent = yaml.events.ScalarEvent             # <<<<<<<<<<<<<<
│ │   * SequenceStartEvent = yaml.events.SequenceStartEvent
│ │   * SequenceEndEvent = yaml.events.SequenceEndEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 54, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 54, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 54, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ScalarEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 54, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26610,15 +25781,15 @@
│ │    /* "_yaml.pyx":55
│ │   * AliasEvent = yaml.events.AliasEvent
│ │   * ScalarEvent = yaml.events.ScalarEvent
│ │   * SequenceStartEvent = yaml.events.SequenceStartEvent             # <<<<<<<<<<<<<<
│ │   * SequenceEndEvent = yaml.events.SequenceEndEvent
│ │   * MappingStartEvent = yaml.events.MappingStartEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 55, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 55, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 55, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_SequenceStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 55, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26628,15 +25799,15 @@
│ │    /* "_yaml.pyx":56
│ │   * ScalarEvent = yaml.events.ScalarEvent
│ │   * SequenceStartEvent = yaml.events.SequenceStartEvent
│ │   * SequenceEndEvent = yaml.events.SequenceEndEvent             # <<<<<<<<<<<<<<
│ │   * MappingStartEvent = yaml.events.MappingStartEvent
│ │   * MappingEndEvent = yaml.events.MappingEndEvent
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 56, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 56, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 56, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_SequenceEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 56, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26646,15 +25817,15 @@
│ │    /* "_yaml.pyx":57
│ │   * SequenceStartEvent = yaml.events.SequenceStartEvent
│ │   * SequenceEndEvent = yaml.events.SequenceEndEvent
│ │   * MappingStartEvent = yaml.events.MappingStartEvent             # <<<<<<<<<<<<<<
│ │   * MappingEndEvent = yaml.events.MappingEndEvent
│ │   * 
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 57, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 57, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 57, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_MappingStartEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 57, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26664,15 +25835,15 @@
│ │    /* "_yaml.pyx":58
│ │   * SequenceEndEvent = yaml.events.SequenceEndEvent
│ │   * MappingStartEvent = yaml.events.MappingStartEvent
│ │   * MappingEndEvent = yaml.events.MappingEndEvent             # <<<<<<<<<<<<<<
│ │   * 
│ │   * ScalarNode = yaml.nodes.ScalarNode
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 58, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 58, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_events); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 58, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_MappingEndEvent); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 58, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26682,15 +25853,15 @@
│ │    /* "_yaml.pyx":60
│ │   * MappingEndEvent = yaml.events.MappingEndEvent
│ │   * 
│ │   * ScalarNode = yaml.nodes.ScalarNode             # <<<<<<<<<<<<<<
│ │   * SequenceNode = yaml.nodes.SequenceNode
│ │   * MappingNode = yaml.nodes.MappingNode
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 60, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 60, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_nodes); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 60, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_ScalarNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 60, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26700,15 +25871,15 @@
│ │    /* "_yaml.pyx":61
│ │   * 
│ │   * ScalarNode = yaml.nodes.ScalarNode
│ │   * SequenceNode = yaml.nodes.SequenceNode             # <<<<<<<<<<<<<<
│ │   * MappingNode = yaml.nodes.MappingNode
│ │   * 
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 61, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 61, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_nodes); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 61, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_SequenceNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 61, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │ @@ -26718,29 +25889,29 @@
│ │    /* "_yaml.pyx":62
│ │   * ScalarNode = yaml.nodes.ScalarNode
│ │   * SequenceNode = yaml.nodes.SequenceNode
│ │   * MappingNode = yaml.nodes.MappingNode             # <<<<<<<<<<<<<<
│ │   * 
│ │   * cdef class Mark:
│ │   */
│ │ -  __pyx_t_1 = __Pyx_GetModuleGlobalName(__pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 62, __pyx_L1_error)
│ │ +  __Pyx_GetModuleGlobalName(__pyx_t_1, __pyx_n_s_yaml); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 62, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __pyx_t_2 = __Pyx_PyObject_GetAttrStr(__pyx_t_1, __pyx_n_s_nodes); if (unlikely(!__pyx_t_2)) __PYX_ERR(0, 62, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_2);
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │    __pyx_t_1 = __Pyx_PyObject_GetAttrStr(__pyx_t_2, __pyx_n_s_MappingNode); if (unlikely(!__pyx_t_1)) __PYX_ERR(0, 62, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    __Pyx_DECREF(__pyx_t_2); __pyx_t_2 = 0;
│ │    if (PyDict_SetItem(__pyx_d, __pyx_n_s_MappingNode, __pyx_t_1) < 0) __PYX_ERR(0, 62, __pyx_L1_error)
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │  
│ │    /* "(tree fragment)":1
│ │   * def __pyx_unpickle_Mark(__pyx_type, long __pyx_checksum, __pyx_state):             # <<<<<<<<<<<<<<
│ │ - *     if __pyx_checksum != 0x3fa45b6:
│ │ - *         from pickle import PickleError as __pyx_PickleError
│ │ + *     cdef object __pyx_PickleError
│ │ + *     cdef object __pyx_result
│ │   */
│ │    __pyx_t_1 = PyCFunction_NewEx(&__pyx_mdef_5_yaml_5__pyx_unpickle_Mark, NULL, __pyx_n_s_yaml_2); if (unlikely(!__pyx_t_1)) __PYX_ERR(1, 1, __pyx_L1_error)
│ │    __Pyx_GOTREF(__pyx_t_1);
│ │    if (PyDict_SetItem(__pyx_d, __pyx_n_s_pyx_unpickle_Mark, __pyx_t_1) < 0) __PYX_ERR(1, 1, __pyx_L1_error)
│ │    __Pyx_DECREF(__pyx_t_1); __pyx_t_1 = 0;
│ │  
│ │    /* "_yaml.pyx":2
│ │ @@ -26758,17 +25929,17 @@
│ │  
│ │    goto __pyx_L0;
│ │    __pyx_L1_error:;
│ │    __Pyx_XDECREF(__pyx_t_1);
│ │    __Pyx_XDECREF(__pyx_t_2);
│ │    if (__pyx_m) {
│ │      if (__pyx_d) {
│ │ -      __Pyx_AddTraceback("init _yaml", 0, __pyx_lineno, __pyx_filename);
│ │ +      __Pyx_AddTraceback("init _yaml", __pyx_clineno, __pyx_lineno, __pyx_filename);
│ │      }
│ │ -    Py_DECREF(__pyx_m); __pyx_m = 0;
│ │ +    Py_CLEAR(__pyx_m);
│ │    } else if (!PyErr_Occurred()) {
│ │      PyErr_SetString(PyExc_ImportError, "init _yaml");
│ │    }
│ │    __pyx_L0:;
│ │    __Pyx_RefNannyFinishContext();
│ │    #if CYTHON_PEP489_MULTI_PHASE_INIT
│ │    return (__pyx_m != NULL) ? 0 : -1;
│ │ @@ -26781,17 +25952,17 @@
│ │  
│ │  /* --- Runtime support code --- */
│ │  /* Refnanny */
│ │  #if CYTHON_REFNANNY
│ │  static __Pyx_RefNannyAPIStruct *__Pyx_RefNannyImportAPI(const char *modname) {
│ │      PyObject *m = NULL, *p = NULL;
│ │      void *r = NULL;
│ │ -    m = PyImport_ImportModule((char *)modname);
│ │ +    m = PyImport_ImportModule(modname);
│ │      if (!m) goto end;
│ │ -    p = PyObject_GetAttrString(m, (char *)"RefNannyAPI");
│ │ +    p = PyObject_GetAttrString(m, "RefNannyAPI");
│ │      if (!p) goto end;
│ │      r = PyLong_AsVoidPtr(p);
│ │  end:
│ │      Py_XDECREF(p);
│ │      Py_XDECREF(m);
│ │      return (__Pyx_RefNannyAPIStruct *)r;
│ │  }
│ │ @@ -27040,66 +26211,113 @@
│ │      return d;
│ │  }
│ │  static CYTHON_INLINE PyObject *__Pyx_GetAttr3(PyObject *o, PyObject *n, PyObject *d) {
│ │      PyObject *r = __Pyx_GetAttr(o, n);
│ │      return (likely(r)) ? r : __Pyx_GetAttr3Default(d);
│ │  }
│ │  
│ │ +/* PyDictVersioning */
│ │ +#if CYTHON_USE_DICT_VERSIONS
│ │ +static CYTHON_INLINE PY_UINT64_T __Pyx_get_tp_dict_version(PyObject *obj) {
│ │ +    PyObject *dict = Py_TYPE(obj)->tp_dict;
│ │ +    return dict ? __PYX_GET_DICT_VERSION(dict) : 0;
│ │ +}
│ │ +static CYTHON_INLINE PY_UINT64_T __Pyx_get_object_dict_version(PyObject *obj) {
│ │ +    PyObject **dictptr = NULL;
│ │ +    Py_ssize_t offset = Py_TYPE(obj)->tp_dictoffset;
│ │ +    if (offset) {
│ │ +        dictptr = (offset > 0) ? (PyObject **) ((char *)obj + offset) : _PyObject_GetDictPtr(obj);
│ │ +    }
│ │ +    return (dictptr && *dictptr) ? __PYX_GET_DICT_VERSION(*dictptr) : 0;
│ │ +}
│ │ +static CYTHON_INLINE int __Pyx_object_dict_version_matches(PyObject* obj, PY_UINT64_T tp_dict_version, PY_UINT64_T obj_dict_version) {
│ │ +    PyObject *dict = Py_TYPE(obj)->tp_dict;
│ │ +    if (!dict || tp_dict_version != __PYX_GET_DICT_VERSION(dict))
│ │ +        return 0;
│ │ +    return obj_dict_version == __Pyx_get_object_dict_version(obj);
│ │ +}
│ │ +#endif
│ │ +
│ │  /* GetModuleGlobalName */
│ │ -static CYTHON_INLINE PyObject *__Pyx_GetModuleGlobalName(PyObject *name) {
│ │ +#if CYTHON_USE_DICT_VERSIONS
│ │ +static PyObject *__Pyx__GetModuleGlobalName(PyObject *name, PY_UINT64_T *dict_version, PyObject **dict_cached_value)
│ │ +#else
│ │ +static CYTHON_INLINE PyObject *__Pyx__GetModuleGlobalName(PyObject *name)
│ │ +#endif
│ │ +{
│ │      PyObject *result;
│ │  #if !CYTHON_AVOID_BORROWED_REFS
│ │  #if CYTHON_COMPILING_IN_CPYTHON && PY_VERSION_HEX >= 0x030500A1
│ │      result = _PyDict_GetItem_KnownHash(__pyx_d, name, ((PyASCIIObject *) name)->hash);
│ │ +    __PYX_UPDATE_DICT_CACHE(__pyx_d, result, *dict_cached_value, *dict_version)
│ │      if (likely(result)) {
│ │ -        Py_INCREF(result);
│ │ +        return __Pyx_NewRef(result);
│ │      } else if (unlikely(PyErr_Occurred())) {
│ │ -        result = NULL;
│ │ -    } else {
│ │ +        return NULL;
│ │ +    }
│ │  #else
│ │      result = PyDict_GetItem(__pyx_d, name);
│ │ +    __PYX_UPDATE_DICT_CACHE(__pyx_d, result, *dict_cached_value, *dict_version)
│ │      if (likely(result)) {
│ │ -        Py_INCREF(result);
│ │ -    } else {
│ │ +        return __Pyx_NewRef(result);
│ │ +    }
│ │  #endif
│ │  #else
│ │      result = PyObject_GetItem(__pyx_d, name);
│ │ -    if (!result) {
│ │ -        PyErr_Clear();
│ │ +    __PYX_UPDATE_DICT_CACHE(__pyx_d, result, *dict_cached_value, *dict_version)
│ │ +    if (likely(result)) {
│ │ +        return __Pyx_NewRef(result);
│ │ +    }
│ │ +    PyErr_Clear();
│ │  #endif
│ │ -        result = __Pyx_GetBuiltinName(name);
│ │ +    return __Pyx_GetBuiltinName(name);
│ │ +}
│ │ +
│ │ +/* GetTopmostException */
│ │ +#if CYTHON_USE_EXC_INFO_STACK
│ │ +static _PyErr_StackItem *
│ │ +__Pyx_PyErr_GetTopmostException(PyThreadState *tstate)
│ │ +{
│ │ +    _PyErr_StackItem *exc_info = tstate->exc_info;
│ │ +    while ((exc_info->exc_type == NULL || exc_info->exc_type == Py_None) &&
│ │ +           exc_info->previous_item != NULL)
│ │ +    {
│ │ +        exc_info = exc_info->previous_item;
│ │      }
│ │ -    return result;
│ │ +    return exc_info;
│ │  }
│ │ +#endif
│ │  
│ │  /* SaveResetException */
│ │ -    #if CYTHON_FAST_THREAD_STATE
│ │ +#if CYTHON_FAST_THREAD_STATE
│ │  static CYTHON_INLINE void __Pyx__ExceptionSave(PyThreadState *tstate, PyObject **type, PyObject **value, PyObject **tb) {
│ │ -    #if PY_VERSION_HEX >= 0x030700A2
│ │ -    *type = tstate->exc_state.exc_type;
│ │ -    *value = tstate->exc_state.exc_value;
│ │ -    *tb = tstate->exc_state.exc_traceback;
│ │ +    #if CYTHON_USE_EXC_INFO_STACK
│ │ +    _PyErr_StackItem *exc_info = __Pyx_PyErr_GetTopmostException(tstate);
│ │ +    *type = exc_info->exc_type;
│ │ +    *value = exc_info->exc_value;
│ │ +    *tb = exc_info->exc_traceback;
│ │      #else
│ │      *type = tstate->exc_type;
│ │      *value = tstate->exc_value;
│ │      *tb = tstate->exc_traceback;
│ │      #endif
│ │      Py_XINCREF(*type);
│ │      Py_XINCREF(*value);
│ │      Py_XINCREF(*tb);
│ │  }
│ │  static CYTHON_INLINE void __Pyx__ExceptionReset(PyThreadState *tstate, PyObject *type, PyObject *value, PyObject *tb) {
│ │      PyObject *tmp_type, *tmp_value, *tmp_tb;
│ │ -    #if PY_VERSION_HEX >= 0x030700A2
│ │ -    tmp_type = tstate->exc_state.exc_type;
│ │ -    tmp_value = tstate->exc_state.exc_value;
│ │ -    tmp_tb = tstate->exc_state.exc_traceback;
│ │ -    tstate->exc_state.exc_type = type;
│ │ -    tstate->exc_state.exc_value = value;
│ │ -    tstate->exc_state.exc_traceback = tb;
│ │ +    #if CYTHON_USE_EXC_INFO_STACK
│ │ +    _PyErr_StackItem *exc_info = tstate->exc_info;
│ │ +    tmp_type = exc_info->exc_type;
│ │ +    tmp_value = exc_info->exc_value;
│ │ +    tmp_tb = exc_info->exc_traceback;
│ │ +    exc_info->exc_type = type;
│ │ +    exc_info->exc_value = value;
│ │ +    exc_info->exc_traceback = tb;
│ │      #else
│ │      tmp_type = tstate->exc_type;
│ │      tmp_value = tstate->exc_value;
│ │      tmp_tb = tstate->exc_traceback;
│ │      tstate->exc_type = type;
│ │      tstate->exc_value = value;
│ │      tstate->exc_traceback = tb;
│ │ @@ -27107,19 +26325,20 @@
│ │      Py_XDECREF(tmp_type);
│ │      Py_XDECREF(tmp_value);
│ │      Py_XDECREF(tmp_tb);
│ │  }
│ │  #endif
│ │  
│ │  /* GetException */
│ │ -    #if CYTHON_FAST_THREAD_STATE
│ │ -static int __Pyx__GetException(PyThreadState *tstate, PyObject **type, PyObject **value, PyObject **tb) {
│ │ +#if CYTHON_FAST_THREAD_STATE
│ │ +static int __Pyx__GetException(PyThreadState *tstate, PyObject **type, PyObject **value, PyObject **tb)
│ │  #else
│ │ -static int __Pyx_GetException(PyObject **type, PyObject **value, PyObject **tb) {
│ │ +static int __Pyx_GetException(PyObject **type, PyObject **value, PyObject **tb)
│ │  #endif
│ │ +{
│ │      PyObject *local_type, *local_value, *local_tb;
│ │  #if CYTHON_FAST_THREAD_STATE
│ │      PyObject *tmp_type, *tmp_value, *tmp_tb;
│ │      local_type = tstate->curexc_type;
│ │      local_value = tstate->curexc_value;
│ │      local_tb = tstate->curexc_traceback;
│ │      tstate->curexc_type = 0;
│ │ @@ -27144,21 +26363,24 @@
│ │      Py_XINCREF(local_tb);
│ │      Py_XINCREF(local_type);
│ │      Py_XINCREF(local_value);
│ │      *type = local_type;
│ │      *value = local_value;
│ │      *tb = local_tb;
│ │  #if CYTHON_FAST_THREAD_STATE
│ │ -    #if PY_VERSION_HEX >= 0x030700A2
│ │ -    tmp_type = tstate->exc_state.exc_type;
│ │ -    tmp_value = tstate->exc_state.exc_value;
│ │ -    tmp_tb = tstate->exc_state.exc_traceback;
│ │ -    tstate->exc_state.exc_type = local_type;
│ │ -    tstate->exc_state.exc_value = local_value;
│ │ -    tstate->exc_state.exc_traceback = local_tb;
│ │ +    #if CYTHON_USE_EXC_INFO_STACK
│ │ +    {
│ │ +        _PyErr_StackItem *exc_info = tstate->exc_info;
│ │ +        tmp_type = exc_info->exc_type;
│ │ +        tmp_value = exc_info->exc_value;
│ │ +        tmp_tb = exc_info->exc_traceback;
│ │ +        exc_info->exc_type = local_type;
│ │ +        exc_info->exc_value = local_value;
│ │ +        exc_info->exc_traceback = local_tb;
│ │ +    }
│ │      #else
│ │      tmp_type = tstate->exc_type;
│ │      tmp_value = tstate->exc_value;
│ │      tmp_tb = tstate->exc_traceback;
│ │      tstate->exc_type = local_type;
│ │      tstate->exc_value = local_value;
│ │      tstate->exc_traceback = local_tb;
│ │ @@ -27177,15 +26399,15 @@
│ │      Py_XDECREF(local_type);
│ │      Py_XDECREF(local_value);
│ │      Py_XDECREF(local_tb);
│ │      return -1;
│ │  }
│ │  
│ │  /* PyObjectCall */
│ │ -      #if CYTHON_COMPILING_IN_CPYTHON
│ │ +#if CYTHON_COMPILING_IN_CPYTHON
│ │  static CYTHON_INLINE PyObject* __Pyx_PyObject_Call(PyObject *func, PyObject *arg, PyObject *kw) {
│ │      PyObject *result;
│ │      ternaryfunc call = func->ob_type->tp_call;
│ │      if (unlikely(!call))
│ │          return PyObject_Call(func, arg, kw);
│ │      if (unlikely(Py_EnterRecursiveCall((char*)" while calling a Python object")))
│ │          return NULL;
│ │ @@ -27197,15 +26419,15 @@
│ │              "NULL result without error in PyObject_Call");
│ │      }
│ │      return result;
│ │  }
│ │  #endif
│ │  
│ │  /* RaiseException */
│ │ -      #if PY_MAJOR_VERSION < 3
│ │ +#if PY_MAJOR_VERSION < 3
│ │  static void __Pyx_Raise(PyObject *type, PyObject *value, PyObject *tb,
│ │                          CYTHON_UNUSED PyObject *cause) {
│ │      __Pyx_PyThreadState_declare
│ │      Py_XINCREF(type);
│ │      if (!value || value == Py_None)
│ │          value = NULL;
│ │      else
│ │ @@ -27356,16 +26578,15 @@
│ │  bad:
│ │      Py_XDECREF(owned_instance);
│ │      return;
│ │  }
│ │  #endif
│ │  
│ │  /* PyFunctionFastCall */
│ │ -      #if CYTHON_FAST_PYCALL
│ │ -#include "frameobject.h"
│ │ +#if CYTHON_FAST_PYCALL
│ │  static PyObject* __Pyx_PyFunction_FastCallNoKw(PyCodeObject *co, PyObject **args, Py_ssize_t na,
│ │                                                 PyObject *globals) {
│ │      PyFrameObject *f;
│ │      PyThreadState *tstate = __Pyx_PyThreadState_Current;
│ │      PyObject **fastlocals;
│ │      Py_ssize_t i;
│ │      PyObject *result;
│ │ @@ -27375,15 +26596,15 @@
│ │         take builtins without sanity checking them.
│ │         */
│ │      assert(tstate != NULL);
│ │      f = PyFrame_New(tstate, co, globals, NULL);
│ │      if (f == NULL) {
│ │          return NULL;
│ │      }
│ │ -    fastlocals = f->f_localsplus;
│ │ +    fastlocals = __Pyx_PyFrame_GetLocalsplus(f);
│ │      for (i = 0; i < na; i++) {
│ │          Py_INCREF(*args);
│ │          fastlocals[i] = *args++;
│ │      }
│ │      result = PyEval_EvalFrameEx(f,0);
│ │      ++tstate->recursion_depth;
│ │      Py_DECREF(f);
│ │ @@ -27476,38 +26697,38 @@
│ │      Py_LeaveRecursiveCall();
│ │      return result;
│ │  }
│ │  #endif
│ │  #endif
│ │  
│ │  /* PyCFunctionFastCall */
│ │ -      #if CYTHON_FAST_PYCCALL
│ │ +#if CYTHON_FAST_PYCCALL
│ │  static CYTHON_INLINE PyObject * __Pyx_PyCFunction_FastCall(PyObject *func_obj, PyObject **args, Py_ssize_t nargs) {
│ │      PyCFunctionObject *func = (PyCFunctionObject*)func_obj;
│ │      PyCFunction meth = PyCFunction_GET_FUNCTION(func);
│ │      PyObject *self = PyCFunction_GET_SELF(func);
│ │      int flags = PyCFunction_GET_FLAGS(func);
│ │      assert(PyCFunction_Check(func));
│ │ -    assert(METH_FASTCALL == (flags & ~(METH_CLASS | METH_STATIC | METH_COEXIST | METH_KEYWORDS)));
│ │ +    assert(METH_FASTCALL == (flags & ~(METH_CLASS | METH_STATIC | METH_COEXIST | METH_KEYWORDS | METH_STACKLESS)));
│ │      assert(nargs >= 0);
│ │      assert(nargs == 0 || args != NULL);
│ │      /* _PyCFunction_FastCallDict() must not be called with an exception set,
│ │         because it may clear it (directly or indirectly) and so the
│ │         caller loses its exception */
│ │      assert(!PyErr_Occurred());
│ │      if ((PY_VERSION_HEX < 0x030700A0) || unlikely(flags & METH_KEYWORDS)) {
│ │ -        return (*((__Pyx_PyCFunctionFastWithKeywords)meth)) (self, args, nargs, NULL);
│ │ +        return (*((__Pyx_PyCFunctionFastWithKeywords)(void*)meth)) (self, args, nargs, NULL);
│ │      } else {
│ │ -        return (*((__Pyx_PyCFunctionFast)meth)) (self, args, nargs);
│ │ +        return (*((__Pyx_PyCFunctionFast)(void*)meth)) (self, args, nargs);
│ │      }
│ │  }
│ │  #endif
│ │  
│ │  /* KeywordStringCheck */
│ │ -      static int __Pyx_CheckKeywordStrings(
│ │ +static int __Pyx_CheckKeywordStrings(
│ │      PyObject *kwdict,
│ │      const char* function_name,
│ │      int kw_allowed)
│ │  {
│ │      PyObject* key = 0;
│ │      Py_ssize_t pos = 0;
│ │  #if CYTHON_COMPILING_IN_PYPY
│ │ @@ -27539,30 +26760,30 @@
│ │          "%s() got an unexpected keyword argument '%U'",
│ │          function_name, key);
│ │      #endif
│ │      return 0;
│ │  }
│ │  
│ │  /* GetItemInt */
│ │ -      static PyObject *__Pyx_GetItemInt_Generic(PyObject *o, PyObject* j) {
│ │ +static PyObject *__Pyx_GetItemInt_Generic(PyObject *o, PyObject* j) {
│ │      PyObject *r;
│ │      if (!j) return NULL;
│ │      r = PyObject_GetItem(o, j);
│ │      Py_DECREF(j);
│ │      return r;
│ │  }
│ │  static CYTHON_INLINE PyObject *__Pyx_GetItemInt_List_Fast(PyObject *o, Py_ssize_t i,
│ │                                                                CYTHON_NCP_UNUSED int wraparound,
│ │                                                                CYTHON_NCP_UNUSED int boundscheck) {
│ │  #if CYTHON_ASSUME_SAFE_MACROS && !CYTHON_AVOID_BORROWED_REFS
│ │      Py_ssize_t wrapped_i = i;
│ │      if (wraparound & unlikely(i < 0)) {
│ │          wrapped_i += PyList_GET_SIZE(o);
│ │      }
│ │ -    if ((!boundscheck) || likely((0 <= wrapped_i) & (wrapped_i < PyList_GET_SIZE(o)))) {
│ │ +    if ((!boundscheck) || likely(__Pyx_is_valid_index(wrapped_i, PyList_GET_SIZE(o)))) {
│ │          PyObject *r = PyList_GET_ITEM(o, wrapped_i);
│ │          Py_INCREF(r);
│ │          return r;
│ │      }
│ │      return __Pyx_GetItemInt_Generic(o, PyInt_FromSsize_t(i));
│ │  #else
│ │      return PySequence_GetItem(o, i);
│ │ @@ -27572,15 +26793,15 @@
│ │                                                                CYTHON_NCP_UNUSED int wraparound,
│ │                                                                CYTHON_NCP_UNUSED int boundscheck) {
│ │  #if CYTHON_ASSUME_SAFE_MACROS && !CYTHON_AVOID_BORROWED_REFS
│ │      Py_ssize_t wrapped_i = i;
│ │      if (wraparound & unlikely(i < 0)) {
│ │          wrapped_i += PyTuple_GET_SIZE(o);
│ │      }
│ │ -    if ((!boundscheck) || likely((0 <= wrapped_i) & (wrapped_i < PyTuple_GET_SIZE(o)))) {
│ │ +    if ((!boundscheck) || likely(__Pyx_is_valid_index(wrapped_i, PyTuple_GET_SIZE(o)))) {
│ │          PyObject *r = PyTuple_GET_ITEM(o, wrapped_i);
│ │          Py_INCREF(r);
│ │          return r;
│ │      }
│ │      return __Pyx_GetItemInt_Generic(o, PyInt_FromSsize_t(i));
│ │  #else
│ │      return PySequence_GetItem(o, i);
│ │ @@ -27588,23 +26809,23 @@
│ │  }
│ │  static CYTHON_INLINE PyObject *__Pyx_GetItemInt_Fast(PyObject *o, Py_ssize_t i, int is_list,
│ │                                                       CYTHON_NCP_UNUSED int wraparound,
│ │                                                       CYTHON_NCP_UNUSED int boundscheck) {
│ │  #if CYTHON_ASSUME_SAFE_MACROS && !CYTHON_AVOID_BORROWED_REFS && CYTHON_USE_TYPE_SLOTS
│ │      if (is_list || PyList_CheckExact(o)) {
│ │          Py_ssize_t n = ((!wraparound) | likely(i >= 0)) ? i : i + PyList_GET_SIZE(o);
│ │ -        if ((!boundscheck) || (likely((n >= 0) & (n < PyList_GET_SIZE(o))))) {
│ │ +        if ((!boundscheck) || (likely(__Pyx_is_valid_index(n, PyList_GET_SIZE(o))))) {
│ │              PyObject *r = PyList_GET_ITEM(o, n);
│ │              Py_INCREF(r);
│ │              return r;
│ │          }
│ │      }
│ │      else if (PyTuple_CheckExact(o)) {
│ │          Py_ssize_t n = ((!wraparound) | likely(i >= 0)) ? i : i + PyTuple_GET_SIZE(o);
│ │ -        if ((!boundscheck) || likely((n >= 0) & (n < PyTuple_GET_SIZE(o)))) {
│ │ +        if ((!boundscheck) || likely(__Pyx_is_valid_index(n, PyTuple_GET_SIZE(o)))) {
│ │              PyObject *r = PyTuple_GET_ITEM(o, n);
│ │              Py_INCREF(r);
│ │              return r;
│ │          }
│ │      } else {
│ │          PySequenceMethods *m = Py_TYPE(o)->tp_as_sequence;
│ │          if (likely(m && m->sq_item)) {
│ │ @@ -27626,15 +26847,15 @@
│ │          return PySequence_GetItem(o, i);
│ │      }
│ │  #endif
│ │      return __Pyx_GetItemInt_Generic(o, PyInt_FromSsize_t(i));
│ │  }
│ │  
│ │  /* ObjectGetItem */
│ │ -      #if CYTHON_USE_TYPE_SLOTS
│ │ +#if CYTHON_USE_TYPE_SLOTS
│ │  static PyObject *__Pyx_PyObject_GetIndex(PyObject *obj, PyObject* index) {
│ │      PyObject *runerr;
│ │      Py_ssize_t key_value;
│ │      PySequenceMethods *m = Py_TYPE(obj)->tp_as_sequence;
│ │      if (unlikely(!(m && m->sq_item))) {
│ │          PyErr_Format(PyExc_TypeError, "'%.200s' object is not subscriptable", Py_TYPE(obj)->tp_name);
│ │          return NULL;
│ │ @@ -27655,15 +26876,15 @@
│ │          return m->mp_subscript(obj, key);
│ │      }
│ │      return __Pyx_PyObject_GetIndex(obj, key);
│ │  }
│ │  #endif
│ │  
│ │  /* PyObjectCallMethO */
│ │ -      #if CYTHON_COMPILING_IN_CPYTHON
│ │ +#if CYTHON_COMPILING_IN_CPYTHON
│ │  static CYTHON_INLINE PyObject* __Pyx_PyObject_CallMethO(PyObject *func, PyObject *arg) {
│ │      PyObject *self, *result;
│ │      PyCFunction cfunc;
│ │      cfunc = PyCFunction_GET_FUNCTION(func);
│ │      self = PyCFunction_GET_SELF(func);
│ │      if (unlikely(Py_EnterRecursiveCall((char*)" while calling a Python object")))
│ │          return NULL;
│ │ @@ -27674,16 +26895,38 @@
│ │              PyExc_SystemError,
│ │              "NULL result without error in PyObject_Call");
│ │      }
│ │      return result;
│ │  }
│ │  #endif
│ │  
│ │ +/* PyObjectCallNoArg */
│ │ +#if CYTHON_COMPILING_IN_CPYTHON
│ │ +static CYTHON_INLINE PyObject* __Pyx_PyObject_CallNoArg(PyObject *func) {
│ │ +#if CYTHON_FAST_PYCALL
│ │ +    if (PyFunction_Check(func)) {
│ │ +        return __Pyx_PyFunction_FastCall(func, NULL, 0);
│ │ +    }
│ │ +#endif
│ │ +#ifdef __Pyx_CyFunction_USED
│ │ +    if (likely(PyCFunction_Check(func) || __Pyx_CyFunction_Check(func)))
│ │ +#else
│ │ +    if (likely(PyCFunction_Check(func)))
│ │ +#endif
│ │ +    {
│ │ +        if (likely(PyCFunction_GET_FLAGS(func) & METH_NOARGS)) {
│ │ +            return __Pyx_PyObject_CallMethO(func, NULL);
│ │ +        }
│ │ +    }
│ │ +    return __Pyx_PyObject_Call(func, __pyx_empty_tuple, NULL);
│ │ +}
│ │ +#endif
│ │ +
│ │  /* PyObjectCallOneArg */
│ │ -      #if CYTHON_COMPILING_IN_CPYTHON
│ │ +#if CYTHON_COMPILING_IN_CPYTHON
│ │  static PyObject* __Pyx__PyObject_CallOneArg(PyObject *func, PyObject *arg) {
│ │      PyObject *result;
│ │      PyObject *args = PyTuple_New(1);
│ │      if (unlikely(!args)) return NULL;
│ │      Py_INCREF(arg);
│ │      PyTuple_SET_ITEM(args, 0, arg);
│ │      result = __Pyx_PyObject_Call(func, args, NULL);
│ │ @@ -27714,56 +26957,64 @@
│ │      if (unlikely(!args)) return NULL;
│ │      result = __Pyx_PyObject_Call(func, args, NULL);
│ │      Py_DECREF(args);
│ │      return result;
│ │  }
│ │  #endif
│ │  
│ │ -/* PyObjectCallNoArg */
│ │ -      #if CYTHON_COMPILING_IN_CPYTHON
│ │ -static CYTHON_INLINE PyObject* __Pyx_PyObject_CallNoArg(PyObject *func) {
│ │ -#if CYTHON_FAST_PYCALL
│ │ -    if (PyFunction_Check(func)) {
│ │ -        return __Pyx_PyFunction_FastCall(func, NULL, 0);
│ │ -    }
│ │ -#endif
│ │ -#ifdef __Pyx_CyFunction_USED
│ │ -    if (likely(PyCFunction_Check(func) || __Pyx_TypeCheck(func, __pyx_CyFunctionType))) {
│ │ -#else
│ │ -    if (likely(PyCFunction_Check(func))) {
│ │ -#endif
│ │ -        if (likely(PyCFunction_GET_FLAGS(func) & METH_NOARGS)) {
│ │ -            return __Pyx_PyObject_CallMethO(func, NULL);
│ │ -        }
│ │ -    }
│ │ -    return __Pyx_PyObject_Call(func, __pyx_empty_tuple, NULL);
│ │ -}
│ │ -#endif
│ │ -
│ │  /* None */
│ │ -        static CYTHON_INLINE void __Pyx_RaiseUnboundLocalError(const char *varname) {
│ │ +static CYTHON_INLINE void __Pyx_RaiseUnboundLocalError(const char *varname) {
│ │      PyErr_Format(PyExc_UnboundLocalError, "local variable '%s' referenced before assignment", varname);
│ │  }
│ │  
│ │  /* PyObjectSetAttrStr */
│ │ -        #if CYTHON_USE_TYPE_SLOTS
│ │ +#if CYTHON_USE_TYPE_SLOTS
│ │  static CYTHON_INLINE int __Pyx_PyObject_SetAttrStr(PyObject* obj, PyObject* attr_name, PyObject* value) {
│ │      PyTypeObject* tp = Py_TYPE(obj);
│ │      if (likely(tp->tp_setattro))
│ │          return tp->tp_setattro(obj, attr_name, value);
│ │  #if PY_MAJOR_VERSION < 3
│ │      if (likely(tp->tp_setattr))
│ │          return tp->tp_setattr(obj, PyString_AS_STRING(attr_name), value);
│ │  #endif
│ │      return PyObject_SetAttr(obj, attr_name, value);
│ │  }
│ │  #endif
│ │  
│ │ +/* PyObjectCall2Args */
│ │ +static CYTHON_UNUSED PyObject* __Pyx_PyObject_Call2Args(PyObject* function, PyObject* arg1, PyObject* arg2) {
│ │ +    PyObject *args, *result = NULL;
│ │ +    #if CYTHON_FAST_PYCALL
│ │ +    if (PyFunction_Check(function)) {
│ │ +        PyObject *args[2] = {arg1, arg2};
│ │ +        return __Pyx_PyFunction_FastCall(function, args, 2);
│ │ +    }
│ │ +    #endif
│ │ +    #if CYTHON_FAST_PYCCALL
│ │ +    if (__Pyx_PyFastCFunction_Check(function)) {
│ │ +        PyObject *args[2] = {arg1, arg2};
│ │ +        return __Pyx_PyCFunction_FastCall(function, args, 2);
│ │ +    }
│ │ +    #endif
│ │ +    args = PyTuple_New(2);
│ │ +    if (unlikely(!args)) goto done;
│ │ +    Py_INCREF(arg1);
│ │ +    PyTuple_SET_ITEM(args, 0, arg1);
│ │ +    Py_INCREF(arg2);
│ │ +    PyTuple_SET_ITEM(args, 1, arg2);
│ │ +    Py_INCREF(function);
│ │ +    result = __Pyx_PyObject_Call(function, args, NULL);
│ │ +    Py_DECREF(args);
│ │ +    Py_DECREF(function);
│ │ +done:
│ │ +    return result;
│ │ +}
│ │ +
│ │  /* HasAttr */
│ │ -        static CYTHON_INLINE int __Pyx_HasAttr(PyObject *o, PyObject *n) {
│ │ +static CYTHON_INLINE int __Pyx_HasAttr(PyObject *o, PyObject *n) {
│ │      PyObject *r;
│ │      if (unlikely(!__Pyx_PyBaseString_Check(n))) {
│ │          PyErr_SetString(PyExc_TypeError,
│ │                          "hasattr(): attribute name must be string");
│ │          return -1;
│ │      }
│ │      r = __Pyx_GetAttr(o, n);
│ │ @@ -27773,15 +27024,15 @@
│ │      } else {
│ │          Py_DECREF(r);
│ │          return 1;
│ │      }
│ │  }
│ │  
│ │  /* BytesEquals */
│ │ -        static CYTHON_INLINE int __Pyx_PyBytes_Equals(PyObject* s1, PyObject* s2, int equals) {
│ │ +static CYTHON_INLINE int __Pyx_PyBytes_Equals(PyObject* s1, PyObject* s2, int equals) {
│ │  #if CYTHON_COMPILING_IN_PYPY
│ │      return PyObject_RichCompareBool(s1, s2, equals);
│ │  #else
│ │      if (s1 == s2) {
│ │          return (equals == Py_EQ);
│ │      } else if (PyBytes_CheckExact(s1) & PyBytes_CheckExact(s2)) {
│ │          const char *ps1, *ps2;
│ │ @@ -27820,15 +27071,15 @@
│ │          Py_DECREF(py_result);
│ │          return result;
│ │      }
│ │  #endif
│ │  }
│ │  
│ │  /* UnicodeEquals */
│ │ -        static CYTHON_INLINE int __Pyx_PyUnicode_Equals(PyObject* s1, PyObject* s2, int equals) {
│ │ +static CYTHON_INLINE int __Pyx_PyUnicode_Equals(PyObject* s1, PyObject* s2, int equals) {
│ │  #if CYTHON_COMPILING_IN_PYPY
│ │      return PyObject_RichCompareBool(s1, s2, equals);
│ │  #else
│ │  #if PY_MAJOR_VERSION < 3
│ │      PyObject* owned_ref = NULL;
│ │  #endif
│ │      int s1_is_unicode, s2_is_unicode;
│ │ @@ -27899,14 +27150,17 @@
│ │      } else if ((s1 == Py_None) & s2_is_unicode) {
│ │          goto return_ne;
│ │      } else if ((s2 == Py_None) & s1_is_unicode) {
│ │          goto return_ne;
│ │      } else {
│ │          int result;
│ │          PyObject* py_result = PyObject_RichCompare(s1, s2, equals);
│ │ +        #if PY_MAJOR_VERSION < 3
│ │ +        Py_XDECREF(owned_ref);
│ │ +        #endif
│ │          if (!py_result)
│ │              return -1;
│ │          result = __Pyx_PyObject_IsTrue(py_result);
│ │          Py_DECREF(py_result);
│ │          return result;
│ │      }
│ │  return_eq:
│ │ @@ -27919,28 +27173,28 @@
│ │      Py_XDECREF(owned_ref);
│ │      #endif
│ │      return (equals == Py_NE);
│ │  #endif
│ │  }
│ │  
│ │  /* RaiseTooManyValuesToUnpack */
│ │ -        static CYTHON_INLINE void __Pyx_RaiseTooManyValuesError(Py_ssize_t expected) {
│ │ +static CYTHON_INLINE void __Pyx_RaiseTooManyValuesError(Py_ssize_t expected) {
│ │      PyErr_Format(PyExc_ValueError,
│ │                   "too many values to unpack (expected %" CYTHON_FORMAT_SSIZE_T "d)", expected);
│ │  }
│ │  
│ │  /* RaiseNeedMoreValuesToUnpack */
│ │ -        static CYTHON_INLINE void __Pyx_RaiseNeedMoreValuesError(Py_ssize_t index) {
│ │ +static CYTHON_INLINE void __Pyx_RaiseNeedMoreValuesError(Py_ssize_t index) {
│ │      PyErr_Format(PyExc_ValueError,
│ │                   "need more than %" CYTHON_FORMAT_SSIZE_T "d value%.1s to unpack",
│ │                   index, (index == 1) ? "" : "s");
│ │  }
│ │  
│ │  /* IterFinish */
│ │ -        static CYTHON_INLINE int __Pyx_IterFinish(void) {
│ │ +static CYTHON_INLINE int __Pyx_IterFinish(void) {
│ │  #if CYTHON_FAST_THREAD_STATE
│ │      PyThreadState *tstate = __Pyx_PyThreadState_Current;
│ │      PyObject* exc_type = tstate->curexc_type;
│ │      if (unlikely(exc_type)) {
│ │          if (likely(__Pyx_PyErr_GivenExceptionMatches(exc_type, PyExc_StopIteration))) {
│ │              PyObject *exc_value, *exc_tb;
│ │              exc_value = tstate->curexc_value;
│ │ @@ -27967,27 +27221,27 @@
│ │          }
│ │      }
│ │      return 0;
│ │  #endif
│ │  }
│ │  
│ │  /* UnpackItemEndCheck */
│ │ -        static int __Pyx_IternextUnpackEndCheck(PyObject *retval, Py_ssize_t expected) {
│ │ +static int __Pyx_IternextUnpackEndCheck(PyObject *retval, Py_ssize_t expected) {
│ │      if (unlikely(retval)) {
│ │          Py_DECREF(retval);
│ │          __Pyx_RaiseTooManyValuesError(expected);
│ │          return -1;
│ │      } else {
│ │          return __Pyx_IterFinish();
│ │      }
│ │      return 0;
│ │  }
│ │  
│ │  /* Import */
│ │ -        static PyObject *__Pyx_Import(PyObject *name, PyObject *from_list, int level) {
│ │ +static PyObject *__Pyx_Import(PyObject *name, PyObject *from_list, int level) {
│ │      PyObject *empty_list = 0;
│ │      PyObject *module = 0;
│ │      PyObject *global_dict = 0;
│ │      PyObject *empty_dict = 0;
│ │      PyObject *list;
│ │      #if PY_MAJOR_VERSION < 3
│ │      PyObject *py_import;
│ │ @@ -28026,15 +27280,15 @@
│ │          #endif
│ │          if (!module) {
│ │              #if PY_MAJOR_VERSION < 3
│ │              PyObject *py_level = PyInt_FromLong(level);
│ │              if (!py_level)
│ │                  goto bad;
│ │              module = PyObject_CallFunctionObjArgs(py_import,
│ │ -                name, global_dict, empty_dict, list, py_level, NULL);
│ │ +                name, global_dict, empty_dict, list, py_level, (PyObject *)NULL);
│ │              Py_DECREF(py_level);
│ │              #else
│ │              module = PyImport_ImportModuleLevelObject(
│ │                  name, global_dict, empty_dict, list, level);
│ │              #endif
│ │          }
│ │      }
│ │ @@ -28044,29 +27298,29 @@
│ │      #endif
│ │      Py_XDECREF(empty_list);
│ │      Py_XDECREF(empty_dict);
│ │      return module;
│ │  }
│ │  
│ │  /* ImportFrom */
│ │ -        static PyObject* __Pyx_ImportFrom(PyObject* module, PyObject* name) {
│ │ +static PyObject* __Pyx_ImportFrom(PyObject* module, PyObject* name) {
│ │      PyObject* value = __Pyx_PyObject_GetAttrStr(module, name);
│ │      if (unlikely(!value) && PyErr_ExceptionMatches(PyExc_AttributeError)) {
│ │          PyErr_Format(PyExc_ImportError,
│ │          #if PY_MAJOR_VERSION < 3
│ │              "cannot import name %.230s", PyString_AS_STRING(name));
│ │          #else
│ │              "cannot import name %S", name);
│ │          #endif
│ │      }
│ │      return value;
│ │  }
│ │  
│ │  /* PyObject_GenericGetAttrNoDict */
│ │ -        #if CYTHON_USE_TYPE_SLOTS && CYTHON_USE_PYTYPE_LOOKUP && PY_VERSION_HEX < 0x03070000
│ │ +#if CYTHON_USE_TYPE_SLOTS && CYTHON_USE_PYTYPE_LOOKUP && PY_VERSION_HEX < 0x03070000
│ │  static PyObject *__Pyx_RaiseGenericGetAttributeError(PyTypeObject *tp, PyObject *attr_name) {
│ │      PyErr_Format(PyExc_AttributeError,
│ │  #if PY_MAJOR_VERSION >= 3
│ │                   "'%.50s' object has no attribute '%U'",
│ │                   tp->tp_name, attr_name);
│ │  #else
│ │                   "'%.50s' object has no attribute '%.400s'",
│ │ @@ -28098,25 +27352,25 @@
│ │          }
│ │      }
│ │      return descr;
│ │  }
│ │  #endif
│ │  
│ │  /* PyObject_GenericGetAttr */
│ │ -        #if CYTHON_USE_TYPE_SLOTS && CYTHON_USE_PYTYPE_LOOKUP && PY_VERSION_HEX < 0x03070000
│ │ +#if CYTHON_USE_TYPE_SLOTS && CYTHON_USE_PYTYPE_LOOKUP && PY_VERSION_HEX < 0x03070000
│ │  static PyObject* __Pyx_PyObject_GenericGetAttr(PyObject* obj, PyObject* attr_name) {
│ │      if (unlikely(Py_TYPE(obj)->tp_dictoffset)) {
│ │          return PyObject_GenericGetAttr(obj, attr_name);
│ │      }
│ │      return __Pyx_PyObject_GenericGetAttrNoDict(obj, attr_name);
│ │  }
│ │  #endif
│ │  
│ │  /* SetupReduce */
│ │ -        static int __Pyx_setup_reduce_is_named(PyObject* meth, PyObject* name) {
│ │ +static int __Pyx_setup_reduce_is_named(PyObject* meth, PyObject* name) {
│ │    int ret;
│ │    PyObject *name_attr;
│ │    name_attr = __Pyx_PyObject_GetAttrStr(meth, __pyx_n_s_name_2);
│ │    if (likely(name_attr)) {
│ │        ret = PyObject_RichCompareBool(name_attr, name, Py_EQ);
│ │    } else {
│ │        ret = -1;
│ │ @@ -28184,15 +27438,15 @@
│ │      Py_XDECREF(reduce_cython);
│ │      Py_XDECREF(setstate);
│ │      Py_XDECREF(setstate_cython);
│ │      return ret;
│ │  }
│ │  
│ │  /* SetVTable */
│ │ -        static int __Pyx_SetVtable(PyObject *dict, void *vtable) {
│ │ +static int __Pyx_SetVtable(PyObject *dict, void *vtable) {
│ │  #if PY_VERSION_HEX >= 0x02070000
│ │      PyObject *ob = PyCapsule_New(vtable, 0, 0);
│ │  #else
│ │      PyObject *ob = PyCObject_FromVoidPtr(vtable, 0);
│ │  #endif
│ │      if (!ob)
│ │          goto bad;
│ │ @@ -28202,29 +27456,31 @@
│ │      return 0;
│ │  bad:
│ │      Py_XDECREF(ob);
│ │      return -1;
│ │  }
│ │  
│ │  /* CLineInTraceback */
│ │ -        #ifndef CYTHON_CLINE_IN_TRACEBACK
│ │ -static int __Pyx_CLineForTraceback(CYTHON_UNUSED PyThreadState *tstate, int c_line) {
│ │ +#ifndef CYTHON_CLINE_IN_TRACEBACK
│ │ +static int __Pyx_CLineForTraceback(PyThreadState *tstate, int c_line) {
│ │      PyObject *use_cline;
│ │      PyObject *ptype, *pvalue, *ptraceback;
│ │  #if CYTHON_COMPILING_IN_CPYTHON
│ │      PyObject **cython_runtime_dict;
│ │  #endif
│ │      if (unlikely(!__pyx_cython_runtime)) {
│ │          return c_line;
│ │      }
│ │      __Pyx_ErrFetchInState(tstate, &ptype, &pvalue, &ptraceback);
│ │  #if CYTHON_COMPILING_IN_CPYTHON
│ │      cython_runtime_dict = _PyObject_GetDictPtr(__pyx_cython_runtime);
│ │      if (likely(cython_runtime_dict)) {
│ │ -      use_cline = __Pyx_PyDict_GetItemStr(*cython_runtime_dict, __pyx_n_s_cline_in_traceback);
│ │ +        __PYX_PY_DICT_LOOKUP_IF_MODIFIED(
│ │ +            use_cline, *cython_runtime_dict,
│ │ +            __Pyx_PyDict_GetItemStr(*cython_runtime_dict, __pyx_n_s_cline_in_traceback))
│ │      } else
│ │  #endif
│ │      {
│ │        PyObject *use_cline_obj = __Pyx_PyObject_GetAttrStr(__pyx_cython_runtime, __pyx_n_s_cline_in_traceback);
│ │        if (use_cline_obj) {
│ │          use_cline = PyObject_Not(use_cline_obj) ? Py_False : Py_True;
│ │          Py_DECREF(use_cline_obj);
│ │ @@ -28233,24 +27489,24 @@
│ │          use_cline = NULL;
│ │        }
│ │      }
│ │      if (!use_cline) {
│ │          c_line = 0;
│ │          PyObject_SetAttr(__pyx_cython_runtime, __pyx_n_s_cline_in_traceback, Py_False);
│ │      }
│ │ -    else if (PyObject_Not(use_cline) != 0) {
│ │ +    else if (use_cline == Py_False || (use_cline != Py_True && PyObject_Not(use_cline) != 0)) {
│ │          c_line = 0;
│ │      }
│ │      __Pyx_ErrRestoreInState(tstate, ptype, pvalue, ptraceback);
│ │      return c_line;
│ │  }
│ │  #endif
│ │  
│ │  /* CodeObjectCache */
│ │ -        static int __pyx_bisect_code_objects(__Pyx_CodeObjectCacheEntry* entries, int count, int code_line) {
│ │ +static int __pyx_bisect_code_objects(__Pyx_CodeObjectCacheEntry* entries, int count, int code_line) {
│ │      int start = 0, mid = 0, end = count - 1;
│ │      if (end >= 0 && code_line > entries[end].code_line) {
│ │          return count;
│ │      }
│ │      while (start < end) {
│ │          mid = start + (end - start) / 2;
│ │          if (code_line < entries[mid].code_line) {
│ │ @@ -28322,15 +27578,15 @@
│ │      entries[pos].code_line = code_line;
│ │      entries[pos].code_object = code_object;
│ │      __pyx_code_cache.count++;
│ │      Py_INCREF(code_object);
│ │  }
│ │  
│ │  /* AddTraceback */
│ │ -        #include "compile.h"
│ │ +#include "compile.h"
│ │  #include "frameobject.h"
│ │  #include "traceback.h"
│ │  static PyCodeObject* __Pyx_CreateCodeObjectForTraceback(
│ │              const char *funcname, int c_line,
│ │              int py_line, const char *filename) {
│ │      PyCodeObject *py_code = 0;
│ │      PyObject *py_srcfile = 0;
│ │ @@ -28407,16 +27663,16 @@
│ │      PyTraceBack_Here(py_frame);
│ │  bad:
│ │      Py_XDECREF(py_code);
│ │      Py_XDECREF(py_frame);
│ │  }
│ │  
│ │  /* CIntToPy */
│ │ -        static CYTHON_INLINE PyObject* __Pyx_PyInt_From_int(int value) {
│ │ -    const int neg_one = (int) -1, const_zero = (int) 0;
│ │ +static CYTHON_INLINE PyObject* __Pyx_PyInt_From_int(int value) {
│ │ +    const int neg_one = (int) ((int) 0 - (int) 1), const_zero = (int) 0;
│ │      const int is_unsigned = neg_one > const_zero;
│ │      if (is_unsigned) {
│ │          if (sizeof(int) < sizeof(long)) {
│ │              return PyInt_FromLong((long) value);
│ │          } else if (sizeof(int) <= sizeof(unsigned long)) {
│ │              return PyLong_FromUnsignedLong((unsigned long) value);
│ │  #ifdef HAVE_LONG_LONG
│ │ @@ -28438,15 +27694,15 @@
│ │          unsigned char *bytes = (unsigned char *)&value;
│ │          return _PyLong_FromByteArray(bytes, sizeof(int),
│ │                                       little, !is_unsigned);
│ │      }
│ │  }
│ │  
│ │  /* CIntFromPyVerify */
│ │ -        #define __PYX_VERIFY_RETURN_INT(target_type, func_type, func_value)\
│ │ +#define __PYX_VERIFY_RETURN_INT(target_type, func_type, func_value)\
│ │      __PYX__VERIFY_RETURN_INT(target_type, func_type, func_value, 0)
│ │  #define __PYX_VERIFY_RETURN_INT_EXC(target_type, func_type, func_value)\
│ │      __PYX__VERIFY_RETURN_INT(target_type, func_type, func_value, 1)
│ │  #define __PYX__VERIFY_RETURN_INT(target_type, func_type, func_value, exc)\
│ │      {\
│ │          func_type value = func_value;\
│ │          if (sizeof(target_type) < sizeof(func_type)) {\
│ │ @@ -28460,16 +27716,16 @@
│ │                      goto raise_overflow;\
│ │              }\
│ │          }\
│ │          return (target_type) value;\
│ │      }
│ │  
│ │  /* CIntToPy */
│ │ -        static CYTHON_INLINE PyObject* __Pyx_PyInt_From_long(long value) {
│ │ -    const long neg_one = (long) -1, const_zero = (long) 0;
│ │ +static CYTHON_INLINE PyObject* __Pyx_PyInt_From_long(long value) {
│ │ +    const long neg_one = (long) ((long) 0 - (long) 1), const_zero = (long) 0;
│ │      const int is_unsigned = neg_one > const_zero;
│ │      if (is_unsigned) {
│ │          if (sizeof(long) < sizeof(long)) {
│ │              return PyInt_FromLong((long) value);
│ │          } else if (sizeof(long) <= sizeof(unsigned long)) {
│ │              return PyLong_FromUnsignedLong((unsigned long) value);
│ │  #ifdef HAVE_LONG_LONG
│ │ @@ -28491,16 +27747,16 @@
│ │          unsigned char *bytes = (unsigned char *)&value;
│ │          return _PyLong_FromByteArray(bytes, sizeof(long),
│ │                                       little, !is_unsigned);
│ │      }
│ │  }
│ │  
│ │  /* CIntFromPy */
│ │ -        static CYTHON_INLINE int __Pyx_PyInt_As_int(PyObject *x) {
│ │ -    const int neg_one = (int) -1, const_zero = (int) 0;
│ │ +static CYTHON_INLINE int __Pyx_PyInt_As_int(PyObject *x) {
│ │ +    const int neg_one = (int) ((int) 0 - (int) 1), const_zero = (int) 0;
│ │      const int is_unsigned = neg_one > const_zero;
│ │  #if PY_MAJOR_VERSION < 3
│ │      if (likely(PyInt_Check(x))) {
│ │          if (sizeof(int) < sizeof(long)) {
│ │              __PYX_VERIFY_RETURN_INT(int, long, PyInt_AS_LONG(x))
│ │          } else {
│ │              long val = PyInt_AS_LONG(x);
│ │ @@ -28680,16 +27936,16 @@
│ │  raise_neg_overflow:
│ │      PyErr_SetString(PyExc_OverflowError,
│ │          "can't convert negative value to int");
│ │      return (int) -1;
│ │  }
│ │  
│ │  /* CIntFromPy */
│ │ -        static CYTHON_INLINE long __Pyx_PyInt_As_long(PyObject *x) {
│ │ -    const long neg_one = (long) -1, const_zero = (long) 0;
│ │ +static CYTHON_INLINE long __Pyx_PyInt_As_long(PyObject *x) {
│ │ +    const long neg_one = (long) ((long) 0 - (long) 1), const_zero = (long) 0;
│ │      const int is_unsigned = neg_one > const_zero;
│ │  #if PY_MAJOR_VERSION < 3
│ │      if (likely(PyInt_Check(x))) {
│ │          if (sizeof(long) < sizeof(long)) {
│ │              __PYX_VERIFY_RETURN_INT(long, long, PyInt_AS_LONG(x))
│ │          } else {
│ │              long val = PyInt_AS_LONG(x);
│ │ @@ -28869,15 +28125,15 @@
│ │  raise_neg_overflow:
│ │      PyErr_SetString(PyExc_OverflowError,
│ │          "can't convert negative value to long");
│ │      return (long) -1;
│ │  }
│ │  
│ │  /* FastTypeChecks */
│ │ -        #if CYTHON_COMPILING_IN_CPYTHON
│ │ +#if CYTHON_COMPILING_IN_CPYTHON
│ │  static int __Pyx_InBases(PyTypeObject *a, PyTypeObject *b) {
│ │      while (a) {
│ │          a = a->tp_base;
│ │          if (a == b)
│ │              return 1;
│ │      }
│ │      return b == &PyBaseObject_Type;
│ │ @@ -28924,32 +28180,60 @@
│ │      int res = exc_type1 ? __Pyx_IsSubtype((PyTypeObject*)err, (PyTypeObject*)exc_type1) : 0;
│ │      if (!res) {
│ │          res = __Pyx_IsSubtype((PyTypeObject*)err, (PyTypeObject*)exc_type2);
│ │      }
│ │      return res;
│ │  }
│ │  #endif
│ │ +static int __Pyx_PyErr_GivenExceptionMatchesTuple(PyObject *exc_type, PyObject *tuple) {
│ │ +    Py_ssize_t i, n;
│ │ +    assert(PyExceptionClass_Check(exc_type));
│ │ +    n = PyTuple_GET_SIZE(tuple);
│ │ +#if PY_MAJOR_VERSION >= 3
│ │ +    for (i=0; i<n; i++) {
│ │ +        if (exc_type == PyTuple_GET_ITEM(tuple, i)) return 1;
│ │ +    }
│ │ +#endif
│ │ +    for (i=0; i<n; i++) {
│ │ +        PyObject *t = PyTuple_GET_ITEM(tuple, i);
│ │ +        #if PY_MAJOR_VERSION < 3
│ │ +        if (likely(exc_type == t)) return 1;
│ │ +        #endif
│ │ +        if (likely(PyExceptionClass_Check(t))) {
│ │ +            if (__Pyx_inner_PyErr_GivenExceptionMatches2(exc_type, NULL, t)) return 1;
│ │ +        } else {
│ │ +        }
│ │ +    }
│ │ +    return 0;
│ │ +}
│ │  static CYTHON_INLINE int __Pyx_PyErr_GivenExceptionMatches(PyObject *err, PyObject* exc_type) {
│ │      if (likely(err == exc_type)) return 1;
│ │      if (likely(PyExceptionClass_Check(err))) {
│ │ -        return __Pyx_inner_PyErr_GivenExceptionMatches2(err, NULL, exc_type);
│ │ +        if (likely(PyExceptionClass_Check(exc_type))) {
│ │ +            return __Pyx_inner_PyErr_GivenExceptionMatches2(err, NULL, exc_type);
│ │ +        } else if (likely(PyTuple_Check(exc_type))) {
│ │ +            return __Pyx_PyErr_GivenExceptionMatchesTuple(err, exc_type);
│ │ +        } else {
│ │ +        }
│ │      }
│ │      return PyErr_GivenExceptionMatches(err, exc_type);
│ │  }
│ │  static CYTHON_INLINE int __Pyx_PyErr_GivenExceptionMatches2(PyObject *err, PyObject *exc_type1, PyObject *exc_type2) {
│ │ +    assert(PyExceptionClass_Check(exc_type1));
│ │ +    assert(PyExceptionClass_Check(exc_type2));
│ │      if (likely(err == exc_type1 || err == exc_type2)) return 1;
│ │      if (likely(PyExceptionClass_Check(err))) {
│ │          return __Pyx_inner_PyErr_GivenExceptionMatches2(err, exc_type1, exc_type2);
│ │      }
│ │      return (PyErr_GivenExceptionMatches(err, exc_type1) || PyErr_GivenExceptionMatches(err, exc_type2));
│ │  }
│ │  #endif
│ │  
│ │  /* CheckBinaryVersion */
│ │ -        static int __Pyx_check_binary_version(void) {
│ │ +static int __Pyx_check_binary_version(void) {
│ │      char ctversion[4], rtversion[4];
│ │      PyOS_snprintf(ctversion, 4, "%d.%d", PY_MAJOR_VERSION, PY_MINOR_VERSION);
│ │      PyOS_snprintf(rtversion, 4, "%s", Py_GetVersion());
│ │      if (ctversion[0] != rtversion[0] || ctversion[2] != rtversion[2]) {
│ │          char message[200];
│ │          PyOS_snprintf(message, sizeof(message),
│ │                        "compiletime version %s of module '%.100s' "
│ │ @@ -28957,15 +28241,15 @@
│ │                        ctversion, __Pyx_MODULE_NAME, rtversion);
│ │          return PyErr_WarnEx(NULL, message, 1);
│ │      }
│ │      return 0;
│ │  }
│ │  
│ │  /* InitStrings */
│ │ -        static int __Pyx_InitStrings(__Pyx_StringTabEntry *t) {
│ │ +static int __Pyx_InitStrings(__Pyx_StringTabEntry *t) {
│ │      while (t->p) {
│ │          #if PY_MAJOR_VERSION < 3
│ │          if (t->is_unicode) {
│ │              *t->p = PyUnicode_DecodeUTF8(t->s, t->n - 1, NULL);
│ │          } else if (t->intern) {
│ │              *t->p = PyString_InternFromString(t->s);
│ │          } else {
│ │ @@ -29066,14 +28350,21 @@
│ │      }
│ │  }
│ │  static CYTHON_INLINE int __Pyx_PyObject_IsTrue(PyObject* x) {
│ │     int is_true = x == Py_True;
│ │     if (is_true | (x == Py_False) | (x == Py_None)) return is_true;
│ │     else return PyObject_IsTrue(x);
│ │  }
│ │ +static CYTHON_INLINE int __Pyx_PyObject_IsTrueAndDecref(PyObject* x) {
│ │ +    int retval;
│ │ +    if (unlikely(!x)) return -1;
│ │ +    retval = __Pyx_PyObject_IsTrue(x);
│ │ +    Py_DECREF(x);
│ │ +    return retval;
│ │ +}
│ │  static PyObject* __Pyx_PyNumber_IntOrLongWrongResultType(PyObject* result, const char* type_name) {
│ │  #if PY_MAJOR_VERSION >= 3
│ │      if (PyLong_Check(result)) {
│ │          if (PyErr_WarnFormat(PyExc_DeprecationWarning, 1,
│ │                  "__int__ returned non-int (type %.200s).  "
│ │                  "The ability to return an instance of a strict subclass of int "
│ │                  "is deprecated, and may be removed in a future version of Python.",
│ │ @@ -29143,15 +28434,15 @@
│ │    Py_ssize_t ival;
│ │    PyObject *x;
│ │  #if PY_MAJOR_VERSION < 3
│ │    if (likely(PyInt_CheckExact(b))) {
│ │      if (sizeof(Py_ssize_t) >= sizeof(long))
│ │          return PyInt_AS_LONG(b);
│ │      else
│ │ -        return PyInt_AsSsize_t(x);
│ │ +        return PyInt_AsSsize_t(b);
│ │    }
│ │  #endif
│ │    if (likely(PyLong_CheckExact(b))) {
│ │      #if CYTHON_USE_PYLONG_INTERNALS
│ │      const digit* digits = ((PyLongObject*)b)->ob_digit;
│ │      const Py_ssize_t size = Py_SIZE(b);
│ │      if (likely(__Pyx_sst_abs(size) <= 1)) {
│ │   --- PyYAML-3.13/tests/lib3/test_constructor.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_constructor.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_reader.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_reader.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/examples/pygments-lexer/yaml.py
│ ├── +++ PyYAML-5.1/examples/pygments-lexer/yaml.py
│ │┄ Files similar despite different names (score: 1, lower is more similar)
│ │ @@ -213,15 +213,15 @@
│ │                  'ignored-line'),
│ │          ],
│ │  
│ │          # block scalar indicators and indentation spaces
│ │          'indentation': [
│ │              # trailing whitespaces are ignored
│ │              (r'[ ]*$', something(Text.Blank), '#pop:2'),
│ │ -            # whitespaces preceeding block collection indicators
│ │ +            # whitespaces preceding block collection indicators
│ │              (r'[ ]+(?=[?:-](?:[ ]|$))', save_indent(Text.Indent)),
│ │              # block collection indicators
│ │              (r'[?:-](?=[ ]|$)', set_indent(Punctuation.Indicator)),
│ │              # the beginning a block line
│ │              (r'[ ]*', save_indent(Text.Indent), '#pop'),
│ │          ],
│ │   --- PyYAML-3.13/tests/data/sequences.events
│ ├── +++ PyYAML-5.1/tests/data/sequences.events
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/resolver.data
│ ├── +++ PyYAML-5.1/tests/data/resolver.data
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_input_output.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_input_output.py
│ │┄ Files similar despite different names (score: 26, lower is more similar)
│ │ @@ -1,47 +1,47 @@
│ │  
│ │  import yaml
│ │  import codecs, io, tempfile, os, os.path
│ │  
│ │  def test_unicode_input(unicode_filename, verbose=False):
│ │      data = open(unicode_filename, 'rb').read().decode('utf-8')
│ │      value = ' '.join(data.split())
│ │ -    output = yaml.load(data)
│ │ +    output = yaml.full_load(data)
│ │      assert output == value, (output, value)
│ │ -    output = yaml.load(io.StringIO(data))
│ │ +    output = yaml.full_load(io.StringIO(data))
│ │      assert output == value, (output, value)
│ │      for input in [data.encode('utf-8'),
│ │                      codecs.BOM_UTF8+data.encode('utf-8'),
│ │                      codecs.BOM_UTF16_BE+data.encode('utf-16-be'),
│ │                      codecs.BOM_UTF16_LE+data.encode('utf-16-le')]:
│ │          if verbose:
│ │              print("INPUT:", repr(input[:10]), "...")
│ │ -        output = yaml.load(input)
│ │ +        output = yaml.full_load(input)
│ │          assert output == value, (output, value)
│ │ -        output = yaml.load(io.BytesIO(input))
│ │ +        output = yaml.full_load(io.BytesIO(input))
│ │          assert output == value, (output, value)
│ │  
│ │  test_unicode_input.unittest = ['.unicode']
│ │  
│ │  def test_unicode_input_errors(unicode_filename, verbose=False):
│ │      data = open(unicode_filename, 'rb').read().decode('utf-8')
│ │ -    for input in [data.encode('latin1', 'ignore'),
│ │ -                    data.encode('utf-16-be'), data.encode('utf-16-le'),
│ │ -                    codecs.BOM_UTF8+data.encode('utf-16-be'),
│ │ -                    codecs.BOM_UTF16_BE+data.encode('utf-16-le'),
│ │ -                    codecs.BOM_UTF16_LE+data.encode('utf-8')+b'!']:
│ │ +    for input in [data.encode('utf-16-be'),
│ │ +            data.encode('utf-16-le'),
│ │ +            codecs.BOM_UTF8+data.encode('utf-16-be'),
│ │ +            codecs.BOM_UTF8+data.encode('utf-16-le')]:
│ │ +
│ │          try:
│ │ -            yaml.load(input)
│ │ +            yaml.full_load(input)
│ │          except yaml.YAMLError as exc:
│ │              if verbose:
│ │                  print(exc)
│ │          else:
│ │              raise AssertionError("expected an exception")
│ │          try:
│ │ -            yaml.load(io.BytesIO(input))
│ │ +            yaml.full_load(io.BytesIO(input))
│ │          except yaml.YAMLError as exc:
│ │              if verbose:
│ │                  print(exc)
│ │          else:
│ │              raise AssertionError("expected an exception")
│ │  
│ │  test_unicode_input_errors.unittest = ['.unicode']
│ │ @@ -71,28 +71,15 @@
│ │                      raise AssertionError("expected an exception")
│ │              else:
│ │                  yaml.dump(value, stream, encoding=encoding, allow_unicode=allow_unicode)
│ │                  data4 = stream.getvalue()
│ │                  if verbose:
│ │                      print("BYTES:", data4[:50])
│ │                  data4 = data4.decode(encoding)
│ │ -            for copy in [data1, data2, data3, data4]:
│ │ -                if copy is None:
│ │ -                    continue
│ │ -                assert isinstance(copy, str)
│ │ -                if allow_unicode:
│ │ -                    try:
│ │ -                        copy[4:].encode('ascii')
│ │ -                    except UnicodeEncodeError as exc:
│ │ -                        if verbose:
│ │ -                            print(exc)
│ │ -                    else:
│ │ -                        raise AssertionError("expected an exception")
│ │ -                else:
│ │ -                    copy[4:].encode('ascii')
│ │ +
│ │              assert isinstance(data1, str), (type(data1), encoding)
│ │              assert isinstance(data2, str), (type(data2), encoding)
│ │  
│ │  test_unicode_output.unittest = ['.unicode']
│ │  
│ │  def test_file_output(unicode_filename, verbose=False):
│ │      data = open(unicode_filename, 'rb').read().decode('utf-8')
│ │ @@ -143,8 +130,7 @@
│ │              output2.decode(encoding)
│ │  
│ │  test_unicode_transfer.unittest = ['.unicode']
│ │  
│ │  if __name__ == '__main__':
│ │      import test_appliance
│ │      test_appliance.run(globals())
│ │ -
│ │   --- PyYAML-3.13/lib3/yaml/cyaml.py
│ ├── +++ PyYAML-5.1/lib/yaml/dumper.py
│ │┄ Files similar despite different names (score: 51, lower is more similar)
│ │ @@ -1,85 +1,62 @@
│ │  
│ │ -__all__ = ['CBaseLoader', 'CSafeLoader', 'CLoader',
│ │ -        'CBaseDumper', 'CSafeDumper', 'CDumper']
│ │ +__all__ = ['BaseDumper', 'SafeDumper', 'Dumper']
│ │  
│ │ -from _yaml import CParser, CEmitter
│ │ +from emitter import *
│ │ +from serializer import *
│ │ +from representer import *
│ │ +from resolver import *
│ │  
│ │ -from .constructor import *
│ │ -
│ │ -from .serializer import *
│ │ -from .representer import *
│ │ -
│ │ -from .resolver import *
│ │ -
│ │ -class CBaseLoader(CParser, BaseConstructor, BaseResolver):
│ │ -
│ │ -    def __init__(self, stream):
│ │ -        CParser.__init__(self, stream)
│ │ -        BaseConstructor.__init__(self)
│ │ -        BaseResolver.__init__(self)
│ │ -
│ │ -class CSafeLoader(CParser, SafeConstructor, Resolver):
│ │ -
│ │ -    def __init__(self, stream):
│ │ -        CParser.__init__(self, stream)
│ │ -        SafeConstructor.__init__(self)
│ │ -        Resolver.__init__(self)
│ │ -
│ │ -class CLoader(CParser, Constructor, Resolver):
│ │ -
│ │ -    def __init__(self, stream):
│ │ -        CParser.__init__(self, stream)
│ │ -        Constructor.__init__(self)
│ │ -        Resolver.__init__(self)
│ │ -
│ │ -class CBaseDumper(CEmitter, BaseRepresenter, BaseResolver):
│ │ +class BaseDumper(Emitter, Serializer, BaseRepresenter, BaseResolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ -        CEmitter.__init__(self, stream, canonical=canonical,
│ │ -                indent=indent, width=width, encoding=encoding,
│ │ -                allow_unicode=allow_unicode, line_break=line_break,
│ │ +            version=None, tags=None, sort_keys=True):
│ │ +        Emitter.__init__(self, stream, canonical=canonical,
│ │ +                indent=indent, width=width,
│ │ +                allow_unicode=allow_unicode, line_break=line_break)
│ │ +        Serializer.__init__(self, encoding=encoding,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          Representer.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │  
│ │ -class CSafeDumper(CEmitter, SafeRepresenter, Resolver):
│ │ +class SafeDumper(Emitter, Serializer, SafeRepresenter, Resolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ -        CEmitter.__init__(self, stream, canonical=canonical,
│ │ -                indent=indent, width=width, encoding=encoding,
│ │ -                allow_unicode=allow_unicode, line_break=line_break,
│ │ +            version=None, tags=None, sort_keys=True):
│ │ +        Emitter.__init__(self, stream, canonical=canonical,
│ │ +                indent=indent, width=width,
│ │ +                allow_unicode=allow_unicode, line_break=line_break)
│ │ +        Serializer.__init__(self, encoding=encoding,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          SafeRepresenter.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │  
│ │ -class CDumper(CEmitter, Serializer, Representer, Resolver):
│ │ +class Dumper(Emitter, Serializer, Representer, Resolver):
│ │  
│ │      def __init__(self, stream,
│ │ -            default_style=None, default_flow_style=None,
│ │ +            default_style=None, default_flow_style=False,
│ │              canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None,
│ │              encoding=None, explicit_start=None, explicit_end=None,
│ │ -            version=None, tags=None):
│ │ -        CEmitter.__init__(self, stream, canonical=canonical,
│ │ -                indent=indent, width=width, encoding=encoding,
│ │ -                allow_unicode=allow_unicode, line_break=line_break,
│ │ +            version=None, tags=None, sort_keys=True):
│ │ +        Emitter.__init__(self, stream, canonical=canonical,
│ │ +                indent=indent, width=width,
│ │ +                allow_unicode=allow_unicode, line_break=line_break)
│ │ +        Serializer.__init__(self, encoding=encoding,
│ │                  explicit_start=explicit_start, explicit_end=explicit_end,
│ │                  version=version, tags=tags)
│ │          Representer.__init__(self, default_style=default_style,
│ │ -                default_flow_style=default_flow_style)
│ │ +                default_flow_style=default_flow_style, sort_keys=sort_keys)
│ │          Resolver.__init__(self)
│ │   --- PyYAML-3.13/lib3/yaml/error.py
│ ├── +++ PyYAML-5.1/lib3/yaml/error.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/reader.py
│ ├── +++ PyYAML-5.1/lib/yaml/reader.py
│ │┄ Files similar despite different names (score: 9, lower is more similar)
│ │ @@ -15,15 +15,17 @@
│ │  #   reader.index - the number of the current character.
│ │  #   reader.line, stream.column - the line and the column of the current character.
│ │  
│ │  __all__ = ['Reader', 'ReaderError']
│ │  
│ │  from error import YAMLError, Mark
│ │  
│ │ -import codecs, re
│ │ +import codecs, re, sys
│ │ +
│ │ +has_ucs4 = sys.maxunicode > 0xffff
│ │  
│ │  class ReaderError(YAMLError):
│ │  
│ │      def __init__(self, name, position, character, encoding, reason):
│ │          self.name = name
│ │          self.character = character
│ │          self.position = position
│ │ @@ -130,15 +132,18 @@
│ │                  self.raw_decode = codecs.utf_16_be_decode
│ │                  self.encoding = 'utf-16-be'
│ │              else:
│ │                  self.raw_decode = codecs.utf_8_decode
│ │                  self.encoding = 'utf-8'
│ │          self.update(1)
│ │  
│ │ -    NON_PRINTABLE = re.compile(u'[^\x09\x0A\x0D\x20-\x7E\x85\xA0-\uD7FF\uE000-\uFFFD]')
│ │ +    if has_ucs4:
│ │ +        NON_PRINTABLE = re.compile(u'[^\x09\x0A\x0D\x20-\x7E\x85\xA0-\uD7FF\uE000-\uFFFD\U00010000-\U0010ffff]')
│ │ +    else:
│ │ +        NON_PRINTABLE = re.compile(u'[^\x09\x0A\x0D\x20-\x7E\x85\xA0-\uD7FF\uE000-\uFFFD]')
│ │      def check_printable(self, data):
│ │          match = self.NON_PRINTABLE.search(data)
│ │          if match:
│ │              character = match.group()
│ │              position = self.index+(len(self.buffer)-self.pointer)+match.start()
│ │              raise ReaderError(self.name, position, ord(character),
│ │                      'unicode', "special characters are not allowed")
│ │ @@ -177,14 +182,7 @@
│ │      def update_raw(self, size=1024):
│ │          data = self.stream.read(size)
│ │          if data:
│ │              self.raw_buffer += data
│ │              self.stream_pointer += len(data)
│ │          else:
│ │              self.eof = True
│ │ -
│ │ -#try:
│ │ -#    import psyco
│ │ -#    psyco.bind(Reader)
│ │ -#except ImportError:
│ │ -#    pass
│ │ -
│ │   --- PyYAML-3.13/lib3/yaml/representer.py
│ ├── +++ PyYAML-5.1/lib3/yaml/representer.py
│ │┄ Files similar despite different names (score: 7, lower is more similar)
│ │ @@ -11,16 +11,17 @@
│ │      pass
│ │  
│ │  class BaseRepresenter:
│ │  
│ │      yaml_representers = {}
│ │      yaml_multi_representers = {}
│ │  
│ │ -    def __init__(self, default_style=None, default_flow_style=None):
│ │ +    def __init__(self, default_style=None, default_flow_style=False, sort_keys=True):
│ │          self.default_style = default_style
│ │ +        self.sort_keys = sort_keys
│ │          self.default_flow_style = default_flow_style
│ │          self.represented_objects = {}
│ │          self.object_keeper = []
│ │          self.alias_key = None
│ │  
│ │      def represent(self, data):
│ │          node = self.represent_data(data)
│ │ @@ -103,18 +104,19 @@
│ │          value = []
│ │          node = MappingNode(tag, value, flow_style=flow_style)
│ │          if self.alias_key is not None:
│ │              self.represented_objects[self.alias_key] = node
│ │          best_style = True
│ │          if hasattr(mapping, 'items'):
│ │              mapping = list(mapping.items())
│ │ -            try:
│ │ -                mapping = sorted(mapping)
│ │ -            except TypeError:
│ │ -                pass
│ │ +            if self.sort_keys:
│ │ +                try:
│ │ +                    mapping = sorted(mapping)
│ │ +                except TypeError:
│ │ +                    pass
│ │          for item_key, item_value in mapping:
│ │              node_key = self.represent_data(item_key)
│ │              node_value = self.represent_data(item_value)
│ │              if not (isinstance(node_key, ScalarNode) and not node_key.style):
│ │                  best_style = False
│ │              if not (isinstance(node_value, ScalarNode) and not node_value.style):
│ │                  best_style = False
│ │ @@ -222,15 +224,15 @@
│ │          if hasattr(data, '__getstate__'):
│ │              state = data.__getstate__()
│ │          else:
│ │              state = data.__dict__.copy()
│ │          return self.represent_mapping(tag, state, flow_style=flow_style)
│ │  
│ │      def represent_undefined(self, data):
│ │ -        raise RepresenterError("cannot represent an object: %s" % data)
│ │ +        raise RepresenterError("cannot represent an object", data)
│ │  
│ │  SafeRepresenter.add_representer(type(None),
│ │          SafeRepresenter.represent_none)
│ │  
│ │  SafeRepresenter.add_representer(str,
│ │          SafeRepresenter.represent_str)
│ │  
│ │ @@ -312,15 +314,15 @@
│ │          if cls in copyreg.dispatch_table:
│ │              reduce = copyreg.dispatch_table[cls](data)
│ │          elif hasattr(data, '__reduce_ex__'):
│ │              reduce = data.__reduce_ex__(2)
│ │          elif hasattr(data, '__reduce__'):
│ │              reduce = data.__reduce__()
│ │          else:
│ │ -            raise RepresenterError("cannot represent object: %r" % data)
│ │ +            raise RepresenterError("cannot represent an object", data)
│ │          reduce = (list(reduce)+[None]*5)[:5]
│ │          function, args, state, listitems, dictitems = reduce
│ │          args = list(args)
│ │          if state is None:
│ │              state = {}
│ │          if listitems is not None:
│ │              listitems = list(listitems)
│ │   --- PyYAML-3.13/tests/lib3/test_appliance.py
│ ├── +++ PyYAML-5.1/tests/lib/test_appliance.py
│ │┄ Files similar despite different names (score: 30, lower is more similar)
│ │ @@ -1,34 +1,41 @@
│ │  
│ │  import sys, os, os.path, types, traceback, pprint
│ │  
│ │  DATA = 'tests/data'
│ │  
│ │ +has_ucs4 = sys.maxunicode > 0xffff
│ │ +
│ │  def find_test_functions(collections):
│ │      if not isinstance(collections, list):
│ │          collections = [collections]
│ │      functions = []
│ │      for collection in collections:
│ │          if not isinstance(collection, dict):
│ │              collection = vars(collection)
│ │ -        for key in sorted(collection):
│ │ +        keys = collection.keys()
│ │ +        keys.sort()
│ │ +        for key in keys:
│ │              value = collection[key]
│ │              if isinstance(value, types.FunctionType) and hasattr(value, 'unittest'):
│ │                  functions.append(value)
│ │      return functions
│ │  
│ │  def find_test_filenames(directory):
│ │      filenames = {}
│ │      for filename in os.listdir(directory):
│ │          if os.path.isfile(os.path.join(directory, filename)):
│ │              base, ext = os.path.splitext(filename)
│ │ -            if base.endswith('-py2'):
│ │ +            if base.endswith('-py3'):
│ │ +                continue
│ │ +            if not has_ucs4 and base.find('-ucs4-') > -1:
│ │                  continue
│ │              filenames.setdefault(base, []).append(ext)
│ │ -    filenames = sorted(filenames.items())
│ │ +    filenames = filenames.items()
│ │ +    filenames.sort()
│ │      return filenames
│ │  
│ │  def parse_arguments(args):
│ │      if args is None:
│ │          args = sys.argv[1:]
│ │      verbose = False
│ │      if '-v' in args:
│ │ @@ -47,21 +54,24 @@
│ │      include_filenames = []
│ │      include_filenames.extend(args)
│ │      if 'YAML_TEST_FILENAMES' in os.environ:
│ │          include_filenames.extend(os.environ['YAML_TEST_FILENAMES'].split())
│ │      return include_functions, include_filenames, verbose
│ │  
│ │  def execute(function, filenames, verbose):
│ │ -    name = function.__name__
│ │ +    if hasattr(function, 'unittest_name'):
│ │ +        name = function.unittest_name
│ │ +    else:
│ │ +        name = function.func_name
│ │      if verbose:
│ │          sys.stdout.write('='*75+'\n')
│ │          sys.stdout.write('%s(%s)...\n' % (name, ', '.join(filenames)))
│ │      try:
│ │          function(verbose=verbose, *filenames)
│ │ -    except Exception as exc:
│ │ +    except Exception, exc:
│ │          info = sys.exc_info()
│ │          if isinstance(exc, AssertionError):
│ │              kind = 'FAILURE'
│ │          else:
│ │              kind = 'ERROR'
│ │          if verbose:
│ │              traceback.print_exc(limit=1, file=sys.stdout)
│ │ @@ -99,15 +109,15 @@
│ │              sys.stdout.write('%s: see below\n' % info[0].__name__)
│ │              sys.stdout.write('~'*75+'\n')
│ │              for arg in info[1].args:
│ │                  pprint.pprint(arg, stream=sys.stdout)
│ │          for filename in filenames:
│ │              sys.stdout.write('-'*75+'\n')
│ │              sys.stdout.write('%s:\n' % filename)
│ │ -            data = open(filename, 'r', errors='replace').read()
│ │ +            data = open(filename, 'rb').read()
│ │              sys.stdout.write(data)
│ │              if data and data[-1] != '\n':
│ │                  sys.stdout.write('\n')
│ │      sys.stdout.write('='*75+'\n')
│ │      sys.stdout.write('TESTS: %s\n' % total)
│ │      if failures:
│ │          sys.stdout.write('FAILURES: %s\n' % failures)
│ │ @@ -117,15 +127,15 @@
│ │  
│ │  def run(collections, args=None):
│ │      test_functions = find_test_functions(collections)
│ │      test_filenames = find_test_filenames(DATA)
│ │      include_functions, include_filenames, verbose = parse_arguments(args)
│ │      results = []
│ │      for function in test_functions:
│ │ -        if include_functions and function.__name__ not in include_functions:
│ │ +        if include_functions and function.func_name not in include_functions:
│ │              continue
│ │          if function.unittest:
│ │              for base, exts in test_filenames:
│ │                  if include_filenames and base not in include_filenames:
│ │                      continue
│ │                  filenames = []
│ │                  for ext in function.unittest:
│ │   --- PyYAML-3.13/lib/yaml/composer.py
│ ├── +++ PyYAML-5.1/lib/yaml/composer.py
│ │┄ Files similar despite different names (score: 34, lower is more similar)
│ │ @@ -68,17 +68,17 @@
│ │                  raise ComposerError(None, None, "found undefined alias %r"
│ │                          % anchor.encode('utf-8'), event.start_mark)
│ │              return self.anchors[anchor]
│ │          event = self.peek_event()
│ │          anchor = event.anchor
│ │          if anchor is not None:
│ │              if anchor in self.anchors:
│ │ -                raise ComposerError("found duplicate anchor %r; first occurence"
│ │ +                raise ComposerError("found duplicate anchor %r; first occurrence"
│ │                          % anchor.encode('utf-8'), self.anchors[anchor].start_mark,
│ │ -                        "second occurence", event.start_mark)
│ │ +                        "second occurrence", event.start_mark)
│ │          self.descend_resolver(parent, index)
│ │          if self.check_event(ScalarEvent):
│ │              node = self.compose_scalar_node(anchor)
│ │          elif self.check_event(SequenceStartEvent):
│ │              node = self.compose_sequence_node(anchor)
│ │          elif self.check_event(MappingStartEvent):
│ │              node = self.compose_mapping_node(anchor)
│ │   --- PyYAML-3.13/tests/data/invalid-utf8-byte.stream-error
│ ├── +++ PyYAML-5.1/tests/data/invalid-utf8-byte.stream-error
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/canonical.py
│ ├── +++ PyYAML-5.1/tests/lib3/canonical.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_tokens.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_tokens.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/ext/_yaml.pyx
│ ├── +++ PyYAML-5.1/ext/_yaml.pyx
│ │┄ Files similar despite different names (score: 3, lower is more similar)
│ │ @@ -758,19 +758,19 @@
│ │              if anchor in self.anchors:
│ │                  mark = Mark(self.stream_name,
│ │                          self.parsed_event.start_mark.index,
│ │                          self.parsed_event.start_mark.line,
│ │                          self.parsed_event.start_mark.column,
│ │                          None, None)
│ │                  if PY_MAJOR_VERSION < 3:
│ │ -                    raise ComposerError("found duplicate anchor; first occurence",
│ │ -                            self.anchors[anchor].start_mark, "second occurence", mark)
│ │ +                    raise ComposerError("found duplicate anchor; first occurrence",
│ │ +                            self.anchors[anchor].start_mark, "second occurrence", mark)
│ │                  else:
│ │ -                    raise ComposerError(u"found duplicate anchor; first occurence",
│ │ -                            self.anchors[anchor].start_mark, u"second occurence", mark)
│ │ +                    raise ComposerError(u"found duplicate anchor; first occurrence",
│ │ +                            self.anchors[anchor].start_mark, u"second occurrence", mark)
│ │          self.descend_resolver(parent, index)
│ │          if self.parsed_event.type == YAML_SCALAR_EVENT:
│ │              node = self._compose_scalar_node(anchor)
│ │          elif self.parsed_event.type == YAML_SEQUENCE_START_EVENT:
│ │              node = self._compose_sequence_node(anchor)
│ │          elif self.parsed_event.type == YAML_MAPPING_START_EVENT:
│ │              node = self._compose_mapping_node(anchor)
│ │   --- PyYAML-3.13/tests/lib/test_canonical.py
│ ├── +++ PyYAML-5.1/tests/lib/test_canonical.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_recursive.py
│ ├── +++ PyYAML-5.1/tests/lib/test_recursive.py
│ │┄ Files similar despite different names (score: 48, lower is more similar)
│ │ @@ -26,15 +26,15 @@
│ │      exec open(recursive_filename, 'rb').read()
│ │      value1 = value
│ │      output1 = None
│ │      value2 = None
│ │      output2 = None
│ │      try:
│ │          output1 = yaml.dump(value1)
│ │ -        value2 = yaml.load(output1)
│ │ +        value2 = yaml.load(output1, yaml.FullLoader)
│ │          output2 = yaml.dump(value2)
│ │          assert output1 == output2, (output1, output2)
│ │      finally:
│ │          if verbose:
│ │              #print "VALUE1:", value1
│ │              #print "VALUE2:", value2
│ │              print "OUTPUT1:"
│ │   --- PyYAML-3.13/tests/lib/test_structure.py
│ ├── +++ PyYAML-5.1/tests/lib/test_structure.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/constructor.py
│ ├── +++ PyYAML-5.1/lib3/yaml/constructor.py
│ │┄ Files similar despite different names (score: 40, lower is more similar)
│ │ @@ -1,22 +1,26 @@
│ │  
│ │ -__all__ = ['BaseConstructor', 'SafeConstructor', 'Constructor',
│ │ -    'ConstructorError']
│ │ +__all__ = [
│ │ +    'BaseConstructor',
│ │ +    'SafeConstructor',
│ │ +    'FullConstructor',
│ │ +    'UnsafeConstructor',
│ │ +    'Constructor',
│ │ +    'ConstructorError'
│ │ +]
│ │  
│ │ -from error import *
│ │ -from nodes import *
│ │ +from .error import *
│ │ +from .nodes import *
│ │  
│ │ -import datetime
│ │ -
│ │ -import binascii, re, sys, types
│ │ +import collections.abc, datetime, base64, binascii, re, sys, types
│ │  
│ │  class ConstructorError(MarkedYAMLError):
│ │      pass
│ │  
│ │ -class BaseConstructor(object):
│ │ +class BaseConstructor:
│ │  
│ │      yaml_constructors = {}
│ │      yaml_multi_constructors = {}
│ │  
│ │      def __init__(self):
│ │          self.constructed_objects = {}
│ │          self.recursive_objects = {}
│ │ @@ -86,15 +90,15 @@
│ │                      constructor = self.__class__.construct_mapping
│ │          if tag_suffix is None:
│ │              data = constructor(self, node)
│ │          else:
│ │              data = constructor(self, tag_suffix, node)
│ │          if isinstance(data, types.GeneratorType):
│ │              generator = data
│ │ -            data = generator.next()
│ │ +            data = next(generator)
│ │              if self.deep_construct:
│ │                  for dummy in generator:
│ │                      pass
│ │              else:
│ │                  self.state_generators.append(generator)
│ │          self.constructed_objects[node] = data
│ │          del self.recursive_objects[node]
│ │ @@ -121,19 +125,17 @@
│ │          if not isinstance(node, MappingNode):
│ │              raise ConstructorError(None, None,
│ │                      "expected a mapping node, but found %s" % node.id,
│ │                      node.start_mark)
│ │          mapping = {}
│ │          for key_node, value_node in node.value:
│ │              key = self.construct_object(key_node, deep=deep)
│ │ -            try:
│ │ -                hash(key)
│ │ -            except TypeError, exc:
│ │ +            if not isinstance(key, collections.abc.Hashable):
│ │                  raise ConstructorError("while constructing a mapping", node.start_mark,
│ │ -                        "found unacceptable key (%s)" % exc, key_node.start_mark)
│ │ +                        "found unhashable key", key_node.start_mark)
│ │              value = self.construct_object(value_node, deep=deep)
│ │              mapping[key] = value
│ │          return mapping
│ │  
│ │      def construct_pairs(self, node, deep=False):
│ │          if not isinstance(node, MappingNode):
│ │              raise ConstructorError(None, None,
│ │ @@ -142,41 +144,41 @@
│ │          pairs = []
│ │          for key_node, value_node in node.value:
│ │              key = self.construct_object(key_node, deep=deep)
│ │              value = self.construct_object(value_node, deep=deep)
│ │              pairs.append((key, value))
│ │          return pairs
│ │  
│ │ +    @classmethod
│ │      def add_constructor(cls, tag, constructor):
│ │          if not 'yaml_constructors' in cls.__dict__:
│ │              cls.yaml_constructors = cls.yaml_constructors.copy()
│ │          cls.yaml_constructors[tag] = constructor
│ │ -    add_constructor = classmethod(add_constructor)
│ │  
│ │ +    @classmethod
│ │      def add_multi_constructor(cls, tag_prefix, multi_constructor):
│ │          if not 'yaml_multi_constructors' in cls.__dict__:
│ │              cls.yaml_multi_constructors = cls.yaml_multi_constructors.copy()
│ │          cls.yaml_multi_constructors[tag_prefix] = multi_constructor
│ │ -    add_multi_constructor = classmethod(add_multi_constructor)
│ │  
│ │  class SafeConstructor(BaseConstructor):
│ │  
│ │      def construct_scalar(self, node):
│ │          if isinstance(node, MappingNode):
│ │              for key_node, value_node in node.value:
│ │ -                if key_node.tag == u'tag:yaml.org,2002:value':
│ │ +                if key_node.tag == 'tag:yaml.org,2002:value':
│ │                      return self.construct_scalar(value_node)
│ │ -        return BaseConstructor.construct_scalar(self, node)
│ │ +        return super().construct_scalar(node)
│ │  
│ │      def flatten_mapping(self, node):
│ │          merge = []
│ │          index = 0
│ │          while index < len(node.value):
│ │              key_node, value_node = node.value[index]
│ │ -            if key_node.tag == u'tag:yaml.org,2002:merge':
│ │ +            if key_node.tag == 'tag:yaml.org,2002:merge':
│ │                  del node.value[index]
│ │                  if isinstance(value_node, MappingNode):
│ │                      self.flatten_mapping(value_node)
│ │                      merge.extend(value_node.value)
│ │                  elif isinstance(value_node, SequenceNode):
│ │                      submerge = []
│ │                      for subnode in value_node.value:
│ │ @@ -190,46 +192,46 @@
│ │                      submerge.reverse()
│ │                      for value in submerge:
│ │                          merge.extend(value)
│ │                  else:
│ │                      raise ConstructorError("while constructing a mapping", node.start_mark,
│ │                              "expected a mapping or list of mappings for merging, but found %s"
│ │                              % value_node.id, value_node.start_mark)
│ │ -            elif key_node.tag == u'tag:yaml.org,2002:value':
│ │ -                key_node.tag = u'tag:yaml.org,2002:str'
│ │ +            elif key_node.tag == 'tag:yaml.org,2002:value':
│ │ +                key_node.tag = 'tag:yaml.org,2002:str'
│ │                  index += 1
│ │              else:
│ │                  index += 1
│ │          if merge:
│ │              node.value = merge + node.value
│ │  
│ │      def construct_mapping(self, node, deep=False):
│ │          if isinstance(node, MappingNode):
│ │              self.flatten_mapping(node)
│ │ -        return BaseConstructor.construct_mapping(self, node, deep=deep)
│ │ +        return super().construct_mapping(node, deep=deep)
│ │  
│ │      def construct_yaml_null(self, node):
│ │          self.construct_scalar(node)
│ │          return None
│ │  
│ │      bool_values = {
│ │ -        u'yes':     True,
│ │ -        u'no':      False,
│ │ -        u'true':    True,
│ │ -        u'false':   False,
│ │ -        u'on':      True,
│ │ -        u'off':     False,
│ │ +        'yes':      True,
│ │ +        'no':       False,
│ │ +        'true':     True,
│ │ +        'false':    False,
│ │ +        'on':       True,
│ │ +        'off':      False,
│ │      }
│ │  
│ │      def construct_yaml_bool(self, node):
│ │          value = self.construct_scalar(node)
│ │          return self.bool_values[value.lower()]
│ │  
│ │      def construct_yaml_int(self, node):
│ │ -        value = str(self.construct_scalar(node))
│ │ +        value = self.construct_scalar(node)
│ │          value = value.replace('_', '')
│ │          sign = +1
│ │          if value[0] == '-':
│ │              sign = -1
│ │          if value[0] in '+-':
│ │              value = value[1:]
│ │          if value == '0':
│ │ @@ -254,15 +256,15 @@
│ │  
│ │      inf_value = 1e300
│ │      while inf_value != inf_value*inf_value:
│ │          inf_value *= inf_value
│ │      nan_value = -inf_value/inf_value   # Trying to make a quiet NaN (like C99).
│ │  
│ │      def construct_yaml_float(self, node):
│ │ -        value = str(self.construct_scalar(node))
│ │ +        value = self.construct_scalar(node)
│ │          value = value.replace('_', '').lower()
│ │          sign = +1
│ │          if value[0] == '-':
│ │              sign = -1
│ │          if value[0] in '+-':
│ │              value = value[1:]
│ │          if value == '.inf':
│ │ @@ -278,23 +280,31 @@
│ │                  value += digit*base
│ │                  base *= 60
│ │              return sign*value
│ │          else:
│ │              return sign*float(value)
│ │  
│ │      def construct_yaml_binary(self, node):
│ │ -        value = self.construct_scalar(node)
│ │          try:
│ │ -            return str(value).decode('base64')
│ │ -        except (binascii.Error, UnicodeEncodeError), exc:
│ │ +            value = self.construct_scalar(node).encode('ascii')
│ │ +        except UnicodeEncodeError as exc:
│ │ +            raise ConstructorError(None, None,
│ │ +                    "failed to convert base64 data into ascii: %s" % exc,
│ │ +                    node.start_mark)
│ │ +        try:
│ │ +            if hasattr(base64, 'decodebytes'):
│ │ +                return base64.decodebytes(value)
│ │ +            else:
│ │ +                return base64.decodestring(value)
│ │ +        except binascii.Error as exc:
│ │              raise ConstructorError(None, None,
│ │ -                    "failed to decode base64 data: %s" % exc, node.start_mark) 
│ │ +                    "failed to decode base64 data: %s" % exc, node.start_mark)
│ │  
│ │      timestamp_regexp = re.compile(
│ │ -            ur'''^(?P<year>[0-9][0-9][0-9][0-9])
│ │ +            r'''^(?P<year>[0-9][0-9][0-9][0-9])
│ │                  -(?P<month>[0-9][0-9]?)
│ │                  -(?P<day>[0-9][0-9]?)
│ │                  (?:(?:[Tt]|[ \t]+)
│ │                  (?P<hour>[0-9][0-9]?)
│ │                  :(?P<minute>[0-9][0-9])
│ │                  :(?P<second>[0-9][0-9])
│ │                  (?:\.(?P<fraction>[0-9]*))?
│ │ @@ -377,19 +387,15 @@
│ │      def construct_yaml_set(self, node):
│ │          data = set()
│ │          yield data
│ │          value = self.construct_mapping(node)
│ │          data.update(value)
│ │  
│ │      def construct_yaml_str(self, node):
│ │ -        value = self.construct_scalar(node)
│ │ -        try:
│ │ -            return value.encode('ascii')
│ │ -        except UnicodeEncodeError:
│ │ -            return value
│ │ +        return self.construct_scalar(node)
│ │  
│ │      def construct_yaml_seq(self, node):
│ │          data = []
│ │          yield data
│ │          data.extend(self.construct_sequence(node))
│ │  
│ │      def construct_yaml_map(self, node):
│ │ @@ -406,148 +412,167 @@
│ │              data.__setstate__(state)
│ │          else:
│ │              state = self.construct_mapping(node)
│ │              data.__dict__.update(state)
│ │  
│ │      def construct_undefined(self, node):
│ │          raise ConstructorError(None, None,
│ │ -                "could not determine a constructor for the tag %r" % node.tag.encode('utf-8'),
│ │ +                "could not determine a constructor for the tag %r" % node.tag,
│ │                  node.start_mark)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:null',
│ │ +        'tag:yaml.org,2002:null',
│ │          SafeConstructor.construct_yaml_null)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:bool',
│ │ +        'tag:yaml.org,2002:bool',
│ │          SafeConstructor.construct_yaml_bool)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:int',
│ │ +        'tag:yaml.org,2002:int',
│ │          SafeConstructor.construct_yaml_int)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:float',
│ │ +        'tag:yaml.org,2002:float',
│ │          SafeConstructor.construct_yaml_float)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:binary',
│ │ +        'tag:yaml.org,2002:binary',
│ │          SafeConstructor.construct_yaml_binary)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:timestamp',
│ │ +        'tag:yaml.org,2002:timestamp',
│ │          SafeConstructor.construct_yaml_timestamp)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:omap',
│ │ +        'tag:yaml.org,2002:omap',
│ │          SafeConstructor.construct_yaml_omap)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:pairs',
│ │ +        'tag:yaml.org,2002:pairs',
│ │          SafeConstructor.construct_yaml_pairs)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:set',
│ │ +        'tag:yaml.org,2002:set',
│ │          SafeConstructor.construct_yaml_set)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:str',
│ │ +        'tag:yaml.org,2002:str',
│ │          SafeConstructor.construct_yaml_str)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:seq',
│ │ +        'tag:yaml.org,2002:seq',
│ │          SafeConstructor.construct_yaml_seq)
│ │  
│ │  SafeConstructor.add_constructor(
│ │ -        u'tag:yaml.org,2002:map',
│ │ +        'tag:yaml.org,2002:map',
│ │          SafeConstructor.construct_yaml_map)
│ │  
│ │  SafeConstructor.add_constructor(None,
│ │          SafeConstructor.construct_undefined)
│ │  
│ │ -class Constructor(SafeConstructor):
│ │ +class FullConstructor(SafeConstructor):
│ │  
│ │      def construct_python_str(self, node):
│ │ -        return self.construct_scalar(node).encode('utf-8')
│ │ +        return self.construct_scalar(node)
│ │  
│ │      def construct_python_unicode(self, node):
│ │          return self.construct_scalar(node)
│ │  
│ │ +    def construct_python_bytes(self, node):
│ │ +        try:
│ │ +            value = self.construct_scalar(node).encode('ascii')
│ │ +        except UnicodeEncodeError as exc:
│ │ +            raise ConstructorError(None, None,
│ │ +                    "failed to convert base64 data into ascii: %s" % exc,
│ │ +                    node.start_mark)
│ │ +        try:
│ │ +            if hasattr(base64, 'decodebytes'):
│ │ +                return base64.decodebytes(value)
│ │ +            else:
│ │ +                return base64.decodestring(value)
│ │ +        except binascii.Error as exc:
│ │ +            raise ConstructorError(None, None,
│ │ +                    "failed to decode base64 data: %s" % exc, node.start_mark)
│ │ +
│ │      def construct_python_long(self, node):
│ │ -        return long(self.construct_yaml_int(node))
│ │ +        return self.construct_yaml_int(node)
│ │  
│ │      def construct_python_complex(self, node):
│ │         return complex(self.construct_scalar(node))
│ │  
│ │      def construct_python_tuple(self, node):
│ │          return tuple(self.construct_sequence(node))
│ │  
│ │ -    def find_python_module(self, name, mark):
│ │ +    def find_python_module(self, name, mark, unsafe=False):
│ │          if not name:
│ │              raise ConstructorError("while constructing a Python module", mark,
│ │                      "expected non-empty name appended to the tag", mark)
│ │ -        try:
│ │ -            __import__(name)
│ │ -        except ImportError, exc:
│ │ +        if unsafe:
│ │ +            try:
│ │ +                __import__(name)
│ │ +            except ImportError as exc:
│ │ +                raise ConstructorError("while constructing a Python module", mark,
│ │ +                        "cannot find module %r (%s)" % (name, exc), mark)
│ │ +        if not name in sys.modules:
│ │              raise ConstructorError("while constructing a Python module", mark,
│ │ -                    "cannot find module %r (%s)" % (name.encode('utf-8'), exc), mark)
│ │ +                    "module %r is not imported" % name, mark)
│ │          return sys.modules[name]
│ │  
│ │ -    def find_python_name(self, name, mark):
│ │ +    def find_python_name(self, name, mark, unsafe=False):
│ │          if not name:
│ │              raise ConstructorError("while constructing a Python object", mark,
│ │                      "expected non-empty name appended to the tag", mark)
│ │ -        if u'.' in name:
│ │ +        if '.' in name:
│ │              module_name, object_name = name.rsplit('.', 1)
│ │          else:
│ │ -            module_name = '__builtin__'
│ │ +            module_name = 'builtins'
│ │              object_name = name
│ │ -        try:
│ │ -            __import__(module_name)
│ │ -        except ImportError, exc:
│ │ +        if unsafe:
│ │ +            try:
│ │ +                __import__(module_name)
│ │ +            except ImportError as exc:
│ │ +                raise ConstructorError("while constructing a Python object", mark,
│ │ +                        "cannot find module %r (%s)" % (module_name, exc), mark)
│ │ +        if not module_name in sys.modules:
│ │              raise ConstructorError("while constructing a Python object", mark,
│ │ -                    "cannot find module %r (%s)" % (module_name.encode('utf-8'), exc), mark)
│ │ +                    "module %r is not imported" % module_name, mark)
│ │          module = sys.modules[module_name]
│ │          if not hasattr(module, object_name):
│ │              raise ConstructorError("while constructing a Python object", mark,
│ │ -                    "cannot find %r in the module %r" % (object_name.encode('utf-8'),
│ │ -                        module.__name__), mark)
│ │ +                    "cannot find %r in the module %r"
│ │ +                    % (object_name, module.__name__), mark)
│ │          return getattr(module, object_name)
│ │  
│ │      def construct_python_name(self, suffix, node):
│ │          value = self.construct_scalar(node)
│ │          if value:
│ │              raise ConstructorError("while constructing a Python name", node.start_mark,
│ │ -                    "expected the empty value, but found %r" % value.encode('utf-8'),
│ │ -                    node.start_mark)
│ │ +                    "expected the empty value, but found %r" % value, node.start_mark)
│ │          return self.find_python_name(suffix, node.start_mark)
│ │  
│ │      def construct_python_module(self, suffix, node):
│ │          value = self.construct_scalar(node)
│ │          if value:
│ │              raise ConstructorError("while constructing a Python module", node.start_mark,
│ │ -                    "expected the empty value, but found %r" % value.encode('utf-8'),
│ │ -                    node.start_mark)
│ │ +                    "expected the empty value, but found %r" % value, node.start_mark)
│ │          return self.find_python_module(suffix, node.start_mark)
│ │  
│ │ -    class classobj: pass
│ │ -
│ │      def make_python_instance(self, suffix, node,
│ │ -            args=None, kwds=None, newobj=False):
│ │ +            args=None, kwds=None, newobj=False, unsafe=False):
│ │          if not args:
│ │              args = []
│ │          if not kwds:
│ │              kwds = {}
│ │          cls = self.find_python_name(suffix, node.start_mark)
│ │ -        if newobj and isinstance(cls, type(self.classobj))  \
│ │ -                and not args and not kwds:
│ │ -            instance = self.classobj()
│ │ -            instance.__class__ = cls
│ │ -            return instance
│ │ -        elif newobj and isinstance(cls, type):
│ │ +        if not (unsafe or isinstance(cls, type)):
│ │ +            raise ConstructorError("while constructing a Python instance", node.start_mark,
│ │ +                    "expected a class, but found %r" % type(cls),
│ │ +                    node.start_mark)
│ │ +        if newobj and isinstance(cls, type):
│ │              return cls.__new__(cls, *args, **kwds)
│ │          else:
│ │              return cls(*args, **kwds)
│ │  
│ │      def set_python_instance_state(self, instance, state):
│ │          if hasattr(instance, '__setstate__'):
│ │              instance.__setstate__(state)
│ │ @@ -605,71 +630,91 @@
│ │              for key in dictitems:
│ │                  instance[key] = dictitems[key]
│ │          return instance
│ │  
│ │      def construct_python_object_new(self, suffix, node):
│ │          return self.construct_python_object_apply(suffix, node, newobj=True)
│ │  
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/none',
│ │ -    Constructor.construct_yaml_null)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/bool',
│ │ -    Constructor.construct_yaml_bool)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/str',
│ │ -    Constructor.construct_python_str)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/unicode',
│ │ -    Constructor.construct_python_unicode)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/int',
│ │ -    Constructor.construct_yaml_int)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/long',
│ │ -    Constructor.construct_python_long)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/float',
│ │ -    Constructor.construct_yaml_float)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/complex',
│ │ -    Constructor.construct_python_complex)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/list',
│ │ -    Constructor.construct_yaml_seq)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/tuple',
│ │ -    Constructor.construct_python_tuple)
│ │ -
│ │ -Constructor.add_constructor(
│ │ -    u'tag:yaml.org,2002:python/dict',
│ │ -    Constructor.construct_yaml_map)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    u'tag:yaml.org,2002:python/name:',
│ │ -    Constructor.construct_python_name)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    u'tag:yaml.org,2002:python/module:',
│ │ -    Constructor.construct_python_module)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    u'tag:yaml.org,2002:python/object:',
│ │ -    Constructor.construct_python_object)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    u'tag:yaml.org,2002:python/object/apply:',
│ │ -    Constructor.construct_python_object_apply)
│ │ -
│ │ -Constructor.add_multi_constructor(
│ │ -    u'tag:yaml.org,2002:python/object/new:',
│ │ -    Constructor.construct_python_object_new)
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/none',
│ │ +    FullConstructor.construct_yaml_null)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/bool',
│ │ +    FullConstructor.construct_yaml_bool)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/str',
│ │ +    FullConstructor.construct_python_str)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/unicode',
│ │ +    FullConstructor.construct_python_unicode)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/bytes',
│ │ +    FullConstructor.construct_python_bytes)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/int',
│ │ +    FullConstructor.construct_yaml_int)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/long',
│ │ +    FullConstructor.construct_python_long)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/float',
│ │ +    FullConstructor.construct_yaml_float)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/complex',
│ │ +    FullConstructor.construct_python_complex)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/list',
│ │ +    FullConstructor.construct_yaml_seq)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/tuple',
│ │ +    FullConstructor.construct_python_tuple)
│ │ +
│ │ +FullConstructor.add_constructor(
│ │ +    'tag:yaml.org,2002:python/dict',
│ │ +    FullConstructor.construct_yaml_map)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    'tag:yaml.org,2002:python/name:',
│ │ +    FullConstructor.construct_python_name)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    'tag:yaml.org,2002:python/module:',
│ │ +    FullConstructor.construct_python_module)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    'tag:yaml.org,2002:python/object:',
│ │ +    FullConstructor.construct_python_object)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    'tag:yaml.org,2002:python/object/apply:',
│ │ +    FullConstructor.construct_python_object_apply)
│ │ +
│ │ +FullConstructor.add_multi_constructor(
│ │ +    'tag:yaml.org,2002:python/object/new:',
│ │ +    FullConstructor.construct_python_object_new)
│ │  
│ │ +class UnsafeConstructor(FullConstructor):
│ │ +
│ │ +    def find_python_module(self, name, mark):
│ │ +        return super(UnsafeConstructor, self).find_python_module(name, mark, unsafe=True)
│ │ +
│ │ +    def find_python_name(self, name, mark):
│ │ +        return super(UnsafeConstructor, self).find_python_name(name, mark, unsafe=True)
│ │ +
│ │ +    def make_python_instance(self, suffix, node, args=None, kwds=None, newobj=False):
│ │ +        return super(UnsafeConstructor, self).make_python_instance(
│ │ +            suffix, node, args, kwds, newobj, unsafe=True)
│ │ +
│ │ +# Constructor is same as UnsafeConstructor. Need to leave this in place in case
│ │ +# people have extended it directly.
│ │ +class Constructor(UnsafeConstructor):
│ │ +    pass
│ │   --- PyYAML-3.13/tests/lib3/test_resolver.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_resolver.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib/test_mark.py
│ ├── +++ PyYAML-5.1/tests/lib/test_mark.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_emitter.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_emitter.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/examples/yaml-highlight/yaml_hl.py
│ ├── +++ PyYAML-5.1/examples/yaml-highlight/yaml_hl.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/data/invalid-character.loader-error
│ ├── +++ PyYAML-5.1/tests/data/invalid-character.loader-error
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib3/yaml/scanner.py
│ ├── +++ PyYAML-5.1/lib3/yaml/scanner.py
│ │┄ Files similar despite different names (score: 1, lower is more similar)
│ │ @@ -120,18 +120,21 @@
│ │              for choice in choices:
│ │                  if isinstance(self.tokens[0], choice):
│ │                      return True
│ │          return False
│ │  
│ │      def peek_token(self):
│ │          # Return the next token, but do not delete if from the queue.
│ │ +        # Return None if no more tokens.
│ │          while self.need_more_tokens():
│ │              self.fetch_more_tokens()
│ │          if self.tokens:
│ │              return self.tokens[0]
│ │ +        else:
│ │ +            return None
│ │  
│ │      def get_token(self):
│ │          # Return the next token.
│ │          while self.need_more_tokens():
│ │              self.fetch_more_tokens()
│ │          if self.tokens:
│ │              self.tokens_taken += 1
│ │ @@ -512,15 +515,15 @@
│ │          self.tokens.append(BlockEntryToken(start_mark, end_mark))
│ │  
│ │      def fetch_key(self):
│ │          
│ │          # Block context needs additional checks.
│ │          if not self.flow_level:
│ │  
│ │ -            # Are we allowed to start a key (not nessesary a simple)?
│ │ +            # Are we allowed to start a key (not necessary a simple)?
│ │              if not self.allow_simple_key:
│ │                  raise ScannerError(None, None,
│ │                          "mapping keys are not allowed here",
│ │                          self.get_mark())
│ │  
│ │              # We may need to add BLOCK-MAPPING-START.
│ │              if self.add_indent(self.column):
│ │ @@ -560,15 +563,15 @@
│ │              # There cannot be two simple keys one after another.
│ │              self.allow_simple_key = False
│ │  
│ │          # It must be a part of a complex key.
│ │          else:
│ │              
│ │              # Block context needs additional checks.
│ │ -            # (Do we really need them? They will be catched by the parser
│ │ +            # (Do we really need them? They will be caught by the parser
│ │              # anyway.)
│ │              if not self.flow_level:
│ │  
│ │                  # We are allowed to start a complex value if and only if
│ │                  # we can start a simple key.
│ │                  if not self.allow_simple_key:
│ │                      raise ScannerError(None, None,
│ │ @@ -893,15 +896,15 @@
│ │                          % ch, self.get_mark())
│ │          self.scan_line_break()
│ │  
│ │      def scan_anchor(self, TokenClass):
│ │          # The specification does not restrict characters for anchors and
│ │          # aliases. This may lead to problems, for instance, the document:
│ │          #   [ *alias, value ]
│ │ -        # can be interpteted in two ways, as
│ │ +        # can be interpreted in two ways, as
│ │          #   [ "value" ]
│ │          # and
│ │          #   [ *alias , "value" ]
│ │          # Therefore we restrict aliases to numbers and ASCII letters.
│ │          start_mark = self.get_mark()
│ │          indicator = self.peek()
│ │          if indicator == '*':
│ │ @@ -1162,14 +1165,15 @@
│ │          'v':    '\x0B',
│ │          'f':    '\x0C',
│ │          'r':    '\x0D',
│ │          'e':    '\x1B',
│ │          ' ':    '\x20',
│ │          '\"':   '\"',
│ │          '\\':   '\\',
│ │ +        '/':    '/',
│ │          'N':    '\x85',
│ │          '_':    '\xA0',
│ │          'L':    '\u2028',
│ │          'P':    '\u2029',
│ │      }
│ │  
│ │      ESCAPE_CODES = {
│ │ @@ -1262,15 +1266,15 @@
│ │                  chunks.append(self.scan_line_break())
│ │              else:
│ │                  return chunks
│ │  
│ │      def scan_plain(self):
│ │          # See the specification for details.
│ │          # We add an additional restriction for the flow context:
│ │ -        #   plain scalars in the flow context cannot contain ',', ':' and '?'.
│ │ +        #   plain scalars in the flow context cannot contain ',' or '?'.
│ │          # We also keep track of the `allow_simple_key` flag here.
│ │          # Indentation rules are loosed for the flow context.
│ │          chunks = []
│ │          start_mark = self.get_mark()
│ │          end_mark = start_mark
│ │          indent = self.indent+1
│ │          # We allow zero indentation for scalars, but then we need to check for
│ │ @@ -1281,26 +1285,20 @@
│ │          while True:
│ │              length = 0
│ │              if self.peek() == '#':
│ │                  break
│ │              while True:
│ │                  ch = self.peek(length)
│ │                  if ch in '\0 \t\r\n\x85\u2028\u2029'    \
│ │ -                        or (not self.flow_level and ch == ':' and
│ │ -                                self.peek(length+1) in '\0 \t\r\n\x85\u2028\u2029') \
│ │ -                        or (self.flow_level and ch in ',:?[]{}'):
│ │ +                        or (ch == ':' and
│ │ +                                self.peek(length+1) in '\0 \t\r\n\x85\u2028\u2029'
│ │ +                                      + (u',[]{}' if self.flow_level else u''))\
│ │ +                        or (self.flow_level and ch in ',?[]{}'):
│ │                      break
│ │                  length += 1
│ │ -            # It's not clear what we should do with ':' in the flow context.
│ │ -            if (self.flow_level and ch == ':'
│ │ -                    and self.peek(length+1) not in '\0 \t\r\n\x85\u2028\u2029,[]{}'):
│ │ -                self.forward(length)
│ │ -                raise ScannerError("while scanning a plain scalar", start_mark,
│ │ -                    "found unexpected ':'", self.get_mark(),
│ │ -                    "Please check http://pyyaml.org/wiki/YAMLColonInFlowContext for details.")
│ │              if length == 0:
│ │                  break
│ │              self.allow_simple_key = False
│ │              chunks.extend(spaces)
│ │              chunks.append(self.prefix(length))
│ │              self.forward(length)
│ │              end_mark = self.get_mark()
│ │ @@ -1431,14 +1429,7 @@
│ │              else:
│ │                  self.forward()
│ │              return '\n'
│ │          elif ch in '\u2028\u2029':
│ │              self.forward()
│ │              return ch
│ │          return ''
│ │ -
│ │ -#try:
│ │ -#    import psyco
│ │ -#    psyco.bind(Scanner)
│ │ -#except ImportError:
│ │ -#    pass
│ │ -
│ │   --- PyYAML-3.13/lib3/yaml/resolver.py
│ ├── +++ PyYAML-5.1/lib3/yaml/resolver.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/tests/lib3/test_representer.py
│ ├── +++ PyYAML-5.1/tests/lib3/test_representer.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/examples/pygments-lexer/example.yaml
│ ├── +++ PyYAML-5.1/examples/pygments-lexer/example.yaml
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/setup.py
│ ├── +++ PyYAML-5.1/setup.py
│ │┄ Files similar despite different names (score: 41, lower is more similar)
│ │ @@ -1,40 +1,44 @@
│ │  
│ │  NAME = 'PyYAML'
│ │ -VERSION = '3.13'
│ │ +VERSION = '5.1'
│ │  DESCRIPTION = "YAML parser and emitter for Python"
│ │  LONG_DESCRIPTION = """\
│ │  YAML is a data serialization format designed for human readability
│ │  and interaction with scripting languages.  PyYAML is a YAML parser
│ │  and emitter for Python.
│ │  
│ │  PyYAML features a complete YAML 1.1 parser, Unicode support, pickle
│ │  support, capable extension API, and sensible error messages.  PyYAML
│ │  supports standard YAML tags and provides Python-specific tags that
│ │  allow to represent an arbitrary Python object.
│ │  
│ │  PyYAML is applicable for a broad range of tasks from complex
│ │ -configuration files to object serialization and persistance."""
│ │ +configuration files to object serialization and persistence."""
│ │  AUTHOR = "Kirill Simonov"
│ │  AUTHOR_EMAIL = 'xi@resolvent.net'
│ │  LICENSE = "MIT"
│ │  PLATFORMS = "Any"
│ │ -URL = "http://pyyaml.org/wiki/PyYAML"
│ │ -DOWNLOAD_URL = "http://pyyaml.org/download/pyyaml/%s-%s.tar.gz" % (NAME, VERSION)
│ │ +URL = "https://github.com/yaml/pyyaml"
│ │ +DOWNLOAD_URL = "https://pypi.org/project/PyYAML/"
│ │  CLASSIFIERS = [
│ │      "Development Status :: 5 - Production/Stable",
│ │      "Intended Audience :: Developers",
│ │      "License :: OSI Approved :: MIT License",
│ │      "Operating System :: OS Independent",
│ │      "Programming Language :: Python",
│ │      "Programming Language :: Python :: 2",
│ │      "Programming Language :: Python :: 2.7",
│ │      "Programming Language :: Python :: 3",
│ │      "Programming Language :: Python :: 3.4",
│ │      "Programming Language :: Python :: 3.5",
│ │ +    "Programming Language :: Python :: 3.6",
│ │ +    "Programming Language :: Python :: 3.7",
│ │ +    "Programming Language :: Python :: Implementation :: CPython",
│ │ +    "Programming Language :: Python :: Implementation :: PyPy",
│ │      "Topic :: Software Development :: Libraries :: Python Modules",
│ │      "Topic :: Text Processing :: Markup",
│ │  ]
│ │  
│ │  
│ │  LIBYAML_CHECK = """
│ │  #include <yaml.h>
│ │ @@ -50,15 +54,15 @@
│ │      yaml_emitter_delete(&emitter);
│ │  
│ │      return 0;
│ │  }
│ │  """
│ │  
│ │  
│ │ -import sys, os.path, platform
│ │ +import sys, os.path, platform, warnings
│ │  
│ │  from distutils import log
│ │  from distutils.core import setup, Command
│ │  from distutils.core import Distribution as _Distribution
│ │  from distutils.core import Extension as _Extension
│ │  from distutils.dir_util import mkpath
│ │  from distutils.command.build_ext import build_ext as _build_ext
│ │ @@ -68,27 +72,44 @@
│ │  if 'setuptools.extension' in sys.modules:
│ │      _Extension = sys.modules['setuptools.extension']._Extension
│ │      sys.modules['distutils.core'].Extension = _Extension
│ │      sys.modules['distutils.extension'].Extension = _Extension
│ │      sys.modules['distutils.command.build_ext'].Extension = _Extension
│ │  
│ │  with_cython = False
│ │ +if 'sdist' in sys.argv:
│ │ +    # we need cython here
│ │ +    with_cython = True
│ │  try:
│ │      from Cython.Distutils.extension import Extension as _Extension
│ │      from Cython.Distutils import build_ext as _build_ext
│ │      with_cython = True
│ │  except ImportError:
│ │ -    pass
│ │ +    if with_cython:
│ │ +        raise
│ │  
│ │  try:
│ │      from wheel.bdist_wheel import bdist_wheel
│ │  except ImportError:
│ │      bdist_wheel = None
│ │  
│ │  
│ │ +# on Windows, disable wheel generation warning noise
│ │ +windows_ignore_warnings = [
│ │ +"Unknown distribution option: 'python_requires'",
│ │ +"Config variable 'Py_DEBUG' is unset",
│ │ +"Config variable 'WITH_PYMALLOC' is unset",
│ │ +"Config variable 'Py_UNICODE_SIZE' is unset",
│ │ +"Cython directive 'language_level' not set"
│ │ +]
│ │ +
│ │ +if platform.system() == 'Windows':
│ │ +    for w in windows_ignore_warnings:
│ │ +        warnings.filterwarnings('ignore', w)
│ │ +
│ │  class Distribution(_Distribution):
│ │  
│ │      def __init__(self, attrs=None):
│ │          _Distribution.__init__(self, attrs)
│ │          if not self.ext_modules:
│ │              return
│ │          for idx in range(len(self.ext_modules)-1, -1, -1):
│ │ @@ -196,71 +217,24 @@
│ │                  outputs.append(filename)
│ │          return outputs
│ │  
│ │      def build_extensions(self):
│ │          self.check_extensions_list(self.extensions)
│ │          for ext in self.extensions:
│ │              with_ext = self.distribution.ext_status(ext)
│ │ -            if with_ext is None:
│ │ -                with_ext = self.check_extension_availability(ext)
│ │ -            if not with_ext:
│ │ +            if with_ext is not None and not with_ext:
│ │                  continue
│ │              if with_cython:
│ │                  ext.sources = self.cython_sources(ext.sources, ext)
│ │ -            self.build_extension(ext)
│ │ -
│ │ -    def check_extension_availability(self, ext):
│ │ -        cache = os.path.join(self.build_temp, 'check_%s.out' % ext.feature_name)
│ │ -        if not self.force and os.path.isfile(cache):
│ │ -            data = open(cache).read().strip()
│ │ -            if data == '1':
│ │ -                return True
│ │ -            elif data == '0':
│ │ -                return False
│ │ -        mkpath(self.build_temp)
│ │ -        src = os.path.join(self.build_temp, 'check_%s.c' % ext.feature_name)
│ │ -        open(src, 'w').write(ext.feature_check)
│ │ -        log.info("checking if %s is compilable" % ext.feature_name)
│ │ -        try:
│ │ -            [obj] = self.compiler.compile([src],
│ │ -                    macros=ext.define_macros+[(undef,) for undef in ext.undef_macros],
│ │ -                    include_dirs=ext.include_dirs,
│ │ -                    extra_postargs=(ext.extra_compile_args or []),
│ │ -                    depends=ext.depends)
│ │ -        except CompileError:
│ │ -            log.warn("")
│ │ -            log.warn("%s is not found or a compiler error: forcing --%s"
│ │ -                     % (ext.feature_name, ext.neg_option_name))
│ │ -            log.warn("(if %s is installed correctly, you may need to"
│ │ -                    % ext.feature_name)
│ │ -            log.warn(" specify the option --include-dirs or uncomment and")
│ │ -            log.warn(" modify the parameter include_dirs in setup.cfg)")
│ │ -            open(cache, 'w').write('0\n')
│ │ -            return False
│ │ -        prog = 'check_%s' % ext.feature_name
│ │ -        log.info("checking if %s is linkable" % ext.feature_name)
│ │ -        try:
│ │ -            self.compiler.link_executable([obj], prog,
│ │ -                    output_dir=self.build_temp,
│ │ -                    libraries=ext.libraries,
│ │ -                    library_dirs=ext.library_dirs,
│ │ -                    runtime_library_dirs=ext.runtime_library_dirs,
│ │ -                    extra_postargs=(ext.extra_link_args or []))
│ │ -        except LinkError:
│ │ -            log.warn("")
│ │ -            log.warn("%s is not found or a linker error: forcing --%s"
│ │ -                     % (ext.feature_name, ext.neg_option_name))
│ │ -            log.warn("(if %s is installed correctly, you may need to"
│ │ -                    % ext.feature_name)
│ │ -            log.warn(" specify the option --library-dirs or uncomment and")
│ │ -            log.warn(" modify the parameter library_dirs in setup.cfg)")
│ │ -            open(cache, 'w').write('0\n')
│ │ -            return False
│ │ -        open(cache, 'w').write('1\n')
│ │ -        return True
│ │ +            try:
│ │ +                self.build_extension(ext)
│ │ +            except (CompileError, LinkError):
│ │ +                if with_ext is not None:
│ │ +                    raise
│ │ +                log.warn("Error compiling module, falling back to pure Python")
│ │  
│ │  
│ │  class bdist_rpm(_bdist_rpm):
│ │  
│ │      def _make_spec_file(self):
│ │          argv0 = sys.argv[0]
│ │          features = []
│ │ @@ -333,9 +307,9 @@
│ │              Extension('_yaml', ['ext/_yaml.pyx'],
│ │                  'libyaml', "LibYAML bindings", LIBYAML_CHECK,
│ │                  libraries=['yaml']),
│ │          ],
│ │  
│ │          distclass=Distribution,
│ │          cmdclass=cmdclass,
│ │ +        python_requires='>=2.7, !=3.0.*, !=3.1.*, !=3.2.*, !=3.3.*',
│ │      )
│ │ -
│ │   --- PyYAML-3.13/tests/lib/test_constructor.py
│ ├── +++ PyYAML-5.1/tests/lib/test_constructor.py
│ │┄ Files identical despite different names
│ │   --- PyYAML-3.13/lib/yaml/emitter.py
│ ├── +++ PyYAML-5.1/lib/yaml/emitter.py
│ │┄ Files similar despite different names (score: 2, lower is more similar)
│ │ @@ -4,17 +4,21 @@
│ │  # document ::= DOCUMENT-START node DOCUMENT-END
│ │  # node ::= SCALAR | sequence | mapping
│ │  # sequence ::= SEQUENCE-START node* SEQUENCE-END
│ │  # mapping ::= MAPPING-START (node node)* MAPPING-END
│ │  
│ │  __all__ = ['Emitter', 'EmitterError']
│ │  
│ │ +import sys
│ │ +
│ │  from error import YAMLError
│ │  from events import *
│ │  
│ │ +has_ucs4 = sys.maxunicode > 0xffff
│ │ +
│ │  class EmitterError(YAMLError):
│ │      pass
│ │  
│ │  class ScalarAnalysis(object):
│ │      def __init__(self, scalar, empty, multiline,
│ │              allow_flow_plain, allow_block_plain,
│ │              allow_single_quoted, allow_double_quoted,
│ │ @@ -37,15 +41,15 @@
│ │  
│ │      def __init__(self, stream, canonical=None, indent=None, width=None,
│ │              allow_unicode=None, line_break=None):
│ │  
│ │          # The stream should have the methods `write` and possibly `flush`.
│ │          self.stream = stream
│ │  
│ │ -        # Encoding can be overriden by STREAM-START.
│ │ +        # Encoding can be overridden by STREAM-START.
│ │          self.encoding = None
│ │  
│ │          # Emitter is a state machine with a stack of states to handle nested
│ │          # structures.
│ │          self.states = []
│ │          self.state = self.expect_stream_start
│ │  
│ │ @@ -651,15 +655,15 @@
│ │  
│ │          # Check document indicators.
│ │          if scalar.startswith(u'---') or scalar.startswith(u'...'):
│ │              block_indicators = True
│ │              flow_indicators = True
│ │  
│ │          # First character or preceded by a whitespace.
│ │ -        preceeded_by_whitespace = True
│ │ +        preceded_by_whitespace = True
│ │  
│ │          # Last character or followed by a whitespace.
│ │          followed_by_whitespace = (len(scalar) == 1 or
│ │                  scalar[1] in u'\0 \t\r\n\x85\u2028\u2029')
│ │  
│ │          # The previous character is a space.
│ │          previous_space = False
│ │ @@ -670,15 +674,15 @@
│ │          index = 0
│ │          while index < len(scalar):
│ │              ch = scalar[index]
│ │  
│ │              # Check for indicators.
│ │              if index == 0:
│ │                  # Leading indicators are special characters.
│ │ -                if ch in u'#,[]{}&*!|>\'\"%@`': 
│ │ +                if ch in u'#,[]{}&*!|>\'\"%@`':
│ │                      flow_indicators = True
│ │                      block_indicators = True
│ │                  if ch in u'?:':
│ │                      flow_indicators = True
│ │                      if followed_by_whitespace:
│ │                          block_indicators = True
│ │                  if ch == u'-' and followed_by_whitespace:
│ │ @@ -688,24 +692,25 @@
│ │                  # Some indicators cannot appear within a scalar as well.
│ │                  if ch in u',?[]{}':
│ │                      flow_indicators = True
│ │                  if ch == u':':
│ │                      flow_indicators = True
│ │                      if followed_by_whitespace:
│ │                          block_indicators = True
│ │ -                if ch == u'#' and preceeded_by_whitespace:
│ │ +                if ch == u'#' and preceded_by_whitespace:
│ │                      flow_indicators = True
│ │                      block_indicators = True
│ │  
│ │              # Check for line breaks, special, and unicode characters.
│ │              if ch in u'\n\x85\u2028\u2029':
│ │                  line_breaks = True
│ │              if not (ch == u'\n' or u'\x20' <= ch <= u'\x7E'):
│ │                  if (ch == u'\x85' or u'\xA0' <= ch <= u'\uD7FF'
│ │ -                        or u'\uE000' <= ch <= u'\uFFFD') and ch != u'\uFEFF':
│ │ +                        or u'\uE000' <= ch <= u'\uFFFD'
│ │ +                        or ((not has_ucs4) or (u'\U00010000' <= ch < u'\U0010ffff'))) and ch != u'\uFEFF':
│ │                      unicode_characters = True
│ │                      if not self.allow_unicode:
│ │                          special_characters = True
│ │                  else:
│ │                      special_characters = True
│ │  
│ │              # Detect important whitespace combinations.
│ │ @@ -729,15 +734,15 @@
│ │                  previous_break = True
│ │              else:
│ │                  previous_space = False
│ │                  previous_break = False
│ │  
│ │              # Prepare for the next character.
│ │              index += 1
│ │ -            preceeded_by_whitespace = (ch in u'\0 \t\r\n\x85\u2028\u2029')
│ │ +            preceded_by_whitespace = (ch in u'\0 \t\r\n\x85\u2028\u2029')
│ │              followed_by_whitespace = (index+1 >= len(scalar) or
│ │                      scalar[index+1] in u'\0 \t\r\n\x85\u2028\u2029')
│ │  
│ │          # Let's decide what styles are allowed.
│ │          allow_flow_plain = True
│ │          allow_block_plain = True
│ │          allow_single_quoted = True
│ │ @@ -1133,8 +1138,7 @@
│ │                          data = data.encode(self.encoding)
│ │                      self.stream.write(data)
│ │                      start = end
│ │              if ch is not None:
│ │                  spaces = (ch == u' ')
│ │                  breaks = (ch in u'\n\x85\u2028\u2029')
│ │              end += 1
│ │ -
│ │   --- PyYAML-3.13/lib/yaml/scanner.py
│ ├── +++ PyYAML-5.1/lib/yaml/scanner.py
│ │┄ Files similar despite different names (score: 6, lower is more similar)
│ │ @@ -120,18 +120,21 @@
│ │              for choice in choices:
│ │                  if isinstance(self.tokens[0], choice):
│ │                      return True
│ │          return False
│ │  
│ │      def peek_token(self):
│ │          # Return the next token, but do not delete if from the queue.
│ │ +        # Return None if no more tokens.
│ │          while self.need_more_tokens():
│ │              self.fetch_more_tokens()
│ │          if self.tokens:
│ │              return self.tokens[0]
│ │ +        else:
│ │ +            return None
│ │  
│ │      def get_token(self):
│ │          # Return the next token.
│ │          while self.need_more_tokens():
│ │              self.fetch_more_tokens()
│ │          if self.tokens:
│ │              self.tokens_taken += 1
│ │ @@ -512,15 +515,15 @@
│ │          self.tokens.append(BlockEntryToken(start_mark, end_mark))
│ │  
│ │      def fetch_key(self):
│ │          
│ │          # Block context needs additional checks.
│ │          if not self.flow_level:
│ │  
│ │ -            # Are we allowed to start a key (not nessesary a simple)?
│ │ +            # Are we allowed to start a key (not necessary a simple)?
│ │              if not self.allow_simple_key:
│ │                  raise ScannerError(None, None,
│ │                          "mapping keys are not allowed here",
│ │                          self.get_mark())
│ │  
│ │              # We may need to add BLOCK-MAPPING-START.
│ │              if self.add_indent(self.column):
│ │ @@ -560,15 +563,15 @@
│ │              # There cannot be two simple keys one after another.
│ │              self.allow_simple_key = False
│ │  
│ │          # It must be a part of a complex key.
│ │          else:
│ │              
│ │              # Block context needs additional checks.
│ │ -            # (Do we really need them? They will be catched by the parser
│ │ +            # (Do we really need them? They will be caught by the parser
│ │              # anyway.)
│ │              if not self.flow_level:
│ │  
│ │                  # We are allowed to start a complex value if and only if
│ │                  # we can start a simple key.
│ │                  if not self.allow_simple_key:
│ │                      raise ScannerError(None, None,
│ │ @@ -898,15 +901,15 @@
│ │                          % ch.encode('utf-8'), self.get_mark())
│ │          self.scan_line_break()
│ │  
│ │      def scan_anchor(self, TokenClass):
│ │          # The specification does not restrict characters for anchors and
│ │          # aliases. This may lead to problems, for instance, the document:
│ │          #   [ *alias, value ]
│ │ -        # can be interpteted in two ways, as
│ │ +        # can be interpreted in two ways, as
│ │          #   [ "value" ]
│ │          # and
│ │          #   [ *alias , "value" ]
│ │          # Therefore we restrict aliases to numbers and ASCII letters.
│ │          start_mark = self.get_mark()
│ │          indicator = self.peek()
│ │          if indicator == u'*':
│ │ @@ -1168,14 +1171,15 @@
│ │          u'v':   u'\x0B',
│ │          u'f':   u'\x0C',
│ │          u'r':   u'\x0D',
│ │          u'e':   u'\x1B',
│ │          u' ':   u'\x20',
│ │          u'\"':  u'\"',
│ │          u'\\':  u'\\',
│ │ +        u'/':   u'/',
│ │          u'N':   u'\x85',
│ │          u'_':   u'\xA0',
│ │          u'L':   u'\u2028',
│ │          u'P':   u'\u2029',
│ │      }
│ │  
│ │      ESCAPE_CODES = {
│ │ @@ -1268,15 +1272,15 @@
│ │                  chunks.append(self.scan_line_break())
│ │              else:
│ │                  return chunks
│ │  
│ │      def scan_plain(self):
│ │          # See the specification for details.
│ │          # We add an additional restriction for the flow context:
│ │ -        #   plain scalars in the flow context cannot contain ',', ':' and '?'.
│ │ +        #   plain scalars in the flow context cannot contain ',' or '?'.
│ │          # We also keep track of the `allow_simple_key` flag here.
│ │          # Indentation rules are loosed for the flow context.
│ │          chunks = []
│ │          start_mark = self.get_mark()
│ │          end_mark = start_mark
│ │          indent = self.indent+1
│ │          # We allow zero indentation for scalars, but then we need to check for
│ │ @@ -1287,26 +1291,20 @@
│ │          while True:
│ │              length = 0
│ │              if self.peek() == u'#':
│ │                  break
│ │              while True:
│ │                  ch = self.peek(length)
│ │                  if ch in u'\0 \t\r\n\x85\u2028\u2029'   \
│ │ -                        or (not self.flow_level and ch == u':' and
│ │ -                                self.peek(length+1) in u'\0 \t\r\n\x85\u2028\u2029') \
│ │ -                        or (self.flow_level and ch in u',:?[]{}'):
│ │ +                        or (ch == u':' and
│ │ +                                self.peek(length+1) in u'\0 \t\r\n\x85\u2028\u2029'
│ │ +                                      + (u',[]{}' if self.flow_level else u''))\
│ │ +                        or (self.flow_level and ch in u',?[]{}'):
│ │                      break
│ │                  length += 1
│ │ -            # It's not clear what we should do with ':' in the flow context.
│ │ -            if (self.flow_level and ch == u':'
│ │ -                    and self.peek(length+1) not in u'\0 \t\r\n\x85\u2028\u2029,[]{}'):
│ │ -                self.forward(length)
│ │ -                raise ScannerError("while scanning a plain scalar", start_mark,
│ │ -                    "found unexpected ':'", self.get_mark(),
│ │ -                    "Please check http://pyyaml.org/wiki/YAMLColonInFlowContext for details.")
│ │              if length == 0:
│ │                  break
│ │              self.allow_simple_key = False
│ │              chunks.extend(spaces)
│ │              chunks.append(self.prefix(length))
│ │              self.forward(length)
│ │              end_mark = self.get_mark()
│ │ @@ -1440,14 +1438,7 @@
│ │              else:
│ │                  self.forward()
│ │              return u'\n'
│ │          elif ch in u'\u2028\u2029':
│ │              self.forward()
│ │              return ch
│ │          return u''
│ │ -
│ │ -#try:
│ │ -#    import psyco
│ │ -#    psyco.bind(Scanner)
│ │ -#except ImportError:
│ │ -#    pass
│ │ -
```
-----BEGIN PGP SIGNATURE-----

iQIzBAEBCgAdFiEEC8E1El6y/5oPiO4cxl/wB8dXZu0FAly2CYQACgkQxl/wB8dX
Zu0KeA//SRi6kEL98Vm32LUBjWrNPdJDj8qJSBpRM2tII0trAEKgWop2ADM+PbFd
NDk3MYGXKxJ6RQmL6EIB1eWTLR62zVfLm82wdOZKlklM6gkq+lg9deqssTBjkmuU
U9zSbKCitOpJEvcr5iOKc6PaR5xjZV/6P1HXn1B5HyvGjIQAEH7q+ds3yw9MSkjb
lZz/Hq+80dPzoKRoI2vNJS4dNtjZANg76KHEpHZTskEHuUAWarTf07aO0hBgx5iJ
TSZezDMrIbk/6ZyEeBwQKOAB81v3+IMrTB0OuDppmi0t4qdp+9R4o4mPGRRqNNSk
DBg1PannL4ubcjXAtVqnNcoZAZXrMWVwfaUuizC02YzFEBQNd4O25qAFL+PHtVTi
vq75G2ywgWPRnYSGWkk50JGoye6BZUJvGXS9FHjrTRkclj19zAdDe5SZsrmz+AY/
SASSvlHCeRIGnKvkCThBBH+hfaREbr81TXS538TAyL0NHLmfm/lbilT6rfOKJTnG
WBZ33jhxhml1PQsU8IEGk9Jy0kfeRSxC6Vs256s8/9lMcFbOyDh/hlHY7DNk9tsF
UCm+2oO6KLNUZ5cEHlo5TUvA0f1kWtrlwnG603xjsl/iY5kQM+5boSJql/WhAsg/
pGlu/nH3phvjIz3vQoJWcoY31Hkd10XgGZjNWidjE1mL186BJT8=
=rBJN
-----END PGP SIGNATURE-----
