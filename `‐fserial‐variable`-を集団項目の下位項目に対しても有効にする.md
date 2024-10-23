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

上記のCOBOLプログラムを `cobj -fserial-variable xxx` で変換したとき、以下のようなJavaプログラムにしたい。**※※※要確認※※※**

```java
b_1 = new CobolDataStorage(4);	/* RETURN-CODE */
b_5 = new CobolDataStorage(18);	/* grp */
b_8 = new CobolDataStorage(9);	/* c */
b_9 = new CobolDataStorage(9);	/* d */
b_1_a__grp = b_5;
b_2_b__grp = b_5.getSubDataStorage(9);
```

# 対応の概略
今回の `-fserial-variable` のように、先頭に `f` がついているものはフラグとして扱われるオプションになる。そのフラグは、以下のように `flag.def` で定義されている。
```
CB_FLAG (cb_flag_serial_variable, "serial-variable",
	 N_("Instead of embedding COBOL variable names in Java variable names, give them serial numbers."))
```

# 実際の対応

# 対応の結果