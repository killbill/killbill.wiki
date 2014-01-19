Summary of the steps (and gottcha) to release Killbill


# Killbill Release

* Step 1:  Pre-requisites
  * All code should be checked-in and all tests, fast and slow, run (`mvn clean install`). Ideally we only release from 'master'
  * Update `server/src/main/resources/update-checker/killbill-server-update-list.properties` with the new release info
  * If `killbill-api` and/or `killbill-plugin-api` were changed, regenerate the `killbill` gem and update all plugins with the latest version. Update test plugins in `beatrix/src/test/resources/`
  * If JAX-RS was changed, regenerate the `killbill-client` gem and update Kaui. Regenerate the docs as well.
* Step 2: release prepare
`> mvn release:clean release:prepare`

This will create a tag. 

* Step 3: release perform (checkout locally the repo as a workaround to GitHub timeouts)
`> mvn release:perform -DlocalCheckout=true`

If that steps fails, you can restart it by specifying the tag:

`mvn -DconnectionUrl=scm:git:git@github.com:killbill/killbill.git -Dtag=your_tag release:perform`

* Step 4: Close and release the repo:
`> cd target/checkout ; mvn nexus-staging:release -Psonatype-oss-release`

This can fail with signature errors, e.g.:
```
Waiting for operation to complete.......................................

[ERROR]
[ERROR] Nexus Staging Rules Failure Report
[ERROR] ==================================
[ERROR]
[ERROR] Repository "comning-1234" failures
[ERROR]   Rule "signature-staging" failures
[ERROR]     * Invalid Signature: '/com/ning/billing/killbill-beatrix/0.3.6/killbill-beatrix-0.3.6-tests.jar.asc' is not a valid signature for 'killbill-beatrix-0.3.6-tests.jar'.
[ERROR]     * Invalid Signature: '/com/ning/billing/killbill-beatrix/0.3.6/killbill-beatrix-0.3.6-test-sources.jar.asc' is not a valid signature for 'killbill-beatrix-0.3.6-test-sources.jar'.
[ERROR]     * Invalid Signature: '/com/ning/billing/killbill-osgi-bundles-test-payment/0.3.6/killbill-osgi-bundles-test-payment-0.3.6-jar-with-dependencies.jar.asc' is not a valid signature for 'killbill-osgi-bundles-test-payment-0.3.6-jar-with-dependencies.jar'.
[ERROR]
[ERROR]
```

If that happens, keep re-trying the **nexus-staging:release** goal. In my testing, you need **N** numbers of retries, where **N** is the original number of invalid signatures (after each run, you should have less and less errors).

Alternatively, you can follow the steps [here](http://www.sonatype.com/books/nexus-book/reference/staging-sect-managing-staging.html).

If you are having some issues and need to (re) upload the all the artifacts, you can do it manually:
Go in the checkout/target directory:
`jar -cvf bundle.jar project.pom project.pom.asc project.jar project.jar.asc ....`

where project is the name of your repo and include as many artifact with their signature as you have.

Then you need to go under 'Staging Upload' and select 'Upload Mode' = 'Artifact Bundle', and select the bundle you just created.



# Pre-requisites 

[maven tips for github](http://www.sonatype.com/people/2009/09/maven-tips-and-tricks-using-github/)

You need to setup the file `~/.m2/settings.xml` with the correct entries:

* Under server section:
`   <servers>

        <server>
            <id>sonatype-nexus-snapshots</id>
            <username>your_username</username>
            <password>****</password>
        </server>
        <server>
            <id>sonatype-nexus-staging</id>
            <username>your_username</username>
            <password>*****</password>
        </server>
        <server>
            <id>ossrh-releases</id>
            <username>your_username</username>
            <password>*******</password>
        </server>
    </servers>
`

* Under profile section:

`       <profile>
          <id>github</id>
           <properties>
             <github.global.userName>github_username</github.global.userName>
             <github.global.password>********</github.global.password>
           </properties>
        </profile>
        <profile>
            <id>open-source</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <repositories>
                <repository>
                    <id>sonatype-nexus-release</id>
                    <name>Sonatype Nexus Release</name>
                    <url>
                        https://oss.sonatype.org/content/groups/public/
                    </url>
                    <releases>
                        <enabled>true</enabled>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </repository>
            </repositories>
        </profile>
`

* Under activeProfiles:

`   <activeProfiles>
      <activeProfile>github</activeProfile>
    </activeProfiles>`