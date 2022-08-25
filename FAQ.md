## It's taking way too long to clone the repo.

Probably because you have a very slow internet connection. Try `git clone https://github.com/policyengine/openfisca-us --depth 1`. This tells Git to only fetch the current version of the repo, rather than the full history.