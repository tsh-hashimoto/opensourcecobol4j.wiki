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

この関数を呼び出している箇所はいくつかあったが、関係ありそうなのは `joutput_init_method` の以下の部分（一部を抜粋）。

```c
/* CobolDataStorage型変数の初期化(定数) */
if (base_cache) {
  joutput_line("/* Data storage */\n");
  joutput_line("cob_unifunc = null;\n");
  base_cache = list_cache_sort(base_cache, &base_cache_cmp);
  prevprog = NULL;
  // EDIT
  for (blp = base_cache; blp; blp = blp->next) {
    char *base_name = get_java_identifier_base(blp->f);
    if (blp->curr_prog != prevprog) {
      prevprog = blp->curr_prog;
      joutput_prefix();
      joutput("/* PROGRAM-ID : %s */\n", prevprog);
      joutput_prefix();
      joutput("%s = new CobolDataStorage(%d);", base_name,
              blp->f->memory_size);
    } else {
      joutput_prefix();
      joutput("%s = new CobolDataStorage(%d);", base_name,
              blp->f->memory_size);
    }
    free(base_name);
    joutput("\t/* %s */\n", blp->f->name);
  }
  int i;
  for (i = 0; i < data_storage_cache_count; ++i) {
    struct data_storage_list *entry = sorted_data_storage_cache[i];
    if (is_call_parameter(entry->top) && entry->f != entry->top) {
      continue;
    }
    joutput_prefix();
    joutput_field_storage(entry->f, entry->top);
    joutput(" = ");
    char *base_name = get_java_identifier_base(entry->top);
    joutput("%s", base_name);
    free(base_name);
    if (entry->f->offset != 0) {
      joutput(".getSubDataStorage(%d)", entry->f->offset);
    }
    joutput(";\n");
  }
  joutput("\n");
  joutput_line("/* End of data storage */\n\n");
}
```

`base_cache` にもとづいてデータ項目の処理をしていると思われる。`base_cache` に入っている、集団項目を含めたすべてのデータ項目に対して連番を振るようにするというやり方でやってみる。

# 実際の対応


# 対応の結果