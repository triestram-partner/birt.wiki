This is based on the BIRT 4.18 release tag.

It is used for reporting in our commercial product.

There is **exactly one** intended difference to the official BIRT master:

With the commit f2e050a00d9f7c4d1d0bbac76c3d4319394bf03b I added our patched Word emitter (from the now outdated tup-main branch) as a separate emitter plugin, tied to a different output format.

This allows the reports in our product to choose if they want to use the old (patched) Word emitter or the new standard Word emitter.

I merged most of the commits from BIRT master until 2025/02/12.
The reason for not just using the master branch is that we need the freedom to include bugfixes on our own.
The master branch cannot be built sometimes because it uses moving targets in the target definition, some of them go out of existence later.

The plan for including bugfixes and new features from the official BIRT repo is this:

Say, for example, there is a BIRT 4.19 release and we want to use that as the base for our next reporting version.
Then we'll we'll create a new branch `tup-4.19` based on the release tag for BIRT 4.19,
just like we created `tup-4.18` based on the release tag for BIRT 4.18.

Then we'll merge the commit f2e050a00d9f7c4d1d0bbac76c3d4319394bf03b again, so that our good old patched Word emitter is included again.