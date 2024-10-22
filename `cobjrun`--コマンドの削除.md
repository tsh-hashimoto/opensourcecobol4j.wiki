# 経緯
[Issue](https://github.com/opensourcecobol/opensourcecobol4j/issues/514) より

# 対応の概略
1. `cobjrun` コマンドのソースコードが格納されているディレクトリを削除する。
2. トップディレクトリにある `Makefile.am` を編集して、`1.` で削除したディレクトリをビルド対象から外す。
3. トップディレクトリで `autoreconf` コマンドを実行して、ビルド関連のファイルを更新する。

# 実際の対応
1. `cobjrun` コマンドのソースコードが格納されているディレクトリを削除する。
    * `bin` ディレクトリにあったので、`rm -rf bin` で削除した。
2. トップディレクトリにある `Makefile.am` を編集して、`1.` で削除したディレクトリをビルド対象から外す。
    * `bin_SCRIPTS` のところで `SUBDIRS = lib cobj bin config copy tests libcobj` とあったので、`bin` を削除した。
    * `dist-hook` の `chmod 644 $(distdir)/bin/cob-config.in` を削除した。
3. トップディレクトリで `autoreconf` コマンドを実行して、ビルド関連のファイルを更新する。
    * 最初に `autoreconf` とだけ実行するとエラーが出た。
      ```shell
      $ autoreconf
      aclocal: warning: couldn't open directory 'm4': No such file or directory
      configure.ac:160: warning: The macro `AC_HEADER_STDC' is obsolete.
      configure.ac:160: You should run autoupdate.
      ./lib/autoconf/headers.m4:704: AC_HEADER_STDC is expanded from...
      configure.ac:160: the top level
      configure.ac:154: error: possibly undefined macro: AC_LIBTOOL_DLOPEN
            If this token and others are legitimate, please use m4_pattern_allow.
            See the Autoconf documentation.
      configure.ac:155: error: possibly undefined macro: AC_LIBTOOL_WIN32_DLL
      configure.ac:156: error: possibly undefined macro: AC_PROG_LIBTOOL
      autoreconf: error: /usr/bin/autoconf failed with exit status: 1
      ``` 
    * `autoreconf -i` と実行する。
    * 改めて `autoreconf` と実行する。
      ```shell
      $ autoreconf
      aclocal: warning: couldn't open directory 'm4': No such file or directory
      configure.ac:160: warning: The macro `AC_HEADER_STDC' is obsolete.
      configure.ac:160: You should run autoupdate.
      ./lib/autoconf/headers.m4:704: AC_HEADER_STDC is expanded from...
      configure.ac:160: the top level
      configure.ac:454: error: required file 'bin/cob-config.in' not found
      configure.ac:454: error: required file 'bin/Makefile.in' not found
      cobj/Makefile.am:33: warning: '%'-style pattern rules are a GNU make extension
      cobj/Makefile.am:36: warning: '%'-style pattern rules are a GNU make extension
      cobj/Makefile.am:39: warning: '%'-style pattern rules are a GNU make extension
      lib/Makefile.am:22: error: library used but 'RANLIB' is undefined
      lib/Makefile.am:22:   The usual way to define 'RANLIB' is to add 'AC_PROG_RANLIB'
      lib/Makefile.am:22:   to 'configure.ac' and run 'autoconf' again.
      libcobj/Makefile.am:70: warning: whitespace following trailing backslash
      tests/Makefile.am:252: warning: '%'-style pattern rules are a GNU make extension
      parallel-tests: error: required file './test-driver' not found
      parallel-tests:   'automake --add-missing' can install 'test-driver'
      tests/Makefile.am:183: warning: variable 'cobj_idx_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:183: library has 'cobj_idx' as canonical name (possible typo)
      tests/Makefile.am:144: warning: variable 'command_line_options_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:144: library has 'command_line_options' as canonical name (possible typo)
      tests/Makefile.am:78: warning: variable 'data_rep_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:78: library has 'data_rep' as canonical name (possible typo)
      tests/Makefile.am:101: warning: variable 'i18n_sjis_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:101: library has 'i18n_sjis' as canonical name (possible typo)
      tests/Makefile.am:87: warning: variable 'i18n_utf8_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:87: library has 'i18n_utf8' as canonical name (possible typo)
      tests/Makefile.am:112: warning: variable 'jp_compat_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:112: library has 'jp_compat' as canonical name (possible typo)
      tests/Makefile.am:190: warning: variable 'misc_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:190: library has 'misc' as canonical name (possible typo)
      tests/Makefile.am:66: warning: variable 'run_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:66: library has 'run' as canonical name (possible typo)
      tests/Makefile.am:47: warning: variable 'syntax_DEPENDENCIES' is defined but no program or
      tests/Makefile.am:47: library has 'syntax' as canonical name (possible typo)
      autoreconf: error: automake failed with exit status: 1
      ```
## `autoreconf` のエラー対応
```shell
configure.ac:454: error: required file 'bin/cob-config.in' not found
configure.ac:454: error: required file 'bin/Makefile.in' not found
```
-> `configure.ac` の該当部分を削除する。

```shell
lib/Makefile.am:22: error: library used but 'RANLIB' is undefined
      lib/Makefile.am:22:   The usual way to define 'RANLIB' is to add 'AC_PROG_RANLIB'
      lib/Makefile.am:22:   to 'configure.ac' and run 'autoconf' again.
```
-> `lib/Makefile.am` に `AC_PROG_RANLIB` を追加する。

```shell
parallel-tests: error: required file './test-driver' not found
parallel-tests:   'automake --add-missing' can install 'test-driver'
```
-> 'automake --add-missing' を実行して再度 `autoreconf` を実行する。

# 対応結果
* [PR#515](https://github.com/opensourcecobol/opensourcecobol4j/pull/515)
  * `cobjrun` コマンドは削除しないことになったので、このPRはクローズされた。