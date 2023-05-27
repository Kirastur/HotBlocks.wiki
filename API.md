## Maven
Before you can use the API, you must first include the _HotBlocks_ Artifact into your plugin build. For this you must add the following lines to your _pom.xml_ file.

    <repositories>
        ....
        <!-- This adds the Polarwolf repository to the build -->
        <repository>
            <id>polarwolf-repo</id>
            <url>https://polarwolf.de/mvn-repo/</url>
        </repository>
        ....
    </repositories>

    <dependencies>
        ....
        <!--This adds HotBlocks to the build -->
        <dependency>
            <groupId>de.polarwolf</groupId>
            <artifactId>HotBlocks</artifactId>
            <version>2.2</version>
            <scope>provided</scope>
        </dependency>
        ....
    </dependencies>

## API-Provider
Before you can use the HotBlocksAPI, you must fetch the HotBlocksAPI-Object first.

    HotBlocksAPI hbAPI = HotBlocksProvider.getAPI();

With this API-Object you can execute all functions as described in the following chapters.

Internally the plugin is divided into sections called "Managers". The HotBlocksAPI is a comprehensive function-library presenting access to all the functions exported by the different managers.

Please see the sidebar on the right to select a topic.
