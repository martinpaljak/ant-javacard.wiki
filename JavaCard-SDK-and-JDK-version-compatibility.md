
> [!NOTE]
> **The RECOMMENDED JDK for business use (JavaCard 2.2.X and 3+) is JDK-11**

> [!TIP]
> For new projects targeting modern JavaCards (3.0.4+) JDK-17 **SHOULD** be used.

> For legacy JavaCard work (using JavaCard 2.X.X SDK-s as `jckit`/`$JC_HOME` OR targeting JavaCard 2.1.X) JDK-8 is REQUIRED. 

See also end of life dates: https://endoflife.date/java. This project is only tested with LTS JDK-s.

> [!IMPORTANT]
> **Remember to set `$JAVA_HOME` to point to the right JDK!**

## Version map

The supported [Java class file version](https://en.wikipedia.org/wiki/Java_class_file) mapping against major JDK releases is as follows (_italics_ is class file version) :


| JavaCard SDK | Converter takes | Tools are | Runs on |
| ------------ | ------------- | --- | --- |
| v2.1.1       | 1.1 (_45_)    | _45_ | JDK-8 |
| v2.1.2       | 1.1 (_45_)    | _45_ | JDK-8 |
| v2.2.1       | 1.2 (_46_)    | _46_ | JDK-8 |
| v2.2.2       | 1.5 (_49_)    | _49_ | JDK-8 |
| v3.0.3       | 1.6 (_50_)    | _50_ | JDK-8 to JDK-11 |
| v3.0.4       | 1.6 (_50_)    | _50_ | JDK-8 to JDK-11 |
| v3.0.5u4     | 1.7 (_51_)    | _51_ | JDK-8 to JDK-17 |
| v3.1.0       | 1.7 (_51_)    | _51_ | JDK-8 to JDK-17 |
| v24.0        | 1.7 (_51_)    | _51_ | JDK-8 to JDK-17 |
| v24.1        | 1.7 (_51_)    | _55_ | JDK-11 to JDK-17 |
| v25.0        | 10 (_54_)     | _52_ | JDK-8 and later |
| v25.1        | 10 (_54_)     | _52_ | JDK-8 and later |
| v26.0        | 10 (_54_)     | _52_ | JDK-8 and later |

## Notes

An SDK runs when the JDK loads its tools _and_ `javac` still writes something its converter
takes. v24.1 is the only SDK whose own tools are too new for JDK-8.

- JDK-8 (_52_) minimum target version is 1.1, end-of-life is **2030**
- JDK-11 (_55_) minimum target version is 1.6 (supports JC SDK v3.0.3 and later), end-of-life is **2026**
- JDK-17 (_61_) minimum target version is 1.7 (supports JC SDK v3.0.5u4 and later), end-of-life is **2029**
- JDK-21 (_65_) minimum target version is 1.8 and is only supported with v25.0 onwards
- JDK-25 (_69_) minimum target version is 1.8 and is only supported with v25.0 onwards
- _JC SDK v3.1.0 includes new (v2.3) format export files for 3.0.4 and 3.0.5_
- _JC SDK v24.0 and later include new (v2.3) format export files for 3.0.4, 3.0.5 and 3.1.0_
- **JC SDK v24.1 requires JDK-11 or JDK-17 to run, but v25.0 again supports JDK-8 and adds support for JDK-21 and JDK-25**
- _the converter of v25.0 and later accepts class file version 10: ant-javacard compiles with `-source`/`-target` 10 on JDK-11 and later, 1.8 on JDK-8_
