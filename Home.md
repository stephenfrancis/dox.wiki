Welcome to the dox wiki!

# Usage

```
> yarn run build
> node webserver.js
```
URL: **.../dox/index.html#repo_url=R[&search_term=S|&doc=D][&branch=B]**

* repo_url=R - required - A being the absolute URL beginning http or https
* search_term=S - optional - URL-encoded regex search expression
* doc=D - optional - relative path of doc within repo (dir implies README.md)
* branch=B - optional - branch name used between repo_url and path if supplied

Remote docs requested from: **{repo_url}/[{branch}/]{path}[/README.md if path does not end with an extension]**

For github public repos, repo_url should be: https://raw.githubusercontent.com/{org}/{repo}

