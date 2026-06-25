# Dependencies

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/cicd-pipeline-train-schedule-pipelines`](https://github.com/rseshi1/cicd-pipeline-train-schedule-pipelines)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:18 UTC

## Dependency manifests detected

- `package.json`
- `build.gradle`

### npm dependencies

- `cookie-parser`
- `debug`
- `express`
- `http-errors`
- `jade`
- `lowdb`
- `morgan`
- `npm`
### npm devDependencies

- `mocha`
- `supertest`
### `build.gradle` (excerpt)

```
plugins {
  //inlude the nodeJS plugin to execute nodejs and npm tasks
  id "com.moowork.node" version "1.2.0"
}

node {
	download = true
	version = "9.11.1"
	npmVersion = "5.6.0"
}

//declare a build task
task build

//declare a task to create a zip of the app
task zip(type: Zip) {
	from ('.') {
		include "*"
		include "bin/**"
		include "data/**"
		include "node_modules/**"
		include "public/**"
		include "routes/**"
		include "views/**"
	}
	destinationDir(file("dist"))
	baseName "trainSchedule"
}

//declare task dependencies
build.dependsOn zip
zip.dependsOn npm_build
npm_build.dependsOn npm_test
npm_test.dependsOn npmInstall
npm_build.dependsOn npmInstall
```

## Concerns

- Confirm versions are pinned and free of known CVEs (run `npm audit` / `pip-audit`).
- Prefer dependency versions published >7 days ago to reduce supply-chain risk.
