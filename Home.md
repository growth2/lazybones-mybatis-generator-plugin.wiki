Welcome to the lazybones-mybatis-generator-plugin wiki!

# feature
1. write javadoc using Database comment(tested with Oracle).
1. set INSERT default value
1. set UPDATE default value
1. l10n(english, korean)

# Running MyBatis Generator With Maven
## pom.xml

    <plugin>
    	<groupId>org.mybatis.generator</groupId>
    	<artifactId>mybatis-generator-maven-plugin</artifactId>
    	<configuration>
    		<configurationFile>${project.build.testOutputDirectory}/generatorConfig.xml</configurationFile>
    		<verbose>true</verbose>
    		<overwrite>true</overwrite>
    	</configuration>
    	<executions>
    		<execution>
    			<id>Generate MyBatis Artifacts</id>
    			<phase>generate-sources</phase>
    			<!--
    			<goals>
    				<goal>generate</goal>
    			</goals>
    			-->
    		</execution>
    	</executions>
    	<dependencies>
    		<dependency>
    			<groupId>com.oracle</groupId>
    			<artifactId>ojdbc6</artifactId>
    			<version>${oracle.version}</version>
    		</dependency>
    		<dependency>
    			<groupId>org.mybatis.generator.plugins</groupId>
    			<artifactId>lazybones-mybatis-generator-plugin</artifactId>
    			<version>0.0.1-SNAPSHOT</version>
    		</dependency>
    	</dependencies>
    </plugin>

# To do
1. custom javadoc format