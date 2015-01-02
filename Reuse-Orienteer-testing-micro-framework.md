To reuse Orienteer testing micro-framework please follow instructions:

### Configure your pom.xml properly

A long with common dependency on Orienteer 

```xml
<dependency>
	<groupId>ru.ydn.orienteer</groupId>
	<artifactId>orienteer-core</artifactId>
	<version>${orienteer.version}</version>
</dependency>
```
include dependency to Orienteer tests
```xml
<dependency>
	<groupId>ru.ydn.orienteer</groupId>
	<artifactId>orienteer-core</artifactId>
	<version>${orienteer.version}</version>
	<type>test-jar</type>
	<scope>test</scope>
</dependency>
```
And that's all. You are ready to...
### Use Orienteer testing micro-framework

Specify proper runner on your test classes
```java
@RunWith(OrienteerTestRunner.class)
@Singleton
public class TestMyFunctionality
{
   @Inject
   private WicketTester tester;

   ....
}
```