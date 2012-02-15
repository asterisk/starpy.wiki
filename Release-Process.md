`$ git log > ChangeLog`
`$ git tag -s 1.0.1 -m 'Create 1.0.1 tag'`
`$ git push --tags`
`$ git archive tags/1.0.1 --prefix=starpy-1.0.1/ --format=tar | gzip -9 > ../starpy-1.0.1.tar.gz`
`$ $ gpg --armor --output - --detach-sign ../starpy-1.0.1.tar.gz >> ../starpy-1.0.1.tar.gz.asc`

