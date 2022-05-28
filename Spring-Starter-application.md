# ## # Create Spring boot application with 

```
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-vault-config</artifactId>
```

## version of dependency are:
```
<parent>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-parent</artifactId>
   <version>2.3.2.RELEASE</version>
   <relativePath/> <!-- lookup parent from repository -->
</parent>

<properties>
  <java.version>11</java.version>
  <spring-cloud.version>Greenwich.SR2</spring-cloud.version>
</properties>

```

## Dependency management for spring cloud

```
      <dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>${spring-cloud.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
```
open application in desired IDE [Next](https://github.com/Akavakon72/vault-configuration/wiki/Vault-Installation-and-getting-started.)




