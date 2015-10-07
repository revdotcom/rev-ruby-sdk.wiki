### Whenever you need to release:

1. Ensure `rake test` is green
1. Check that README.md is updated if need be
1. Use http://semver.org/ for choosing next version number
1. Make a separate commit bumping gemspec's version called `Release <x.x.x>`
1. Tag it with `<x.x.x>` (not `v<x.x.x>`)
1. Push tags
1. Merge the tag into `master`
1. Build the gem and push it to rubygems (you might need some setup if doing it for the first time)
1. If in doubt, call Den
