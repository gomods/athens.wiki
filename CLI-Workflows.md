1) vgo get github.com/bketelsen/captainhook
1-a) calls github by http
2) GOPROXY=athens vgo get github.com/bketelsen/captainhook
2-a) athens serves captainhook from cache, or returns a 404 and adds it to the fetch queue
3) vgo get gomods.io/bob/mypkg
3-a) athens serves mypkg from cache
4) GOPROXY=athens vgo get gomods.io/bob/mypkg
4-a) same, because we are both cache and vanity host for gomods.io