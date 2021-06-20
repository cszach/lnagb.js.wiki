[The lnagb.js website](https://cgcentral.github.io/lnagb.js/) has the
comprehensive lnagb.js documentation. In case you want to save the website onto
your computer (e.g. so that you can refer to the doc without an Internet
connection), you can do so by cloning the `gh-pages` branch of the lnagb.js Git
repository.

```shell
git clone --single-branch -b gh-pages https://github.com/cgcentral/lnagb.js
```

> **Note**: You should clone the whole repository, because why not? :wink:

Before the offline site can actually be usuable, there is some work to do. The
lnagb.js website is built with [Jekyll](https://jekyllrb.com/), a static site
generator. Like lnagb.js itself, the website needs to be built (or generated).
Requirements for building the website are:

1. Jekyll
2. Bundler
3. Site's dependencies

Before installing the site's dependencies, you need to install Jekyll and
Bundler. [This page](https://jekyllrb.com/docs/installation/) on Jekyll's
website has already provided the instructions, so I won't repeat here.

After installing Jekyll and Bundler, move into the `lnagb.js` directory...

```shell
cd lnagb.js
```

...and install the dependencies...

```shell
bundle install
```

Finally the website can be served! Run...

```shell
bundle exec jekyll serve
```

...and then go to <http://localhost:4000> in your web browser. You will see the
website running fresh! :sunglasses:

> **Note**: All of the information above is also in the `README.md` file in the
> `gh-pages` branch.

The lnagb.js website is under development and receives updates quite often. You
can update your local download of the website without downloading again with

```shell
git pull origin gh-pages
```
