## For server owners
Download the latest version from the releases page, or from spigot, and restart your server. Note that it is **NOT** recommended to reload your server in any circumstances once you have DimensionalBlocks loaded. Doing so could cause out of sync data, and blocks not properly interacting with each other.

## For plugin developers
### Github Packages
You will need to authenticate to github packages before you can use any of the packages available.

If you are using Maven, follow the steps [here](https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-apache-maven-for-use-with-github-packages). If you are using Gradle, follow the steps [here](https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-gradle-for-use-with-github-packages#authenticating-to-github-packages) instead.

### Maven
To use with maven, add this to your repositories:
```xml
<repository>
    <id>github</id>
    <url>https://maven.pkg.github.com/BananaPuncher714/DimensionalBlocks</url>
</repository>
```
Then, add this to your dependencies:
```xml
<dependency>
  <groupId>com.aaaaahhhhhhh.bananapuncher714</groupId>
  <artifactId>DimensionalBlockLibrary</artifactId>
  <version>1.1.9</version>
  <scope>provided</scope>
</dependency>
```