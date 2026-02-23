---
name: build
description: Generate a Tekton Task that clones a project, runs Maven to build the project, and uses buildh to build and push the container.
metadata:
  version: "0.1"
  author: "Alex Soto"
  standard: "agentskills.io"
---

# Tekton Build And Push

Generate the Kubernetes `Secret` and `ServiceAccount` to define the docker-registry data.

## Instructions for Bob

### Step 1: Generate a Tekton Task with all required steps

The task should receive as parameters the git url, the git revision defaulting to main, the dockerfile location, and the image name.

1. Use the `alpine/git` container to run the `git clone` command.
2. Use the `maven:3.9.12-eclipse-temurin-25-alpine` container to run the `mvn -B clean package -DskipTests` command.
3. Use the `quay.io/buildah/stable` container to use buildah to build and push the container. The tag of the image must be the short version of commit SHA.

The following snippet shows an example:

```yaml
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: java-build-and-push
spec:
  params:
    - name: git-url
      type: string
    - name: git-revision
      type: string
      default: main
    - name: dockerfile
      type: string
    - name: image-name
      type: string
  workspaces:
    - name: source
  results:
    - name: image-digest
      description: Image digest
  steps:

    - name: clone
      image: alpine/git
      script: |
        git clone $(params.git-url) .
        git checkout $(params.git-revision)

    - name: maven-build
      image: maven:3.9.12-eclipse-temurin-25-alpine
      workingDir: $(workspaces.source.path)
      script: |
        mvn -B clean package -DskipTests

    - name: build-and-push
      image: quay.io/buildah/stable
      securityContext:
        privileged: true
      workingDir: $(workspaces.source.path)
      script: |
        COMMIT_SHA=$(git rev-parse --short HEAD)

        buildah bud -f $(params.dockerfile) \
          -t $(params.image-name):$COMMIT_SHA \
          -t $(params.image-name):latest .

        buildah push $(params.image-name):$COMMIT_SHA
        buildah push $(params.image-name):latest
```


## Critical
- Always generat the task, it is not necessary to create a `TaskRun` or a `Pipeline` as this will be exposed in another skill.