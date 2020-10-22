# Introduction

Maven plugins used: Jacoco and SureFire to run tests and generate code coverage reports on running tests.

## Add jacoco to an existing project

* In `pom.xml` add the following plugin to `<plugins>`
```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>${jacoco.version}</version>
    <configuration> <!-- Any configurations go here -->
        <excludes> <!-- These are files/packages to exclude when generating the code coverage report -->
            <!-- These are optional, even the configuration tag above and can be removed -->
            <exclude>com/eligibility/benefit/util/**/*</exclude>
            <exclude>com/eligibility/benefit/model/**/*</exclude>
            <exclude>**/*Configuration.*</exclude>
            <exclude>**/*Config.*</exclude>
            <exclude>**/*Application.*</exclude>
        </excludes>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <!-- This will run the jacoco:report goal when running mvn package -->
            <id>report</id>
            <phase>prepare-package</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

## Generate reports

* Run `mvn clean package` to create an executable and run the tests. This will also create the code coverage report
   * **Note** Run `mvn test` to run tests alternatively

* By default jacoco will create reports in HTML, CSV, and XML formats. Also, it will create a jacoco binary file. Folder: `target/site/jacoco`

## Adding Jacoco reports to CodeCov

* [CodeCov Github Actions](https://github.com/codecov/codecov-action) is the documentation for Github Actions plugin to generate the code coverage report

* [CodeCov](https://codecov.io) is the official link for CodeCov tool. You don't need to create an account to make use of the features

* Add the following to your `.github/workflow.yml` file. This will go under `jobs.<job>.steps` as a new step for the job. Example workflow file at the end.

```yml
- name: Upload Jacoco Report to CodeCov
  uses: codecov/codecov-action@v1
  with:
      file: target/site/jacoco/jacoco.xml
```

## Example Workflow.yml file

The following yml file creates a new workflow called `Maven CI/CD` and runs the jobs on all `pushes` and `pull requests`. Jobs are defined under the `jobs` key. Eg: `build_and_test` below is a job with the name build_and_test. The `steps` key define the steps for each job. Each job is isolated from others so if there are any artifacts like jar files to be shared, they should be uploaded to a shared storage then downloaded in the next job. See step name `Upload jar file` for an example of upload and `Download jar file` step of the `build-docker-image` for an example of download.

```yml
name: Maven CI/CD

on: [ push, pull_request ]

jobs:
  build_and_test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repo
        uses: actions/checkout@v2
      - name: Setup JDK8
        uses: actions/setup-java@v1
        with:
          java-version: 1.8
      - name: maven build and test
        run: mvn clean package
      - name: Upload jar file
        uses: actions/upload-artifact@v2
        with:
          name: app
          path: target/*.jar
      - name: Save Jacoco Artifact
        uses: actions/upload-artifact@v2
        with:
          name: jacoco-report
          path: target/site/jacoco
      - name: Upload Jacoco Report to CodeCov
        uses: codecov/codecov-action@v1
        with:
          file: target/site/jacoco/jacoco.xml

  build-docker-image:
    name: Docker Build and Deploy
    runs-on: ubuntu-latest
    needs: [ build_and_test ]
    steps:
      - uses: actions/checkout@v2
      - name: Download jar file
        uses: actions/download-artifact@v2
        with:
          name: app
      - name: Set Tag Name
        run: |
          if [[ "$GITHUB_REF" == *"master"* ]]; then
            echo "Using latest tag name"
            echo "TAG_NAME=latest" >> $GITHUB_ENV
          else
            echo "Using Branch Name $GITHUB_REF"
            echo "TAG_NAME=$(echo $GITHUB_REF | cut -d'/' -f 3- | tr /-+\ _)" >> $GITHUB_ENV
          fi
      - name: Login to Docker Hub
        run: docker login -u ${{ secrets.DOCKER_USERNAME }} -p ${{ secrets.DOCKER_PASSWORD }}
      - name: Build Container image
        run: |
          echo "Tag name: $TAG_NAME"
          docker build --build-arg JAR_FILE=*.jar -t ${{ secrets.DOCKER_REPO }}:$TAG_NAME .
      - name: Publish Docker image
        run: docker push ${{ secrets.DOCKER_REPO }}
```