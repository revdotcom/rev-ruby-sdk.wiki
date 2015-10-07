### Whenever you need to release:

1. ensure `rake test` is green
1. check that README.md is updated if need be
1. use http://semver.org/ for choosing next version number
1. make a separate commit bumping gemspec's version called `Release <x.x.x>`
1. tag it with `<x.x.x>` (not `v<x.x.x>`)
1. push tags
1. merge the tag into `master`
1. build the gem and push it to rubygems (you might need some setup if doing it for the first time)
1. if in doubt, call Den
