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

## 完成形
上記のCOBOLプログラムを `cobj -fserial-variable xxx` で変換したとき、以下のようなJavaプログラムにしたい。

```java
```

# 対応の概略

# 実際の対応

# 対応の結果