# 経緯
## [Issue](https://github.com/tsh-ms/OSS-management/issues/70) より
```cobol
       IDENTIFICATION          DIVISION.
       PROGRAM-ID.             l.
       ENVIRONMENT             DIVISION.
       DATA                    DIVISION.
       WORKING-STORAGE         SECTION.
       01 grp.
         03 a PIC 9(09).
         03 b PIC X(09).
       01 c PIC 9(09).
       01 d PIC X(09).
       LINKAGE                 SECTION.
       PROCEDURE DIVISION.
           DISPLAY a b.
```

上記のようなCOBOLプログラムがあったときに、以下のようなJavaプログラムに変換される。

```java
b_1 = new CobolDataStorage(4);	/* RETURN-CODE */
b_5 = new CobolDataStorage(18);	/* grp */
b_8 = new CobolDataStorage(9);	/* c */
b_9 = new CobolDataStorage(9);	/* d */
b_a__grp = b_5;
b_b__grp = b_5.getSubDataStorage(9);
```

ちなみに、`-fserial-variable` を付けずに変換すると以下のようになる。
```java
b_RETURN_CODE = new CobolDataStorage(4);  /* RETURN-CODE */
b_grp = new CobolDataStorage(18);  /* grp */
b_c = new CobolDataStorage(9);	/* c */
b_d = new CobolDataStorage(9);	/* d */
b_a__grp = b_grp;
b_b__grp = b_grp.getSubDataStorage(9);
```

上記のCOBOLプログラムを `cobj -fserial-variable xxx` で変換したとき、以下のようなJavaプログラムにしたい。

```java
b_1 = new CobolDataStorage(4);	/* RETURN-CODE */
b_2 = new CobolDataStorage(18);	/* grp */
b_3 = b_2                        /* a */
b_4 = b_2.getSubDataStorage(9);  /* b */
b_5 = new CobolDataStorage(9);	/* c */
b_6 = new CobolDataStorage(9);	/* d */
```

# 対応の概略
今回の `-fserial-variable` のように、先頭に `f` がついているものはフラグとして扱われるオプションになる。そのフラグは、以下のように `flag.def` で定義されている。

```
CB_FLAG (cb_flag_serial_variable, "serial-variable",
	 N_("Instead of embedding COBOL variable names in Java variable names, give them serial numbers."))
```

実際にJavaコードを生成しているのは `codegen.c` なので、このフラグが使われているところを探す。`codegen.c` で `cb_flag_serial_variable` を使っているところは `*get_java_identifier_field` と `*get_java_identifier_base` の2つ。変数にプレフィックス `b_` を付けているのは `*get_java_identifier_base` の方。

```c
static char *get_java_identifier_base(struct cb_field *f) {
  char *buf = malloc(COB_SMALL_BUFF);
  if (cb_flag_serial_variable) {
    sprintf(buf, "%s%d", CB_PREFIX_BASE, f->id);
  } else if (cb_flag_short_variable) {
    strcpy(buf, CB_PREFIX_BASE);
    strcpy_identifier_cobol_to_java(buf + strlen(CB_PREFIX_BASE), f->name);
  } else {
    strcpy(buf, CB_PREFIX_BASE);
    get_java_identifier_helper(f, buf + strlen(CB_PREFIX_BASE));
  }
  return buf;
}
```

# 実際の対応

# 対応の結果