<!-- TOC -->

- [1. Upgrade Version](#1-upgrade-version)
  - [1.1. release-as](#11-release-as)
  - [1.2. prerelease](#12-prerelease)
- [2. Check CHANGELOG.md](#2-check-changelogmd)
- [3. Push tags to remote repository](#3-push-tags-to-remote-repository)
- [4. Publish package](#4-publish-package)
- [5. Edit release note in github](#5-edit-release-note-in-github)

<!-- /TOC -->

# 1. Upgrade Version

**Suppose the last version of your code is `1.0.0`**

## 1.1. release-as

```sh
npm run release -- --release-as minor  # major, minor, patch
# Or
npm run release -- --release-as 1.1.0
```

## 1.2. prerelease

Use the flag `--prerelease` to generate pre-releases

Such as `1.0.1-alpha.0`, `1.0.1-beta.0`, `1.0.1-rc.0`

```sh
npm run release -- --prerelease alpha # alpha, beta, rc
```

> NOTE: you can combine `--release-as` and `--prerelease` to generate a release. This is useful when publishing experimental feature(s).

> NOTE: If you have your GPG key set up, add the `--sign` or `-s` flag to your command.

See more: 
- [standard-version](https://github.com/conventional-changelog/standard-version)
- [Semantic Versioning 2.0.0](https://semver.org/)

# 2. Check CHANGELOG.md

If you need to adjust changelog, you should run those commands after adjusted:

```sh
git reset HEAD~
git add .
git cz
# choose chore -> release -> x.x.x
``` 

# 3. Push tags to remote repository

```sh
git push origin --tags

# If you have changed CHANGELOG.md, you should follow those commands at first
git tag -d vx.x.x # delete local latest tag
git push origin --delete tag vx.x.x # delete remote latest tag
git tag -a vx.x.x -m 'chore(release): x.x.x' # patch latest tag
git push origin --tags 
```

# 4. Publish package

```sh
npm login
npm publish
```

# 5. Edit release note in github

Copy the changelog of the latest version, then paste on [repo releases page](https://github.com/G-Explorer/earth-ui/releases):

<img width="650" alt="image" src="https://user-images.githubusercontent.com/12554487/44348228-73ed1100-a4cc-11e8-96db-adfc1019b07a.png">

