_Note: this document may be out of date_

courtesy [@bketelsen](https://github.com/bketelsen)

1. vgo get github.com/bketelsen/captainhook
    1. calls github by http
2. GOPROXY=athens vgo get github.com/bketelsen/captainhook
    1. athens serves captainhook from cache, or returns a 404 and adds it to the fetch queue
3. vgo get gomods.io/bob/mypkg
    1. athens serves mypkg from cache
4. GOPROXY=athens vgo get gomods.io/bob/mypkg
    1. same, because we are both cache and vanity host for gomods.io