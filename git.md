```shell
git fetch --all; git pull origin $(git rev-parse --abbrev-ref HEAD) --ff-only
```

```shell
git log --pretty=format:"%cI %H %an %s" --max-count=10 | cat

git log --pretty=format:"%cI %H %an%n%B" --max-count=10 | cat

git log --pretty=format:"%cI %H %an%n%B%n----" --max-count=10 | cat
```